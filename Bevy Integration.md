# Bevy Integration

This chapter covers how `bevy_pumicite` turns Bevy's ECS scheduler into a Vulkan
render graph. You'll learn how to set up the plugin, write render systems, work with
the swapchain, and understand what happens behind the scenes.

## Setup

### Dependencies

Add bevy_pumicite and bevy to your `Cargo.toml`. Disable `default-features` on bevy
so that `bevy_render` doesn't get pulled in, but keep `bevy_winit`, `bevy_asset`, and
`multi_threaded` enabled:

```toml
[dependencies]
bevy = { version = "0.17.0-dev", default-features = false, features = [
    "bevy_winit", "bevy_asset", "multi_threaded"
] }
bevy_pumicite = "0.1"
```

### DefaultPlugins

The simplest way to start:

```rust
use bevy::prelude::*;

fn main() {
    App::new()
        .add_plugins(bevy_pumicite::DefaultPlugins)
        .run();
}
```

`bevy_pumicite::DefaultPlugins` wraps `bevy::DefaultPlugins` with three Bevy rendering
plugins disabled (`RenderPlugin`, `PbrPlugin`, `CorePipelinePlugin`) and four Pumicite
plugins added:

1. **`SurfacePlugin`** -- Enables `VK_KHR_surface` and platform-specific surface
   extensions. Creates Vulkan surfaces for Bevy windows.
2. **`DebugUtilsPlugin`** -- Enables `VK_EXT_debug_utils` and routes Vulkan debug
   messages to Rust's `tracing` framework.
3. **`PumicitePlugin`** -- The core plugin. Creates the Vulkan instance, selects a
   physical device, builds the logical device, and sets up queues, allocators, and
   submission sets.
4. **`SwapchainPlugin`** -- Manages swapchain creation, image acquisition, and
   presentation tied to Bevy windows.

### Plugin Ordering

Order matters. Instance plugins must be added **before** `PumicitePlugin`, and device
plugins must be added **after**:

```rust
App::new()
    .add_plugins(bevy::DefaultPlugins)
    // Instance plugins BEFORE PumicitePlugin
    .add_plugins(SurfacePlugin)
    .add_plugins(DebugUtilsPlugin)
    // Core plugin creates instance and device
    .add_plugins(PumicitePlugin::default())
    // Device plugins AFTER PumicitePlugin
    .add_plugins(SwapchainPlugin)
    .run();
```

## Configuring the Device

After `PumicitePlugin` is added but before the app runs, you can configure extensions,
features, and queues using the `PumiciteApp` trait:

```rust
use bevy_pumicite::PumiciteApp;

app.add_device_extension::<ash::khr::dynamic_rendering::Meta>().unwrap();
app.enable_feature::<vk::PhysicalDeviceDynamicRenderingFeatures>(
    |f| &mut f.dynamic_rendering
).unwrap();
app.enable_bindless().expect("Bindless not supported!");
```

## Queues

`PumicitePlugin` registers four queues by default:

| Queue | Capabilities | Priority | Use Case |
|---|---|---|---|
| `RenderQueue` | GRAPHICS | 1.0 | Rendering, draw calls |
| `ComputeQueue` | COMPUTE | 1.0 | Standalone compute work |
| `TransferQueue` | TRANSFER | 0.1 | Data uploads/downloads |
| `AsyncComputeQueue` | COMPUTE | 0.1 | Background compute |

### Queue Aliasing

Not all GPUs provide dedicated queues for each type. When a dedicated queue isn't
available, Pumicite automatically *aliases* a compatible existing queue. For example, if
no dedicated transfer queue exists, `TransferQueue` aliases `RenderQueue`.

Aliased queues share the same underlying Vulkan queue. The ECS scheduler detects this
and automatically serializes systems that access the same queue -- you don't need to
handle it.

## Submission Sets

A *submission set* maps a Bevy system set to a single `vkQueueSubmit` call. All systems
in the same submission set share one command buffer and execute serially.

Three submission sets are registered by default:

