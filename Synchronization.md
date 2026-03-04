# Synchronization

This chapter covers how Pumicite handles pipeline barriers, image layout transitions,
and cross-queue synchronization. The goal: you declare how you're about to use a
resource, and the framework computes the minimal synchronization required.

## The Problem

Vulkan requires you to manually synchronize GPU operations by calling
`vkCmdPipelineBarrier2`. Specifically, you must:

1. **Order execution** -- ensure pipeline stage A finishes before stage B starts
2. **Make memory visible** -- flush caches so writes from A are visible to reads in B
3. **Transition image layouts** -- images must be in the correct layout for each operation
4. **Transfer queue ownership** -- for resources shared between queue families

This is manageable when you have full visibility over everything your GPU is doing. But
in practice, each function or system only has a *local* view of its own work. You don't
know how a resource was used before your function was called, or how it will be used
after. Another developer can insert a system between yours and the one you assumed would
run next.

## ResourceState: Tracking Access History

`ResourceState` solves this by carrying the access history with the resource. Each
system reads the current state, declares what it needs, and the framework computes the
minimal barrier.

A `ResourceState` remembers four things:

```rust
pub struct ResourceState {
    pub write: Access,                     // Last write (stage + access flags)
    pub reads: vk::PipelineStageFlags2,    // Stages that have read since the last write
    pub layout: vk::ImageLayout,           // Current image layout
    pub queue_family: u32,                 // Owning queue family
}
```

### Where to Store It

**Pattern 1: Alongside persistent resources.** Store the state in the same struct as
your resource. It persists across systems and frames.

```rust
#[derive(Resource)]
struct RenderTarget {
    image: GPUMutex<Image>,
    state: ResourceState,
}
```

When you use these as Bevy system parameters, the ECS scheduler understands that
you'll be modifying the state and ensures no other system touches the same state
concurrently.

**Pattern 2: On the stack for transient resources.** If a resource is created and
destroyed within a single scope, a stack-local state is sufficient.

```rust
fn generate_mips(encoder: &mut CommandEncoder<'_>, image: &Image) {
    let mut state = ResourceState::default();
    // ... use exclusively within this function
}
// State is lost here. Only do this if the resource is transient
// or will become read-only with a well-known layout after this point.
```

**Pattern 3: Multiple resources, one state.** If resources are always used together,
you can track them with a single state to reduce overhead.

```rust
struct GBuffer {
    textures: GPUMutex<GBufferTextures>,  // depth, normal, albedo, specular
    state: ResourceState,                  // Tracks all four together
}
```

### Tracking Granularity

You choose the granularity:

- **One state per resource** -- simple, low overhead, slightly over-synchronizes
- **One state per subresource** -- precise but more CPU work (e.g., per mip level for
  mipmap generation)
- **One state per group** -- resources that are always used together share one state

Start with whole-resource tracking. Fine-grained tracking is only worth the CPU cost
for specific scenarios like mipmap generation or sparse resources.

## Access Patterns

An `Access` describes both *when* (pipeline stage) and *how* (access flags) a resource
is used:

```rust
pub struct Access {
    pub stage: vk::PipelineStageFlags2,
    pub access: vk::AccessFlags2,
}
```

Pumicite provides constants for common patterns:

| Constant | Stage | Access |
|---|---|---|
| `Access::VERTEX_READ` | `VERTEX_INPUT` | `VERTEX_ATTRIBUTE_READ` |
| `Access::FRAGMENT_SAMPLED_READ` | `FRAGMENT_SHADER` | `SHADER_SAMPLED_READ` |
| `Access::COMPUTE_READ` | `COMPUTE_SHADER` | `SHADER_READ` |
| `Access::COMPUTE_WRITE` | `COMPUTE_SHADER` | `SHADER_WRITE` |
| `Access::COLOR_ATTACHMENT_WRITE` | `COLOR_ATTACHMENT_OUTPUT` | `COLOR_ATTACHMENT_WRITE` |
| `Access::COPY_READ` | `COPY` | `TRANSFER_READ` |
| `Access::COPY_WRITE` | `COPY` | `TRANSFER_WRITE` |
| `Access::CLEAR` | `CLEAR` | `TRANSFER_WRITE` |
| `Access::BLIT_SRC` | `BLIT` | `TRANSFER_READ` |
| `Access::BLIT_DST` | `BLIT` | `TRANSFER_WRITE` |
| `Access::RTX_READ` | `RAY_TRACING_SHADER_KHR` | `SHADER_READ` |
| `Access::RTX_WRITE` | `RAY_TRACING_SHADER_KHR` | `SHADER_WRITE` |

