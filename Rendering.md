# Rendering

This chapter covers dynamic rendering, graphics pipelines, vertex input, draw commands,
and depth testing. Where the previous chapter ran shader invocations with `dispatch`,
this chapter runs them with `draw` -- feeding vertices through a pipeline that
rasterizes triangles into pixels.

## Dynamic Rendering

Pumicite uses Vulkan's dynamic rendering (`VK_KHR_dynamic_rendering`, core in Vulkan
1.3). This eliminates the legacy `VkRenderPass` and `VkFramebuffer` objects -- you
specify attachments directly when you begin rendering.

Enable the extension and feature before using it:

```rust
app.add_device_extension::<ash::khr::dynamic_rendering::Meta>().unwrap();
app.enable_feature::<vk::PhysicalDeviceDynamicRenderingFeatures>(
    |x| &mut x.dynamic_rendering,
).unwrap();
```

### Beginning a Render Pass

Use the builder returned by `encoder.begin_rendering()`:

```rust
let mut pass = encoder.begin_rendering()
    .render_area(IVec2::ZERO, UVec2::new(width, height))
    .color_attachment(0, |a| {
        a.image_layout(vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL)
            .clear([0.0, 0.0, 0.0, 1.0])
            .store(true)
            .view(&color_view);
    })
    .begin();

// ... draw commands ...

pass.end();
```

The `RenderPassBuilder` configures:

- **`render_area(offset, extent)`** -- The region of attachments to render. Fragments
  outside this area are undefined.
- **`color_attachment(index, builder)`** -- Configures a color attachment at the given
  location index (matching the fragment shader output).
- **`depth_attachment(builder)`** -- Configures the depth attachment.
- **`stencil_attachment(builder)`** -- Configures the stencil attachment.
- **`layer_count(n)`** -- Number of layers for multiview rendering.

### Attachment Configuration

Each attachment is configured through a `RenderPassAttachmentBuilder`:

```rust
.color_attachment(0, |a| {
    a.view(&image_view)                                        // required
        .image_layout(vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL)  // default: GENERAL
        .clear([0.0, 0.0, 0.0, 1.0])                             // clear to black
        .store(true);                                             // write results back
})
```

| Method | Description |
|---|---|
| `view(image_view)` | The image view to render into (required) |
| `image_layout(layout)` | Layout during rendering (default: `GENERAL`) |
| `clear(value)` | Clear to a value at start (sets load op to `CLEAR`) |
| `load(true)` | Preserve previous contents (sets load op to `LOAD`) |
| `store(true/false)` | Whether to write results back (`STORE` vs `NONE`) |
| `resolve_mode(mode)` | MSAA resolve mode |
| `resolve_view(view)` | Target for MSAA resolve |

If neither `clear` nor `load` is called, the load op defaults to `DONT_CARE` --
previous contents are undefined, which is fine if you're writing every pixel.

Clear values accept several types:
- `[f32; 4]` or `Vec4` -- color attachments
- `f32` -- depth (e.g., `1.0` for far plane)
- `vk::ClearDepthStencilValue` -- combined depth/stencil

### Tile-Based Architectures

On mobile GPUs and Apple Silicon, starting a new render pass flushes tile memory to
main memory. Group multiple "subpasses" in the same render pass when possible, using
pipeline barriers with `vk::DependencyFlags::BY_REGION` between them. This keeps
framebuffer data on-tile and reduces bandwidth.

## Graphics Pipeline Configuration

Graphics pipelines are loaded as Bevy assets from `.gfx.pipeline.ron` files. Here's
the triangle example:

```ron
GraphicsPipeline(
    shaders: {
        Vertex: (
            path: "triangle/triangle.spv",
            entry_point: "vertexMain",
        ),
        Fragment: (
            path: "triangle/triangle.spv",
            entry_point: "fragmentMain",
        ),
    },
    layout: Inline(
        PipelineLayout(
            push_constants: {
                Vertex: (0, 8)
            }
        )
    ),
    vertex_bindings: {
        0: (
            stride: 24,
            input_rate: Vertex,
            attributes: {
                0: (offset: 0, format: R32G32B32_SFLOAT),
                1: (offset: 12, format: R32G32B32_SFLOAT),
            }
        )
    },
    attachments: [
        (
            blend_enable: true,
            blend_equation: (
                color: (One, Add, OneMinusSrcAlpha),
                alpha: (One, Add, OneMinusSrcAlpha),
            ),
            format: B8G8R8A8_SRGB,
        )
    ]
)
```

### Shaders

The `shaders` map assigns SPIR-V modules to pipeline stages. Supported stages:
`Vertex`, `Fragment`, `TessellationControl`, `TessellationEvaluation`, `Geometry`.