| System Set | Queue | Ordering |
|---|---|---|
| `DefaultRenderSet` | `RenderQueue` | Inside `SwapchainSet`, after `DefaultTransferSet` |
| `DefaultTransferSet` | `TransferQueue` | Runs first |
| `DefaultComputeSet` | `ComputeQueue` | After `DefaultTransferSet` |

Add your render systems to `PostUpdate` in one of these sets:

```rust
app.add_systems(PostUpdate, (
    shadow_pass,
    gbuffer_pass,
    lighting_pass,
    post_processing,
).chain().in_set(DefaultRenderSet));
```

Systems within a submission set run in the order specified by `.chain()` or Bevy's
dependency graph. They all record into the same command buffer.

### What Happens Behind the Scenes

When you register a submission set, the `SubmissionSetsPass` (a Bevy `ScheduleBuildPass`)
transforms the system set into a sandwiched sequence:

```
prelude_system → [your systems] → submission_system
```

**`prelude_system`**:
1. Pops the oldest command buffer from a ring of 3 (blocks if all are in flight)
2. Resets and reuses it (or allocates a new one)
3. Schedules it on the submission set's `Timeline`
4. Begins recording (`vkBeginCommandBuffer`)
5. Points the shared `CommandEncoder` at the new command buffer

**`submission_system`**:
1. Ends any active render pass
2. Finishes recording (`vkEndCommandBuffer`)
3. Submits to the queue (`vkQueueSubmit2`)
4. Pushes the command buffer into the pending ring

The ring of 3 command buffers implements triple buffering: at most 3 can be in flight
simultaneously.

## Render Sets

A *render set* maps a Bevy system set to a single Vulkan dynamic rendering render pass
within a submission set. While a submission set manages command buffer recording and
queue submission, a render set manages the lifecycle of a render pass within that
command buffer.

### Registering a Render Set

Use `add_render_set` to register a system set as a render set with a configuration
system. The configuration system is responsible for calling
`CommandEncoder::begin_rendering` to start the render pass:

```rust
use bevy_pumicite::PumiciteApp;

#[derive(Debug, SystemSet, Hash, PartialEq, Eq, Clone, Copy)]
struct MainRenderPass;

// Register the render set with its configuration system
app.add_render_set(MainRenderPass, start_main_render_pass);

// Place the render set inside a submission set
app.configure_sets(PostUpdate, MainRenderPass.in_set(DefaultRenderSet));

// Add drawing systems to the render set
app.add_systems(PostUpdate, draw_scene.in_set(MainRenderPass));
```

The configuration system runs before all other systems in the render set. It sets up
render targets and begins the render pass:

```rust
fn start_main_render_pass(
    mut ctx: SubmissionState,
    mut swapchain_image: Query<&mut SwapchainImage, With<bevy::window::PrimaryWindow>>,
) {
    let Ok(mut swapchain_image) = swapchain_image.single_mut() else { return };

    ctx.record(|encoder| {
        let Some(current) = swapchain_image.current_image() else { return };
        let current = encoder.lock(current, vk::PipelineStageFlags2::COLOR_ATTACHMENT_OUTPUT);

        encoder.use_image_resource(
            current, &mut swapchain_image.state,
            Access::COLOR_ATTACHMENT_WRITE, vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL,
            0..1, 0..1, false,
        );
        encoder.emit_barriers();

        encoder.begin_rendering()
            .render_area(IVec2::ZERO, current.extent().xy())
            .color_attachment(0, |a| {
                a.image_layout(vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL)
                    .clear([0.0, 0.0, 0.0, 1.0])
                    .store(true)
                    .view(current.srgb_view().unwrap());
            })
            .begin();
    });
}
```

Other systems in the render set then use `SubmissionState::render` to draw into the
active render pass:

```rust
fn draw_scene(mut state: SubmissionState, /* ... */) {
    state.render(|mut pass| {
        pass.bind_pipeline(pipeline);
        // ... set viewport, bind buffers, draw ...
    });
}
```

### Validation

Each render set must belong to exactly one submission set. At schedule build time,
the `SubmissionSetsPass` walks the hierarchy graph to verify this constraint. If a
render set is not inside any submission set, or is inside more than one, the build
panics with a clear error message.

### Render/Compute Transition Optimization