You can also construct custom access patterns:

```rust
let access = Access {
    stage: vk::PipelineStageFlags2::COMPUTE_SHADER,
    access: vk::AccessFlags2::SHADER_WRITE | vk::AccessFlags2::SHADER_READ,
};
```

## Declaring Resource Usage

The `CommandEncoder` provides three methods for declaring how you're about to use a
resource. Each one computes the necessary barrier and accumulates it internally.

### `use_resource` -- Global Memory Barriers

For buffers where you don't need fine-grained per-buffer barriers:

```rust
encoder.use_resource::<()>(&mut state, Access::COMPUTE_WRITE);
encoder.emit_barriers();
// ... dispatch compute work ...

encoder.use_resource::<()>(&mut state, Access::VERTEX_READ);
encoder.emit_barriers();
// ... draw calls ...
```

This generates a global `VkMemoryBarrier2`. Simple and efficient for most cases.

### `use_image_resource` -- Image Barriers with Layout Transitions

For images, which require layout transitions:

```rust
encoder.use_image_resource(
    image,
    &mut state,
    Access::COLOR_ATTACHMENT_WRITE,
    vk::ImageLayout::COLOR_ATTACHMENT_OPTIMAL,
    0..1,   // mip levels
    0..1,   // array layers
    false,  // don't discard previous content
);
encoder.emit_barriers();
```

When `discard_content` is `true`, the barrier uses `VK_IMAGE_LAYOUT_UNDEFINED` as the
old layout, telling the driver it can skip preserving the image contents. Use this for
render targets at the start of a frame.

### `use_buffer_resource` -- Per-Buffer Barriers

For fine-grained buffer synchronization with per-buffer barriers:

```rust
encoder.use_buffer_resource(buffer, &mut state, Access::COMPUTE_WRITE);
encoder.emit_barriers();
```

This creates a `VkBufferMemoryBarrier2` scoped to the specific buffer range. It has
higher CPU overhead than `use_resource`, so only use it if you measure a GPU performance
benefit from the finer granularity.

### Manual Barriers

You can also insert barriers directly without ResourceState tracking:

```rust
// Global memory barrier
encoder.memory_barrier(Access::CLEAR, Access::VERTEX_READ);

// Image barrier with explicit layouts
encoder.image_barrier(
    image,
    Access::COPY_WRITE,
    Access::FRAGMENT_SAMPLED_READ,
    vk::ImageLayout::TRANSFER_DST_OPTIMAL,
    vk::ImageLayout::SHADER_READ_ONLY_OPTIMAL,
    0..1,
    0..1,
);

encoder.emit_barriers();
```

Manual barriers are useful for one-off transitions where carrying around a ResourceState
isn't worth it -- for example, transitioning a freshly uploaded texture to its final
layout.

## Barrier Batching

Barriers are not emitted immediately. They accumulate until you call `emit_barriers()`,
which records a single `vkCmdPipelineBarrier2` with all pending barriers:

```rust
// These accumulate internally
encoder.use_image_resource(color, &mut color_state, Access::COLOR_ATTACHMENT_WRITE, ...);
encoder.use_image_resource(depth, &mut depth_state, Access::EARLY_FRAGMENT_TEST_WRITE, ...);
encoder.memory_barrier(Access::CLEAR, Access::VERTEX_READ);

// One vkCmdPipelineBarrier2 call for all three
encoder.emit_barriers();
```

In async recording (`record_future`), `yield_now().await` triggers barrier emission:

```rust
command_pool.record_future(&mut command_buffer, async |encoder| {
    encoder.use_image_resource(image, &mut state, ...);
    yield_now().await;  // emits barriers here
    // ... record commands ...
});
```

## The Transition Algorithm

Understanding how `ResourceState::transition()` works helps you reason about what
barriers will be generated.

The algorithm handles four cases:

### 1. First Use

If the resource has never been accessed (default state), no barrier is needed -- unless
a layout transition is required.

```rust
let mut state = ResourceState::default();
encoder.use_resource::<()>(&mut state, Access::COMPUTE_WRITE);
// No barrier -- first use, nothing to wait for
```

### 2. Read After Read

If the new access is a read and the data was already made visible by a prior
write-to-read barrier, no additional barrier is needed. The key insight: if a barrier
made data visible at the vertex shader stage, it's automatically visible at all later
stages (fragment shader, color attachment output, etc.).