Multiple stages can share the same `.spv` file with different entry points, as shown
above.

### Vertex Input

The `vertex_bindings` map describes how vertex data is laid out in memory:

```ron
vertex_bindings: {
    0: (
        stride: 24,              // bytes per vertex
        input_rate: Vertex,      // Vertex or Instance
        attributes: {
            0: (offset: 0,  format: R32G32B32_SFLOAT),  // location 0: position
            1: (offset: 12, format: R32G32B32_SFLOAT),  // location 1: color
        }
    )
}
```

The binding index (0) matches the `first_binding` parameter in `bind_vertex_buffers`.
The attribute locations match `layout(location = N)` in the vertex shader.

For fullscreen passes that generate vertices in the shader, use an empty map:

```ron
vertex_bindings: {}
```

### Attachments

The `attachments` array describes each color attachment's format and blend state:

```ron
attachments: [
    (
        blend_enable: true,
        blend_equation: (
            color: (SrcAlpha, Add, OneMinusSrcAlpha),
            alpha: (One, Add, Zero),
        ),
        format: B8G8R8A8_SRGB,
    )
]
```

Blend factors: `Zero`, `One`, `SrcColor`, `OneMinusSrcColor`, `DstColor`,
`OneMinusDstColor`, `SrcAlpha`, `OneMinusSrcAlpha`, `DstAlpha`, `OneMinusDstAlpha`.

Blend ops: `Add`, `Subtract`, `ReverseSubtract`, `Min`, `Max`.

### Depth Testing

Enable depth testing by adding depth state and specifying the format:

```ron
GraphicsPipeline(
    // ...
    attachments: [ ... ],
    depth_test_enable: true,
    depth_write_enable: true,
    depth_format: D32_SFLOAT,
    depth_compare_op: ">="
)
```

Compare ops: `"<"`, `"=="`, `"<="`, `">"`, `"!="`, `">="`.

Reverse depth (`>=` with a clear value of `0.0`) is recommended for better floating-point
precision distribution across the depth range.

### Dynamic State

Most pipeline state can be declared as dynamic, meaning it's set at draw time rather
than baked into the pipeline. Viewports and scissors default to dynamic:

```ron
viewports: Dynamic,   // default -- set with set_viewport()
scissors: Dynamic,    // default -- set with set_scissor()
```

Other states that support dynamic mode include `topology`, `cull_mode`, `front_face`,
`depth_test_enable`, `depth_write_enable`, `depth_compare_op`, `stencil_test_enable`,
`polygon_mode`, `line_width`, `blend_constants`, and more.

Dynamic state reduces pipeline variant counts, which helps both compile time and memory
usage.

### Pipeline Variants

When you need different specialization constants or attachment formats for the same
pipeline, use `GraphicsPipelineVariant` as asset loader settings instead of
creating separate RON files:

```rust
let handle = asset_server.load_with_settings(
    "my_shader/my_shader.gfx.pipeline.ron",
    |s: &mut ron_types::GraphicsPipelineVariant| {
        s.depth_format = Some(pumicite::utils::format::Format::D24_UNORM_S8_UINT);
    },
);
```

Variants can override depth format, stencil format, color formats, and specialization
constants.

## Loading and Using Graphics Pipelines

The workflow mirrors compute pipelines from Chapter 6:

```rust
#[derive(Resource)]
struct MyPipeline {
    draw: Handle<GraphicsPipeline>,
}

fn setup(mut commands: Commands, asset_server: ResMut<AssetServer>) {
    commands.insert_resource(MyPipeline {
        draw: asset_server.load("my_shader/my_shader.gfx.pipeline.ron"),
    });
}

fn render(
    pipeline: Res<MyPipeline>,
    graphics_pipelines: Res<Assets<GraphicsPipeline>>,
    mut state: SubmissionState,
) {
    let Some(pipeline) = graphics_pipelines.get(&pipeline.draw) else {
        return;  // Still loading
    };
    state.record(|encoder| {
        // ...
    });
}
```

## Draw Commands

The `RenderPass` type provides the full range of Vulkan draw commands.

### Non-Indexed Drawing

```rust
// Upload vertices to ring buffer
let buffer = ring_buffer.allocate_buffer(vertex_size, 4);
let buffer = encoder.retain(buffer);
encoder.update_buffer(buffer, bytemuck::cast_slice(&vertices));

// ... begin render pass, bind pipeline ...

pass.bind_vertex_buffers(0, [buffer].into_iter());
pass.draw(0..3, 0..1);  // 3 vertices, 1 instance
```

`draw(vertex_range, instance_range)` uses Rust ranges. `0..3` draws vertices 0, 1, 2.
`0..1` draws a single instance.