Within a submission set, the `SubmissionSetsPass` classifies systems as either render
(inside a render set) or non-render (compute/transfer). A modified Kahn's topological
sort with render-first preference produces an execution order that minimizes transitions
between render and compute work.

Systems are grouped into stages of consecutive same-type work, and ordering edges are
added between adjacent stages. This avoids expensive render/compute switching on
tile-based GPUs and prevents the `CommandEncoder` from unexpectedly auto-ending render
passes due to interleaved compute work.

## SubmissionState

`SubmissionState` is a custom `SystemParam` that gives your systems access to the shared
`CommandEncoder`:

```rust
fn my_render_system(mut state: SubmissionState) {
    state.record(|encoder| {
        // Record transfer, compute, or setup commands
    });
}
```

It has two methods:

- **`record(|encoder| { ... })`** -- Record commands outside a render pass. If a render
  pass is active, it's ended first.
- **`render(|render_pass| { ... })`** -- Record commands inside an active render pass.
  If no render pass is active, the callback is not invoked.

`SubmissionState` only works for systems added to a submission set. Using it in a system
that isn't part of a submission set will panic.

## The Swapchain

### Configuration

Add a `SwapchainConfig` component to a window entity to customize the swapchain:

```rust
let primary_window = app.world_mut()
    .query_filtered::<Entity, With<bevy::window::PrimaryWindow>>()
    .iter(app.world())
    .next()
    .unwrap();

app.world_mut().entity_mut(primary_window).insert(SwapchainConfig {
    image_usage: vk::ImageUsageFlags::TRANSFER_DST | vk::ImageUsageFlags::COLOR_ATTACHMENT,
    ..Default::default()
});
```

Key fields:
- `image_usage` -- Vulkan usage flags for swapchain images (default: `COLOR_ATTACHMENT`)
- `min_image_count` -- Number of swapchain images (default: 3, triple buffering)
- `hdr` -- HDR mode (default: off)
- `image_format` -- Override format selection (default: auto-selected)

### Acquiring and Presenting

The `SwapchainPlugin` registers three systems that run automatically each frame:

```
acquire_swapchain_image → [SwapchainSet] → present
```

`DefaultRenderSet` runs inside `SwapchainSet`, so your render systems always have a
valid swapchain image available.

### Accessing the Swapchain Image

Query for `SwapchainImage` on the window entity:

```rust
fn clear(
    mut swapchain_image: Query<&mut SwapchainImage, With<bevy::window::PrimaryWindow>>,
    mut state: SubmissionState,
    time: Res<Time>,
) {
    let Ok(mut swapchain_image) = swapchain_image.single_mut() else {
        return;  // Window not ready yet
    };

    state.record(|encoder| {
        let Some(current) = swapchain_image.current_image() else {
            return;  // Acquisition failed this frame
        };

        let current = encoder.lock(current, vk::PipelineStageFlags2::CLEAR);
        encoder.use_image_resource(
            current, &mut swapchain_image.state,
            Access::CLEAR, vk::ImageLayout::TRANSFER_DST_OPTIMAL,
            0..1, 0..1, false,
        );
        encoder.emit_barriers();

        let hue = (time.elapsed_secs() * 72.0) % 360.0;
        let color = bevy::color::Hsla::new(hue, 0.8, 0.5, 1.0);
        let rgba: bevy::color::Srgba = color.into();
        encoder.clear_color_image_with_layout(
            current,
            &vk::ClearColorValue { float32: rgba.to_f32_array() },
            vk::ImageLayout::TRANSFER_DST_OPTIMAL,
        );
    });
}
```

The `SwapchainImage` component provides:
- `current_image()` -- Returns `Option<&GPUMutex<SwapchainImageInner>>` for the current
  frame's image
- `state` -- A public `ResourceState` field for barrier tracking

The present system automatically takes the state and image after your render systems
finish.

## Pre-configured Ring Buffers

`PumicitePlugin` sets up three ring buffers as ECS resources:

### `DeviceLocalRingBuffer`

For per-frame vertex data, index data, storage buffers -- anything that needs fast GPU
access:

```rust
fn triangle(
    mut ring_buffer: ResMut<DeviceLocalRingBuffer>,
    mut state: SubmissionState,
) {
    state.record(|encoder| {
        let buffer = ring_buffer.allocate_buffer(vertex_size, 4);
        let buffer = encoder.retain(buffer);
        encoder.update_buffer(buffer, bytemuck::cast_slice(&vertices));
        // bind and draw...
    });
}
```

Uses `DEVICE_LOCAL` memory (64 MB chunks). Includes `SHADER_DEVICE_ADDRESS` usage for
bindless access.

### `UniformRingBuffer`

For uniform buffers. Uses the 256 MB BAR on discrete GPUs (device-local + host-visible):

```rust
fn my_system(
    mut ring_buffer: ResMut<UniformRingBuffer>,
    mut state: SubmissionState,
) {
    state.record(|encoder| {
        let buffer = ring_buffer.create_uniform(encoder, bytemuck::bytes_of(&my_uniforms));
        // buffer is &'a RingBufferSuballocation -- use for descriptors
    });
}
```

### `HostVisibleRingBuffer`

For staging buffers used by transfers. Uses `HOST_VISIBLE` memory (64 MB chunks). The
`BufferInitializer` system parameter wraps `DeviceLocalRingBuffer` and
`HostVisibleRingBuffer` together, automatically choosing between direct writes and
staging copies based on the GPU architecture.

## Available ECS Resources

After `PumicitePlugin::finish()`, these resources are available in your systems:

| Resource | Description |
|---|---|
| `Res<Device>` | The Vulkan logical device |
| `Res<Instance>` | The Vulkan instance |
| `Res<Allocator>` | GPU memory allocator (VMA) |
| `Res<PhysicalDevice>` | Physical device properties |
| `Res<DescriptorHeap>` | Bindless descriptor heap (if enabled) |
| `ResMut<DeviceLocalRingBuffer>` | Per-frame GPU buffer allocator |
| `ResMut<UniformRingBuffer>` | Per-frame uniform buffer allocator |
| `ResMut<HostVisibleRingBuffer>` | Per-frame staging buffer allocator |
| `Res<AsyncTransfer>` | Background upload queue |
| `Queue<RenderQueue>` | Graphics queue access |
| `Queue<TransferQueue>` | Transfer queue access |
| `Queue<ComputeQueue>` | Compute queue access |

## A Complete Example

Here's a system that renders a triangle using a graphics pipeline, ring buffers, and
dynamic rendering:

```rust
use bevy::prelude::*;
use bevy_pumicite::prelude::*;
use glam::Vec3Swizzles;

fn main() {
    let mut app = App::new();
    app.add_plugins(bevy_pumicite::DefaultPlugins);

    // Enable dynamic rendering
    app.add_device_extension::<ash::khr::dynamic_rendering::Meta>().unwrap();
    app.enable_feature::<vk::PhysicalDeviceDynamicRenderingFeatures>(
        |x| &mut x.dynamic_rendering
    ).unwrap();

    app.add_systems(Startup, setup);
    app.add_systems(PostUpdate, triangle_rendering.in_set(DefaultRenderSet));
    app.run();
}

#[derive(Resource)]
struct TrianglePipeline {
    draw: Handle<GraphicsPipeline>,
}

fn setup(mut commands: Commands, asset_server: ResMut<AssetServer>) {
    commands.insert_resource(TrianglePipeline {
        draw: asset_server.load("triangle/triangle.gfx.pipeline.ron"),
    });
}

fn triangle_rendering(
    mut swapchain_image: Query<&mut SwapchainImage, With<bevy::window::PrimaryWindow>>,
    mut state: SubmissionState,
    pipeline: Res<TrianglePipeline>,
    graphics_pipelines: Res<Assets<GraphicsPipeline>>,
    mut ring_buffer: ResMut<DeviceLocalRingBuffer>,
) {
    let Ok(mut swapchain_image) = swapchain_image.single_mut() else { return };
    let pipeline = graphics_pipelines.get(&pipeline.draw);

    #[repr(C)]
    #[derive(Copy, Clone, bytemuck::Zeroable, bytemuck::Pod)]
    struct Vertex { position: Vec3, color: Vec3 }

    let vertices = [
        Vertex { position: Vec3::new(0.0, -0.5, 0.0), color: Vec3::new(1.0, 0.0, 0.0) },
        Vertex { position: Vec3::new(-0.5, 0.5, 0.0), color: Vec3::new(0.0, 1.0, 0.0) },
        Vertex { position: Vec3::new(0.5, 0.5, 0.0),  color: Vec3::new(0.0, 0.0, 1.0) },
    ];

    state.record(|encoder| {
        let Some(current) = swapchain_image.current_image() else { return };

        // Upload vertices to ring buffer
        let buffer = ring_buffer.allocate_buffer(24 * 3, 4);
        let buffer = encoder.retain(buffer);
        encoder.update_buffer(buffer, bytemuck::cast_slice(&vertices));

        // Prepare swapchain image for rendering
        let current = encoder.lock(current, vk::PipelineStageFlags2::COLOR_ATTACHMENT_OUTPUT);
        encoder.use_image_resource(
            current, &mut swapchain_image.state,
            Access::COLOR_ATTACHMENT_WRITE, vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL,
            0..1, 0..1, false,
        );
        encoder.memory_barrier(Access::CLEAR, Access::VERTEX_READ);
        encoder.emit_barriers();

        // Begin dynamic render pass
        let mut pass = encoder.begin_rendering()
            .render_area(IVec2::ZERO, current.extent().xy())
            .color_attachment(0, |mut x| {
                x.image_layout(vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL)
                    .clear([1.0, 0.0, 0.0, 0.0])
                    .store(true)
                    .view(current.srgb_view().unwrap());
            })
            .begin();

        if let Some(pipeline) = pipeline {
            let pipeline = pass.retain(pipeline.clone().into_inner());
            pass.bind_pipeline(pipeline);
            pass.set_viewport(0, &[vk::Viewport {
                width: current.extent().x as f32,
                height: current.extent().y as f32,
                max_depth: 1.0,
                ..Default::default()
            }]);
            pass.set_scissor(0, &[vk::Rect2D {
                extent: vk::Extent2D {
                    width: current.extent().x,
                    height: current.extent().y,
                },
                ..Default::default()
            }]);
            pass.bind_vertex_buffers(0, [buffer].into_iter());
            pass.draw(0..3, 0..1);
        }
    });
}
```

## Custom Submission Sets

You can create your own submission sets for additional queues or workloads:

```rust
use bevy_pumicite::PumiciteApp;

#[derive(Debug, SystemSet, Hash, PartialEq, Eq, Clone, Copy)]
struct MyComputeSet;

// Register the submission set with a queue
app.add_submission_set::<ComputeQueue>(MyComputeSet);

// Add systems to it
app.add_systems(PostUpdate, my_compute_system.in_set(MyComputeSet));
```

Each submission set gets its own `CommandPool`, `Timeline`, and `CommandEncoder`.
Systems in different submission sets can record command buffers **in parallel** if they
target different queues.

## Summary

In this chapter you learned:

- **`bevy_pumicite::DefaultPlugins`** replaces Bevy's renderer with a Vulkan backend
- **Plugin ordering** matters: instance plugins before `PumicitePlugin`, device plugins
  after
- **`PumiciteApp`** configures extensions, features, and queues on the `App`
- **SubmissionSet** map system sets to `vkQueueSubmit` calls; a `ScheduleBuildPass`
  automatically sandwiches your systems between prelude (allocate + begin) and submission
  (end + submit)
- **RenderSet** map system sets to Vulkan dynamic rendering render passes within a
  submission set; a configuration system begins the render pass, and other systems draw
  into it via `SubmissionState::render()`
- **`SubmissionState`** gives systems access to the shared `CommandEncoder` via `record()`
  and `render()`
- **`SwapchainImage`** provides the current frame's image with built-in `ResourceState`
- **Ring buffers** (`DeviceLocalRingBuffer`, `UniformRingBuffer`, `HostVisibleRingBuffer`)
  handle per-frame transient data
- **Queue aliasing** transparently handles GPUs with fewer queue families

---

Next: [Chapter 4: Resource Management](./Resource%20Management)