```rust
// After a compute write...
encoder.use_resource::<()>(&mut state, Access::VERTEX_READ);
encoder.emit_barriers();  // barrier: COMPUTE_WRITE → VERTEX_READ

encoder.use_resource::<()>(&mut state, Access::FRAGMENT_SAMPLED_READ);
// No barrier! Fragment shader is later than vertex shader.
// The data is already visible.
```

But if the second read is at an *earlier* stage, or on an unrelated pipeline, a new
execution barrier (without memory dependency) is inserted:

```rust
encoder.use_resource::<()>(&mut state, Access::FRAGMENT_SAMPLED_READ);
encoder.emit_barriers();

encoder.use_resource::<()>(&mut state, Access::VERTEX_READ);
encoder.emit_barriers();
// Execution-only barrier: FRAGMENT_SHADER → VERTEX_SHADER
// No memory dependency needed -- data is already visible from the original write
```

### 3. Write After Read (WAR)

When inserting a write after reads, you only need an execution dependency -- wait for
the reads to finish, but no cache flush is needed. This is because writes don't make
prior reads stale; they just mustn't overlap.

```rust
encoder.use_resource::<()>(&mut state, Access::VERTEX_READ);
encoder.emit_barriers();

encoder.use_resource::<()>(&mut state, Access::COMPUTE_WRITE);
encoder.emit_barriers();
// Execution-only barrier: VERTEX_INPUT → COMPUTE_SHADER
// No access flags -- WAR only needs ordering, not memory visibility
```

Exception: if a layout transition is involved, the destination access mask is preserved
because the layout transition itself is a write operation.

### 4. Write After Write (WAW)

A full memory barrier is needed to ensure the previous write is flushed before the new
write begins:

```rust
encoder.use_resource::<()>(&mut state, Access::COMPUTE_WRITE);
encoder.emit_barriers();

encoder.use_resource::<()>(&mut state, Access::COMPUTE_WRITE);
encoder.emit_barriers();
// Full barrier: COMPUTE_SHADER/SHADER_WRITE → COMPUTE_SHADER/SHADER_WRITE
```

## Cross-Queue Synchronization with GPUMutex

Pipeline barriers synchronize work *within* a command buffer (or within the same
queue submission). For synchronization *across* different submissions or queues,
you need semaphores. This is where `GPUMutex` comes in.

When you `encoder.lock()` a `GPUMutex`:

1. The mutex records which timeline semaphore the current command buffer will signal
2. If a *different* command buffer previously locked this mutex, the encoder
   automatically adds a semaphore wait
3. The reference you get back is tied to the command buffer's GPU execution lifetime

```rust
// Submission 1: write to the image
let image_ref = encoder.lock(&gpu_image, vk::PipelineStageFlags2::COLOR_ATTACHMENT_OUTPUT);
encoder.use_image_resource(image_ref, &mut state, Access::COLOR_ATTACHMENT_WRITE, ...);
// ... record draw commands ...
// On submit: signals timeline semaphore at timestamp N

// Submission 2: read from the image (possibly on a different queue)
let image_ref = encoder.lock(&gpu_image, vk::PipelineStageFlags2::FRAGMENT_SHADER);
// encoder automatically adds: wait for timeline semaphore >= N
encoder.use_image_resource(image_ref, &mut state, Access::FRAGMENT_SAMPLED_READ, ...);
```

The semaphore wait is scoped to the pipeline stage you specify in `lock()`. This means
the GPU can start earlier stages of the second command buffer before the first one
finishes -- only the stage that actually reads the resource waits.

### Same Timeline, No Wait Needed

If both command buffers are on the same timeline, no additional semaphore wait is
needed -- the timeline already guarantees ordering. `GPUMutex` detects this case and
skips the wait.

### Deferred Cleanup

When a `GPUMutex` is dropped while GPU work is still pending:

1. The inner resource is sent to the recycler thread
2. The recycler waits for the timeline semaphore to signal using
   `vkWaitSemaphores` with `ANY` flag
3. Once signaled, the resource is dropped safely

This means you can let a `GPUMutex<Image>` go out of scope on the CPU without worrying
about GPU use-after-free.

## The Recycler Thread

The recycler thread is spawned automatically when you create a `Device`. It efficiently
handles deferred drops for all `GPUMutex` instances:

1. **Receive** -- Collects retired resources from a channel, grouped by semaphore
2. **Wait** -- Calls `vkWaitSemaphores` with `ANY` flag to wait on all pending
   semaphores at once
