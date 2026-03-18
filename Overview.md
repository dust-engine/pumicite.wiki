# Overview

## Why Pumicite?

Bevy currently uses [wgpu](https://wgpu.rs/) exclusively for rendering. wgpu is popular in the
Rust ecosystem for its safety guarantees, but its design philosophy prioritizes safety over giving
you direct control of the GPU. That's a fair trade-off for many use cases, but for rendering
engineers who need precise control over synchronization, memory, and pipeline state, it feels
restrictive.

Over the past few years, major community efforts went into making the Bevy renderer more
GPU-driven to minimize CPU overhead. But the fundamental mismatch between wgpu's abstraction level
and what a high-performance renderer needs has continued to influence design decisions and make the
rendering API harder to work with than it should be. Notably, the developers of
[Tiny Glade](https://pouncelight.games/tinyglade/) chose to use Bevy's ECS without the built-in
renderer, opting to write their own rendering backend instead.

Pumicite is a Vulkan wrapper built for Bevy that provides the essential tools to write
an efficient and flexible Vulkan application, but leaves enough room for you to fine tune your
application and make the best out of Vulkan.

## The Render Graph

When it comes to the topic of "making Vulkan easier to use", a render graph is typically where
most people end up with. Compared to an execution graph (like Bevy's ECS scheduler), a typical
Vulkan render graph implementation also needs to deal with:
- GPU Synchronization
- Pipeline Barriers
- Image Layout Transitions
- Queue Family Ownership Transfers
- Memory Aliasing
- Render Pass Merging
- Resource Lifetime Management
- Parallel Command Buffer Recording
- Command Buffer Optimizations

We believe that Bevy's ECS scheduler has the foundation in place to build an ergonomic render graph. 
**Pumicite provides the utilities you need to turn Bevy's ECS scheduler into a Vulkan render graph.**

- **Dependency tracking** -- Bevy understands which systems read and write which resources and
  schedules them accordingly.
- **Automatic mutual exclusion** -- If two systems mutably access the same resource, the scheduler
  ensures they never run concurrently. No explicit mutexes required.
- **Static schedule structure** -- Bevy schedules are built once and reused every frame, unlike
  traditional render graphs that are rebuilt per frame.

Instead of building a render graph abstraction on top of Bevy, Pumicite treats **Bevy systems as
render graph nodes** and **system ordering as node dependencies**. A schedule build pass
automatically handles command buffer allocation, barrier insertion, and queue submission.

## Key Concepts

Pumicite introduces four major ideas. Each one solves a specific piece of the Vulkan usability
puzzle.

### 1. GPUMutex: Cross-Queue Synchronization

Vulkan requires you to manually synchronize access across queues (render, compute, transfer) using
semaphores. Getting this wrong leads to GPU crashes or corruption.

A `GPUMutex<T>` wraps a resource with a timeline semaphore. When you `lock` a `GPUMutex` on a
`CommandEncoder`:

1. The current command buffer records a **wait** on the timeline semaphore -- so it waits for
   whoever last used this resource to finish.
2. The semaphore inside the `GPUMutex` gets **swapped** to the semaphore that the current command
   buffer will signal upon completion -- so the next consumer of this resource will wait for you.
3. When a `GPUMutex` is **dropped** while GPU work is still pending, the inner resource is sent to
   a recycler thread that waits for the semaphore to signal before dropping it.

```rust
// Lock a GPU resource for use in the current command buffer
// 'a represents the command buffer lifetime
let image: &'a Image = encoder.lock(&gpu_mutex_image, vk::PipelineStageFlags2::CLEAR);

// `image` is now a reference tied to the command buffer's lifetime.
// Cross-queue and cross-submission synchronization happens automatically.
encoder.clear_color_image_with_layout(
    image, // The encoder enforces that the reference must outlive 'a.
    &vk::ClearColorValue { float32: [0.0, 0.0, 0.0, 1.0] },
    vk::ImageLayout::TRANSFER_DST_OPTIMAL,
);
```

`GPUMutex` is also useful on the CPU timeline -- you can wait on it synchronously with
`unwrap_block()` or asynchronously with `unwrap_block_async()`. A recycler thread bridges Rust
async and `vkWaitSemaphores`, efficiently waiting on many semaphores at once and waking async tasks
as they signal.

### 2. Resource State Tracking: "Trust but Verify"

Vulkan requires you to manually insert pipeline barriers and image layout transitions. This is manageable
only if you have a global view over everything your GPU is doing. In practice we often only have a local
view on how a limited set of resources will be used within a single function. We have no idea how the
resource was used before the function scope, how it will be used after the function scope, and what else can
overlap with the workload that the current function scope defines.

With traditional resource state tracking approaches you always pay some CPU cost one way or another.
Pumicite takes a different approach: **trust the developer to track state themselves**, with the
Vulkan synchronization validation layer (`syncval`) as a safety net.

The basic idea: when you can't figure out the state of a resource locally, **ask the caller to
pass it in**. The caller can store the `ResourceState` alongside the resource -- in an ECS resource, a
component -- and that becomes your state. If the resource is transient, the caller can also store
the `ResourceState` on the stack - and that's equivalent to the
["interim barrier"](https://vulkan.org/user/pages/09.events/vulkanised-2024/vulkanised-2024-grigory-dzhavadyan.pdf)
approach.

```rust
// Store state alongside your resource -- you choose where and how
#[derive(Resource)]
struct RenderTarget {
    image: GPUMutex<Image>,
    state: ResourceState,  // Persists across systems and frames
}
```

The vast majority of resources are read-only static assets where you know the expected layout. In
those cases, you can skip tracking entirely. When you do need tracking, you call `use_resource` or
`use_image_resource` on the encoder, which accumulates the necessary barriers:

```rust
encoder.use_image_resource(
    image,
    &mut state,                          // Your tracked state
    Access::COLOR_ATTACHMENT_WRITE,      // How you're about to use it
    vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL,
    0..1,                                // Mip levels
    0..1,                                // Array layers
    false,                               // Don't discard previous content
);
encoder.emit_barriers();  // Batch and emit all accumulated barriers
```

You also choose the tracking granularity. One state per resource, one per mip level, or even
multiple resources sharing a single state -- whatever makes sense for your use case.

When you use these states in Bevy system parameters, the ECS scheduler understands that you'll be
modifying a resource state and ensures no other system touches the same state concurrently. You get
concurrency safety from the ECS for free.

### 3. System-as-Render-Graph

Rather than defining a render graph as a separate data structure, you express your rendering
pipeline as Bevy systems with explicit ordering:

```rust
app.add_systems(
    PostUpdate,
    (
        shadow_pass,
        gbuffer_pass,
        lighting_pass,
        post_processing,
        gui_pass,
    ).chain().in_set(DefaultRenderSet),
);
```

Each system records commands into a shared `CommandEncoder`. Behind the scenes, a
**ScheduleBuildPass** transforms these system sets into Vulkan submissions:

- Each **SubmissionSet** corresponds to one `vkQueueSubmit` call.
- Each **RenderSet** corresponds to one Vulkan dynamic rendering render pass within a submission
  set. A configuration system begins the render pass, and other systems in the set draw into it.
- Systems within a single submission set are serialized (they share a command pool), but systems
  in different submission sets can record command buffers **in parallel**.
- `vkQueueSubmit` calls are also made in parallel when they target different queues.
- Within a submission set, the scheduler minimizes transitions between render and compute
  workloads using a modified topological sort. This avoids expensive render/compute switching on
  tile-based GPUs.

Queues are ECS resources too. `RenderQueue`, `ComputeQueue`, and `TransferQueue` can alias the
same underlying Vulkan queue if the physical device doesn't provide enough queues -- and if that
happens, the ECS scheduler automatically serializes submissions.

### 4. Async Command Recording (Experimental)

Commands can be recorded using Rust's async/await syntax. Within an async recording block, you can
`yield` to emit barriers and allow the executor to batch barriers from multiple futures:

```rust
command_pool.record_future(&mut command_buffer, async |encoder| {
    let image = encoder.lock(&image, vk::PipelineStageFlags2::CLEAR);
    encoder.use_image_resource(
        image, &mut state, Access::CLEAR,
        vk::ImageLayout::TRANSFER_DST_OPTIMAL, 0..1, 0..1, false,
    );
    yield_now().await;  // Emit barriers, resume after

    encoder.clear_color_image_with_layout(
        &*image,
        &vk::ClearColorValue { uint32: [0, 0, 1, 2] },
        vk::ImageLayout::TRANSFER_DST_OPTIMAL,
    );
});
```

The architecture is designed so that once Rust coroutines stabilize, the executor can merge and
optimize pipeline barriers across systems -- not just within a single system.

## System Requirements

- **Rust**: Nightly (pumicite uses several unstable features)
- **Vulkan**: 1.2+ with `VK_KHR_descriptor_indexing`, `VK_KHR_synchronization2`, and
  `VK_KHR_timeline_semaphore`
- **Platform**: Windows, macOS (via MoltenVK or KosmicKrisp), or Linux

## What You'll Learn

This tutorial walks through Pumicite from the ground up:

1. **Overview** -- You are here. Motivation, philosophy, and key concepts.
2. **Getting Started** -- Setting up a project, creating a device, and submitting your first
   command buffer.
3. **Resource Management** -- Buffers, images, memory allocation, and the `GPUMutex` lifecycle.
4. **Synchronization** -- Resource state tracking, pipeline barriers, and cross-queue
   synchronization in practice.
5. **Bevy Integration** -- Using `bevy_pumicite` to build a rendering pipeline with the ECS
   scheduler.
6. **Compute** -- Compute shaders, dispatch, and GPU-driven workflows.
7. **Rendering** -- Dynamic rendering, graphics pipelines, and drawing geometry.
8. **Bindless** -- Descriptor heaps and bindless resource indexing.
9. **Ray Tracing** -- Acceleration structures and ray tracing pipelines.

Each chapter builds on the previous one with working code examples drawn from the
[examples/](../examples/) directory.

## Quick Look: Hello Pumicite

Here is the smallest possible Pumicite program -- no Bevy, no window, just Vulkan. It creates a
device, allocates an image, clears it on the GPU, and waits for completion:

```rust
use ash::vk;
use pumicite::{prelude::*, command::CommandPool, sync::Timeline, utils::future::yield_now};

fn main() {
    // Create a device and queue using system defaults
    let (device, mut queue) = Device::create_system_default().unwrap();
    let allocator = Allocator::new(device.clone()).unwrap();
    let mut timeline = Timeline::new(device.clone()).unwrap();

    // Set up command recording
    let mut command_pool = CommandPool::new(device.clone(), 0).unwrap();
    let mut command_buffer = command_pool.alloc().unwrap();
    timeline.schedule(&mut command_buffer);
    command_pool.begin(&mut command_buffer).unwrap();

    // Create a GPU image
    let image = Image::new_private(
        allocator,
        &vk::ImageCreateInfo {
            image_type: vk::ImageType::TYPE_2D,
            format: vk::Format::R8G8B8A8_UINT,
            extent: vk::Extent3D { width: 128, height: 128, depth: 1 },
            mip_levels: 1,
            array_layers: 1,
            samples: vk::SampleCountFlags::TYPE_1,
            tiling: vk::ImageTiling::LINEAR,
            usage: vk::ImageUsageFlags::TRANSFER_DST,
            initial_layout: vk::ImageLayout::UNDEFINED,
            ..Default::default()
        },
    ).unwrap();

    // Wrap in GPUMutex and create a resource state
    let image = GPUMutex::new(image);
    let mut resource_state = ResourceState::default();

    // Record commands using async syntax
    command_pool.record_future(&mut command_buffer, async |encoder| {
        let image = encoder.lock(&image, vk::PipelineStageFlags2::CLEAR);
        encoder.use_image_resource(
            image, &mut resource_state, Access::CLEAR,
            vk::ImageLayout::TRANSFER_DST_OPTIMAL, 0..1, 0..1, false,
        );
        yield_now().await;

        encoder.clear_color_image_with_layout(
            &*image,
            &vk::ClearColorValue { uint32: [0, 0, 1, 2] },
            vk::ImageLayout::TRANSFER_DST_OPTIMAL,
        );
    });

    // Submit and wait
    command_pool.finish(&mut command_buffer).unwrap();
    queue.submit(&mut command_buffer).unwrap();
    command_buffer.block_until_completion().unwrap();
    command_pool.free(command_buffer);
}
```

And here is the same task using Bevy -- a window that clears to a cycling color:

```rust
use bevy::prelude::*;
use bevy_pumicite::prelude::*;

fn main() {
    let mut app = bevy::app::App::new();
    app.add_plugins(bevy_pumicite::DefaultPlugins);
    app.add_systems(PostUpdate, clear.in_set(DefaultRenderSet));
    app.run();
}

fn clear(
    mut swapchain_image: Query<&mut SwapchainImage, With<bevy::window::PrimaryWindow>>,
    mut state: SubmissionState,
    time: Res<Time>,
) {
    let Ok(mut swapchain_image) = swapchain_image.single_mut() else {
        return;
    };

    let hue = (time.elapsed_secs() * 72.0) % 360.0;
    let color = bevy::color::Hsla::new(hue, 0.8, 0.5, 1.0);
    let rgba: bevy::color::Srgba = color.into();

    state.record(|encoder| {
        let Some(current_swapchain_image) = swapchain_image.current_image() else {
            return;
        };
        let current_swapchain_image =
            encoder.lock(current_swapchain_image, vk::PipelineStageFlags2::CLEAR);
        encoder.use_image_resource(
            current_swapchain_image, &mut swapchain_image.state,
            Access::CLEAR, vk::ImageLayout::TRANSFER_DST_OPTIMAL, 0..1, 0..1, false,
        );
        encoder.emit_barriers();
        encoder.clear_color_image_with_layout(
            current_swapchain_image,
            &vk::ClearColorValue { float32: rgba.to_f32_array() },
            vk::ImageLayout::TRANSFER_DST_OPTIMAL,
        );
    });
}
```

Notice how the Bevy version doesn't create a device, allocate command buffers, or manage
submissions -- `bevy_pumicite::DefaultPlugins` and the `SubmissionState` system parameter handle all
of that. You write systems that record commands, and the framework takes care of the rest.

---

Next: [Chapter 2: Getting Started](./Getting%20Started)
