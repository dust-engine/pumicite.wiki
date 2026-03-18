# Bindless

This chapter covers bindless rendering -- a descriptor management strategy where all
resources live in a global heap and shaders access them by index rather than by
individually bound descriptor sets.

## The Problem with Traditional Descriptors

In Chapters 6 and 7, you saw three ways to bind resources: push constants, push
descriptors, and pre-allocated descriptor sets. These work well for simple cases, but
they don't scale to complex scenes.

Consider a scene with 10,000 meshes, each with a unique set of textures. With
traditional descriptors, you need either:

- **One descriptor set per material** -- 10,000 allocations, 10,000 bind calls per frame
- **Texture atlases** -- pack everything into a few large textures, losing mip filtering
  and wasting memory
- **Descriptor arrays** -- better, but still requires knowing the set of textures at
  pipeline creation time

Bindless rendering solves this by putting all resources into one large array. Shaders
index into the array using a handle passed through push constants or a buffer. No
descriptor switching between draw calls.

## Architecture

Pumicite's bindless system uses two global descriptor sets:

| Set | Binding | Type | Purpose |
|---|---|---|---|
| 0 | 0 | `MUTABLE_EXT` | Resources: sampled images, storage images, buffers, texel buffers |
| 1 | 0 | `SAMPLER` | Samplers |

The resource heap at set 0 uses `VK_EXT_mutable_descriptor_type`. Each slot in the array
can hold any supported descriptor type -- a sampled image, a storage image, a uniform
buffer, or a storage buffer. The type is determined when you add the resource, not when
you create the layout.

This means one heap, one layout, one pipeline layout for all bindless pipelines. Shaders
access any resource type through the same array, indexed by a `u32` handle.

## Enabling Bindless

### In Bevy

Call `enable_bindless()` on the app before `run()`:

```rust
use bevy_pumicite::PumiciteApp;

app.enable_bindless().expect("Bindless not supported!");
```

This enables the required extensions and features:

- `VK_EXT_descriptor_indexing` -- partially bound descriptors, update-after-bind,
  variable descriptor count, runtime descriptor arrays
- `VK_EXT_mutable_descriptor_type` -- descriptors that can change type
- `VK_NV_descriptor_pool_overallocation` (optional) -- allows larger heaps on NVIDIA

After the device is created, a `DescriptorHeap` resource is inserted into the ECS
with a resource heap capacity of 1024 and a sampler heap capacity of 128 (configurable
through `PumicitePlugin`).

### Without Bevy

Enable bindless on the device builder and retrieve the heap after device creation:

```rust
use pumicite::bindless::BindlessConfig;

let mut builder = Device::builder(pdevice);
builder.enable_bindless(BindlessConfig::default())?;
let device = builder.build()?;
```

Create the heaps manually:

```rust
use pumicite::bindless::{ResourceHeap, SamplerHeap};

let resource_heap = ResourceHeap::new(device.clone(), 1024)?;
let sampler_heap = SamplerHeap::new(device.clone(), 128)?;
```

## The DescriptorHeap

In Bevy, the `DescriptorHeap` resource bundles the resource heap, sampler heap, and a
pre-built pipeline layout:

```rust
fn my_system(heap: Res<DescriptorHeap>) {
    // Access the heaps
    let resource_heap: &ResourceHeap = heap.resource_heap();
    let sampler_heap: &SamplerHeap = heap.sampler_heap();

    // Get the shared pipeline layout (set 0 = resources, set 1 = samplers,
    // 128 bytes of push constants for all stages)
    let layout: &Arc<PipelineLayout> = heap.bindless_pipeline_layout();
}
```

The pipeline layout includes a push constant range of 128 bytes (the Vulkan-guaranteed
minimum) accessible from all shader stages. This is where you pass resource handles
and per-draw data.

## Adding Resources

### Images

Add images to the resource heap to get a handle:

```rust
use pumicite::bindless::ImageAccessMode;

// For sampling in fragment shaders
let handle = resource_heap.add_image(&image, ImageAccessMode::Sampled)?;

// For compute storage access
let handle = resource_heap.add_image(&image, ImageAccessMode::Storage)?;

// With explicit layout
let handle = resource_heap.add_image_with_layout(
    &image,
    vk::ImageLayout::SHADER_READ_ONLY_OPTIMAL,
    ImageAccessMode::Sampled,
)?;
```