3. **Cleanup** -- Drops resources whose semaphores have signaled

The `ANY` flag is key -- it means the thread wakes up as soon as *any* semaphore
signals, rather than waiting for all of them. This gives prompt cleanup without busy
polling.

## Putting It All Together

Here's a complete example showing resource state tracking and cross-submission
synchronization:

```rust
use ash::vk;
use pumicite::{prelude::*, command::CommandPool, sync::Timeline, utils::future::yield_now};

fn main() {
    let (device, mut queue) = Device::create_system_default().unwrap();
    let allocator = Allocator::new(device.clone()).unwrap();
    let mut timeline = Timeline::new(device.clone()).unwrap();
    let mut pool = CommandPool::new(device.clone(), queue.family_index()).unwrap();

    // Create an image wrapped in GPUMutex
    let image = Image::new_private(allocator, &vk::ImageCreateInfo {
        image_type: vk::ImageType::TYPE_2D,
        format: vk::Format::R8G8B8A8_UNORM,
        extent: vk::Extent3D { width: 256, height: 256, depth: 1 },
        mip_levels: 1,
        array_layers: 1,
        samples: vk::SampleCountFlags::TYPE_1,
        tiling: vk::ImageTiling::OPTIMAL,
        usage: vk::ImageUsageFlags::TRANSFER_DST | vk::ImageUsageFlags::SAMPLED,
        initial_layout: vk::ImageLayout::UNDEFINED,
        ..Default::default()
    }).unwrap();
    let image = GPUMutex::new(image);
    let mut image_state = ResourceState::default();

    // --- Command buffer 1: Clear the image ---
    let mut cb1 = pool.alloc().unwrap();
    timeline.schedule(&mut cb1);
    pool.begin(&mut cb1).unwrap();

    pool.record(&mut cb1, |encoder| {
        let image = encoder.lock(&image, vk::PipelineStageFlags2::CLEAR);
        encoder.use_image_resource(
            image, &mut image_state,
            Access::CLEAR, vk::ImageLayout::TRANSFER_DST_OPTIMAL,
            0..1, 0..1, true,  // discard previous content
        );
        encoder.emit_barriers();
        encoder.clear_color_image_with_layout(
            image,
            &vk::ClearColorValue { float32: [1.0, 0.0, 0.0, 1.0] },
            vk::ImageLayout::TRANSFER_DST_OPTIMAL,
        );
    });

    pool.finish(&mut cb1).unwrap();
    queue.submit(&mut cb1).unwrap();

    // --- Command buffer 2: Transition to shader-readable ---
    // The GPUMutex tracks that cb1 is using the image.
    // When cb2 locks it, a semaphore wait is added automatically.
    let mut cb2 = pool.alloc().unwrap();
    timeline.schedule(&mut cb2);
    pool.begin(&mut cb2).unwrap();

    pool.record(&mut cb2, |encoder| {
        let image = encoder.lock(&image, vk::PipelineStageFlags2::FRAGMENT_SHADER);
        // Semaphore wait was added by lock() -- cb2 waits for cb1 to finish.
        // But since both are on the same timeline, no extra wait is needed.
        encoder.use_image_resource(
            image, &mut image_state,
            Access::FRAGMENT_SAMPLED_READ, vk::ImageLayout::SHADER_READ_ONLY_OPTIMAL,
            0..1, 0..1, false,
        );
        encoder.emit_barriers();
        // Image is now SHADER_READ_ONLY_OPTIMAL -- ready for sampling.
    });

    pool.finish(&mut cb2).unwrap();
    queue.submit(&mut cb2).unwrap();
    cb2.block_until_completion().unwrap();

    pool.free(cb1);
    pool.free(cb2);
}
```

## Summary

In this chapter you learned:

- **`ResourceState`** tracks a resource's access history (last write, pending reads,
  layout, queue family) to compute minimal barriers
- **`Access`** pairs a pipeline stage with access flags to describe how a resource is used
- **`use_resource`**, **`use_image_resource`**, and **`use_buffer_resource`** declare
  usage and accumulate barriers; **`emit_barriers`** records them in a single
  `vkCmdPipelineBarrier2` call
- The **transition algorithm** optimizes for read-after-read (no barrier), WAR
  (execution-only), and WAW (full memory barrier)
- **`GPUMutex`** handles cross-submission synchronization via timeline semaphores,
  with automatic semaphore waits inserted by `encoder.lock()`
- The **recycler thread** safely defers resource destruction until the GPU is done

---

Next: [Chapter 6: Compute](./Compute)