### Indexed Drawing

For meshes with shared vertices, use an index buffer:

```rust
pass.bind_index_buffer(&index_buffer, 0, vk::IndexType::UINT32);
pass.bind_vertex_buffers(0, [vertex_buffer].into_iter());
pass.draw_indexed(0..index_count, 0..1, 0);
```

The third argument to `draw_indexed` is the vertex offset -- a value added to each
index before fetching from the vertex buffer.

### Multi-Draw

Draw multiple batches in a single API call. Uses `VK_EXT_multi_draw` if available,
otherwise falls back to individual draw calls:

```rust
pass.draw_multi(&[
    vk::MultiDrawInfoEXT { first_vertex: 0, vertex_count: 36 },
    vk::MultiDrawInfoEXT { first_vertex: 36, vertex_count: 24 },
], 0..1);
```

### Indirect Drawing

Draw parameters are read from a GPU buffer, enabling GPU-driven rendering where a
compute shader determines what to draw:

```rust
// indirect_buffer contains VkDrawIndexedIndirectCommand structs
pass.draw_indexed_indirect(&indirect_buffer, draw_count, stride);

// With a count buffer -- the GPU determines the draw count
pass.draw_indexed_indirect_count(
    &indirect_buffer,
    &count_buffer,
    max_draw_count,
    stride,
);
```

The count buffer variant (`draw_indirect_count` / `draw_indexed_indirect_count`) reads
both the draw parameters and the number of draws from GPU buffers. This is the
foundation of GPU-driven rendering -- a compute pass fills the indirect buffer and
count, then the draw call consumes them without CPU readback.

### Dynamic State

Set viewport and scissor before drawing:

```rust
pass.set_viewport(0, &[vk::Viewport {
    x: 0.0,
    y: 0.0,
    width: extent.x as f32,
    height: extent.y as f32,
    min_depth: 0.0,
    max_depth: 1.0,
}]);
pass.set_scissor(0, &[vk::Rect2D {
    offset: vk::Offset2D::default(),
    extent: vk::Extent2D { width: extent.x, height: extent.y },
}]);
```

### Accessing the Encoder from a Render Pass

`RenderPass` implements `Deref<Target = CommandEncoder>`, so you can call encoder
methods directly on it:

```rust
// These work directly on the render pass
pass.push_constants(pipeline.layout(), vk::ShaderStageFlags::VERTEX, 0, &data);
pass.push_descriptor_set(pipeline.layout(), 0, &descriptor_writes);
let retained = pass.retain(some_arc);
```

## Depth Buffers

For 3D rendering, you need a depth attachment. Create a depth image and transition it:

```rust
let depth_image = Image::new_private(
    allocator.clone(),
    &vk::ImageCreateInfo {
        image_type: vk::ImageType::TYPE_2D,
        format: vk::Format::D32_SFLOAT,
        extent: vk::Extent3D { width, height, depth: 1 },
        mip_levels: 1,
        array_layers: 1,
        samples: vk::SampleCountFlags::TYPE_1,
        tiling: vk::ImageTiling::OPTIMAL,
        usage: vk::ImageUsageFlags::DEPTH_STENCIL_ATTACHMENT,
        initial_layout: vk::ImageLayout::UNDEFINED,
        ..Default::default()
    },
)?;
let depth_view = depth_image.create_full_view()?;
```

Use it in your render pass:

```rust
encoder.use_image_resource(
    &depth_image,
    &mut depth_state,
    Access::EARLY_FRAGMENT_TEST_WRITE,
    vk::ImageLayout::DEPTH_ATTACHMENT_OPTIMAL,
    0..1, 0..1, true,  // discard previous contents each frame
);
encoder.emit_barriers();

let mut pass = encoder.begin_rendering()
    .render_area(IVec2::ZERO, extent)
    .color_attachment(0, |a| {
        a.image_layout(vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL)
            .clear([0.0, 0.0, 0.0, 1.0])
            .store(true)
            .view(&color_view);
    })
    .depth_attachment(|a| {
        a.image_layout(vk::ImageLayout::DEPTH_ATTACHMENT_OPTIMAL)
            .clear(0.0)      // 0.0 for reverse depth
            .store(true)
            .view(&depth_view);
    })
    .begin();
```

## Uploading Vertex Data

There are two common patterns for getting vertex data onto the GPU.

### Per-Frame: Ring Buffer + update_buffer

For data that changes every frame (procedural geometry, UI, debug lines), use a ring
buffer with inline updates:

```rust
let buffer = ring_buffer.allocate_buffer(vertex_data_size, 4);
let buffer = encoder.retain(buffer);
encoder.update_buffer(buffer, bytemuck::cast_slice(&vertices));
```