The `handle` is a `u32` -- an index into the descriptor array. Pass it to the shader
via push constants.

`add_image` creates an image view internally, covering all mip levels and array layers.
For custom views (e.g., a single mip level or a specific format), use
`add_image_view`:

```rust
let handle = resource_heap.add_image_view(
    &vk::ImageViewCreateInfo {
        image: image.vk_handle(),
        view_type: vk::ImageViewType::TYPE_2D,
        format: vk::Format::R8G8B8A8_UNORM,
        subresource_range: vk::ImageSubresourceRange {
            aspect_mask: vk::ImageAspectFlags::COLOR,
            base_mip_level: 3,  // Only mip level 3
            level_count: 1,
            base_array_layer: 0,
            layer_count: 1,
        },
        ..Default::default()
    },
    ImageAccessMode::Sampled,
)?;
```

### Buffers

```rust
use pumicite::bindless::BufferAccessMode;

// Uniform buffer (read-only in shader)
let handle = resource_heap.add_buffer(&buffer, BufferAccessMode::Uniform)?;

// Storage buffer (read-write in shader)
let handle = resource_heap.add_buffer(&buffer, BufferAccessMode::Storage)?;
```

### Texel Buffers

For typed buffer access in shaders:

```rust
let handle = resource_heap.add_texel_buffer(
    &buffer,
    vk::Format::R32G32B32A32_SFLOAT,
    BufferAccessMode::Storage,
)?;
```

### Samplers

Samplers live in a separate heap:

```rust
use pumicite::bindless::SamplerHandle;

let sampler = SamplerHandle::new(sampler_heap.clone(), &vk::SamplerCreateInfo {
    mag_filter: vk::Filter::LINEAR,
    min_filter: vk::Filter::LINEAR,
    mipmap_mode: vk::SamplerMipmapMode::LINEAR,
    address_mode_u: vk::SamplerAddressMode::REPEAT,
    address_mode_v: vk::SamplerAddressMode::REPEAT,
    address_mode_w: vk::SamplerAddressMode::REPEAT,
    max_lod: vk::LOD_CLAMP_NONE,
    ..Default::default()
})?;

let sampler_index: u32 = sampler.id();
// sampler is removed from the heap when SamplerHandle is dropped
```

### Removing Resources

When a resource is no longer needed, remove it from the heap to free its slot:

```rust
resource_heap.remove(handle);
```

A common pattern is to implement `Drop` on an asset type that holds both the resource
and its handle:

```rust
#[derive(Asset, TypePath)]
struct BindlessTexture {
    heap: ResourceHeap,
    image: Arc<Image>,
    handle: u32,
}

impl Drop for BindlessTexture {
    fn drop(&mut self) {
        self.heap.remove(self.handle);
    }
}
```

## Binding the Heap

Before dispatching or drawing, bind the descriptor heap to the command encoder:

```rust
heap.bind(encoder, vk::PipelineBindPoint::COMPUTE);
// or
heap.bind(encoder, vk::PipelineBindPoint::GRAPHICS);
```

This binds both descriptor sets (resources at set 0, samplers at set 1) using the
bindless pipeline layout. It only needs to be called once per command buffer per bind
point -- descriptor sets stay bound across pipeline switches.

## Pipeline Configuration

Bindless pipelines use the `Bindless` layout option in their RON configuration. No
descriptor set definitions needed:

```ron
ComputePipeline(
    shader: (
        path: "bindless/bindless.spv",
        entry_point: "main",
    ),
    disable_optimization: false,
    dispatch_base: false,
)
```

When no `layout` field is specified, the loader defaults to the bindless pipeline
layout from `DescriptorHeap`. You can also be explicit:

```ron
layout: Bindless
```

The bindless layout provides:
- Set 0: resource heap (mutable descriptors)
- Set 1: sampler heap
- 128 bytes of push constants for all stages

## Shader Side

In shaders, the resource and sampler heaps are bound as descriptor arrays. With Slang:

```slang
[vk::binding(0, 0)]
__DynamicResource<__DynamicResourceKind.General> resourceHandles[];

[vk::binding(0, 1)]
__DynamicResource<__DynamicResourceKind.Sampler> samplerHandles[];
```

The shader receives a resource handle via push constants and casts it to the
appropriate type:

```slang
[numthreads(8, 8, 1)]
void main(
    uint2 dispatchThreadID: SV_DispatchThreadID,
    uniform uint32_t image_handle,
    uniform float iTime,
) {
    RWTexture2D.Handle image = (RWTexture2D.Handle)image_handle;
    // Use image as a regular storage image
    image->Store(dispatchThreadID, float4(1.0, 0.0, 0.0, 1.0));
}
```

In GLSL, the equivalent uses `nonuniformEXT` for safe descriptor indexing:

```glsl
#extension GL_EXT_nonuniform_qualifier : require

layout(set = 0, binding = 0) uniform texture2D textures[];
layout(set = 1, binding = 0) uniform sampler samplers[];

layout(push_constant) uniform PushConstants {
    uint texture_handle;
    uint sampler_handle;
};

void main() {
    vec4 color = texture(
        sampler2D(textures[nonuniformEXT(texture_handle)],
                  samplers[nonuniformEXT(sampler_handle)]),
        uv
    );
}
```

The `nonuniformEXT` qualifier tells the compiler that the index varies across
invocations within a subgroup, which is necessary for correct behavior on some
hardware.

## Push Constants as the Data Channel

With bindless, push constants become the primary way to pass per-draw data. The 128
bytes of push constant space hold resource handles, transform indices, material IDs --
everything the shader needs to find its data:

```rust
#[repr(C)]
#[derive(Copy, Clone, bytemuck::Zeroable, bytemuck::Pod)]
struct PushConstants {
    texture_handle: u32,
    sampler_handle: u32,
    transform_index: u32,
    material_index: u32,
}
```

For larger per-draw data, store it in a storage buffer and pass the buffer's handle (or
a byte offset) through push constants. The shader reads the full data from the buffer
using the handle.

## A Complete Example

Here's the bindless example -- a compute shader that writes to a storage image using a
handle passed through push constants:

```rust
use std::ops::Deref;
use std::sync::Arc;

use bevy::prelude::*;
use bevy_pumicite::prelude::*;
use pumicite::bindless::ResourceHeap;
use pumicite::image::Image;
use pumicite::pipeline::Pipeline;

fn main() {
    let mut app = bevy::app::App::new();
    app.add_plugins(bevy_pumicite::DefaultPlugins);

    let primary_window = app.world_mut()
        .query_filtered::<Entity, With<bevy::window::PrimaryWindow>>()
        .iter(app.world())
        .next()
        .unwrap();
    app.world_mut().entity_mut(primary_window).insert(SwapchainConfig {
        image_usage: vk::ImageUsageFlags::TRANSFER_DST,
        ..Default::default()
    });

    app.add_systems(Startup, setup);
    app.add_systems(PostUpdate, render.in_set(DefaultRenderSet));
    app.init_asset::<BindlessImage>();
    app.enable_bindless().expect("Bindless not supported!");
    app.run();
}

// Asset that owns both the image and its bindless handle
#[derive(Asset, TypePath)]
struct BindlessImage {
    heap: ResourceHeap,
    image: Arc<Image>,
    state: ResourceState,
    handle: u32,
}
impl Drop for BindlessImage {
    fn drop(&mut self) {
        self.heap.remove(self.handle);
    }
}

#[derive(Resource)]
struct Resources {
    pipeline: Handle<ComputePipeline>,
    image: Handle<BindlessImage>,
}

#[repr(C)]
#[derive(Copy, Clone, bytemuck::Zeroable, bytemuck::NoUninit)]
struct PushConstants {
    handle: u32,
    time: f32,
}

fn setup(
    mut commands: Commands,
    asset_server: ResMut<AssetServer>,
    allocator: Res<Allocator>,
    heap: Res<DescriptorHeap>,
) {
    let allocator = allocator.clone();
    let resource_heap = heap.resource_heap().clone();
    let image = asset_server.add_async(async move {
        let image = Image::new_private(
            allocator.clone(),
            &vk::ImageCreateInfo {
                image_type: vk::ImageType::TYPE_2D,
                format: vk::Format::R8G8B8A8_UNORM,
                extent: vk::Extent3D { width: 1024, height: 1024, depth: 1 },
                mip_levels: 1,
                array_layers: 1,
                samples: vk::SampleCountFlags::TYPE_1,
                usage: vk::ImageUsageFlags::STORAGE | vk::ImageUsageFlags::TRANSFER_SRC,
                ..Default::default()
            },
        )?;
        let handle = resource_heap.add_image(
            &image,
            pumicite::bindless::ImageAccessMode::Storage,
        )?;
        Ok::<BindlessImage, vk::Result>(BindlessImage {
            handle,
            heap: resource_heap,
            image: Arc::new(image),
            state: ResourceState::default(),
        })
    });
    commands.insert_resource(Resources {
        image,
        pipeline: asset_server.load("bindless/bindless.comp.pipeline.ron"),
    });
}

fn render(
    mut swapchain_image: Query<&mut SwapchainImage, With<bevy::window::PrimaryWindow>>,
    mut state: SubmissionState,
    resources: Res<Resources>,
    pipelines: Res<Assets<ComputePipeline>>,
    mut images: ResMut<Assets<BindlessImage>>,
    time: Res<bevy::time::Time>,
    heap: Res<DescriptorHeap>,
) {
    let Ok(mut swapchain_image) = swapchain_image.single_mut() else { return };
    let Some(pipeline) = pipelines.get(&resources.pipeline) else { return };
    let Some(image) = images.get_mut(&resources.image) else { return };

    state.record(|encoder| {
        let Some(current) = swapchain_image.current_image() else { return };
        let target = encoder.retain(image.image.clone());

        // Transition storage image for compute write
        encoder.use_image_resource(
            target.deref(), &mut image.state,
            Access::COMPUTE_WRITE, vk::ImageLayout::GENERAL,
            0..1, 0..1, true,
        );
        encoder.emit_barriers();

        // Bind the global descriptor heap and pipeline
        heap.bind(encoder, vk::PipelineBindPoint::COMPUTE);
        let pipeline: &Pipeline = encoder.retain(pipeline.clone().into_inner()).as_ref();
        encoder.bind_pipeline(vk::PipelineBindPoint::COMPUTE, pipeline);

        // Pass the resource handle via push constants
        encoder.push_constants(
            pipeline.layout(),
            vk::ShaderStageFlags::ALL,
            0,
            bytemuck::bytes_of(&PushConstants {
                handle: image.handle,
                time: time.elapsed_secs(),
            }),
        );
        encoder.dispatch(UVec3::new(128, 128, 1));

        // Blit result to swapchain
        let current = encoder.lock(current, vk::PipelineStageFlags2::BLIT);
        encoder.use_image_resource(
            current, &mut swapchain_image.state,
            Access::BLIT_DST, vk::ImageLayout::TRANSFER_DST_OPTIMAL,
            0..1, 0..1, false,
        );
        encoder.use_image_resource(
            target.deref(), &mut image.state,
            Access::BLIT_SRC, vk::ImageLayout::GENERAL,
            0..1, 0..1, false,
        );
        encoder.emit_barriers();
        // ... blit_image_with_layout ...
    });
}
```

Key points:

1. **`app.enable_bindless()`** enables all required extensions and features
2. **`BindlessImage`** owns both the image and its heap handle, removing the handle on
   drop
3. **`heap.bind(encoder, ...)`** binds the global descriptor sets once
4. **Push constants** carry the resource handle -- the shader uses it to index into the
   descriptor array
5. No descriptor sets are allocated, updated, or switched between draws

## Thread Safety

Both `ResourceHeap` and `SamplerHeap` use internal `Mutex`es for ID allocation. You can
add and remove resources from multiple threads concurrently. The descriptor set uses
`UPDATE_UNUSED_WHILE_PENDING` and `PARTIALLY_BOUND` flags, so updates don't conflict
with in-flight GPU work as long as you don't modify a slot that's currently being read.

## Summary

In this chapter you learned:

- **Bindless rendering** stores all resources in a global heap, accessed by `u32`
  handles in shaders
- **`ResourceHeap`** holds images and buffers using `VK_EXT_mutable_descriptor_type` --
  each slot can be any descriptor type
- **`SamplerHeap`** holds samplers separately
- **`DescriptorHeap`** bundles both heaps with a shared pipeline layout (set 0 =
  resources, set 1 = samplers, 128 bytes push constants)
- **`heap.bind(encoder, ...)`** binds the global descriptor sets once per command buffer
- **Push constants** are the primary data channel -- pass resource handles, indices, and
  per-draw parameters
- **No pipeline layout changes** between draws -- all bindless pipelines share the same
  layout
- **`Drop`** on asset types keeps heap slots in sync with resource lifetimes

---

Next: [Chapter 9: Ray Tracing](./Ray%20Tracing)