`update_buffer` embeds the data directly in the command stream. It's limited to 64 KB
per call, but avoids staging buffer overhead for small uploads.

Add a barrier between the transfer and vertex read:

```rust
encoder.memory_barrier(Access::CLEAR, Access::VERTEX_READ);
encoder.emit_barriers();
```

### Static: Upload Once

For mesh data that doesn't change, upload once using `Buffer::new_upload` with
`update_contents` (see Chapter 3):

```rust
let vertex_buffer = Buffer::new_upload(
    allocator, vertex_data_size, 4,
    vk::BufferUsageFlags::VERTEX_BUFFER,
)?;
vertex_buffer.update_contents(
    |slice| { slice.copy_from_slice(bytemuck::cast_slice(&vertices)); Ok(()) },
    encoder,
    &mut staging_allocator,
)?;
```

## A Complete Example

Here's the triangle example -- the simplest graphics rendering program:

```rust
use bevy::prelude::*;
use bevy_pumicite::prelude::*;
use glam::IVec2;

fn main() {
    let mut app = bevy::app::App::new();
    app.add_plugins(bevy_pumicite::DefaultPlugins);

    app.add_device_extension::<ash::khr::dynamic_rendering::Meta>().unwrap();
    app.enable_feature::<vk::PhysicalDeviceDynamicRenderingFeatures>(
        |x| &mut x.dynamic_rendering,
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

        // Upload vertices
        let buffer = ring_buffer.allocate_buffer(24 * 3, 4);
        let buffer = encoder.retain(buffer);
        encoder.update_buffer(buffer, bytemuck::cast_slice(&vertices));

        // Prepare swapchain image
        let current = encoder.lock(current, vk::PipelineStageFlags2::COLOR_ATTACHMENT_OUTPUT);
        encoder.use_image_resource(
            current, &mut swapchain_image.state,
            Access::COLOR_ATTACHMENT_WRITE, vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL,
            0..1, 0..1, false,
        );
        encoder.memory_barrier(Access::CLEAR, Access::VERTEX_READ);
        encoder.emit_barriers();

        // Begin render pass
        let mut pass = encoder.begin_rendering()
            .render_area(IVec2::ZERO, current.extent().xy())
            .color_attachment(0, |a| {
                a.image_layout(vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL)
                    .clear([0.0, 0.0, 0.0, 0.0])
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

The rendering sequence:

1. **Allocate and upload** vertex data to a ring buffer with `update_buffer`
2. **Transition** the swapchain image to `COLOR_ATTACHMENT_OPTIMAL`
3. **Barrier** between the vertex upload (transfer) and vertex read
4. **Begin** the render pass with attachment configuration
5. **Bind** the pipeline, set viewport/scissor, bind vertex buffers
6. **Draw** 3 vertices as a single triangle
7. The render pass **ends** when `pass` is dropped (or call `pass.end()` explicitly)

## Continuing a Render Pass

Sometimes you need to split render pass logic across functions while keeping the same
render pass active. Use `encoder.continue_rendering()`:

```rust
fn setup_pass(encoder: &mut CommandEncoder<'_>) {
    // ... begin_rendering() ...
}

fn draw_objects(encoder: &mut CommandEncoder<'_>) {
    if let Some(mut pass) = encoder.continue_rendering() {
        pass.bind_pipeline(&object_pipeline);
        pass.draw(0..vertex_count, 0..1);
    }
}

fn draw_ui(encoder: &mut CommandEncoder<'_>) {
    if let Some(mut pass) = encoder.continue_rendering() {
        pass.bind_pipeline(&ui_pipeline);
        pass.draw(0..quad_count * 6, 0..1);
    }
}
```

This returns `Some(RenderPass)` if a render pass is active, `None` otherwise. The
render pass stays open until you explicitly call `end()`.

## Summary

In this chapter you learned:

- **Dynamic rendering** eliminates `VkRenderPass` and `VkFramebuffer` -- attachments
  are specified inline via the `begin_rendering()` builder
- **`.gfx.pipeline.ron`** files configure vertex input, shaders, blend state, depth
  testing, and dynamic state declaratively
- **Attachment builders** configure load/store ops, clear values, and image layouts for
  each color and depth attachment
- **Draw commands** range from simple `draw()` to GPU-driven `draw_indexed_indirect_count()`
- **`RenderPass`** derefs to `CommandEncoder`, so encoder methods work directly inside
  a render pass
- **Ring buffers** with `update_buffer` handle per-frame vertex uploads efficiently
- **Pipeline variants** override formats and specialization constants without separate
  RON files

---

Next: [Chapter 8: Bindless](./Bindless)
