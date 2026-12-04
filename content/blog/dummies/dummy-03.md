+++
title = "Notes on fixed timesteps"
description = "Decoupling simulation from rendering, again, properly this time."
date = 2025-02-05
draft = true

[taxonomies]
tags = ["games", "rust"]
+++

This is a dummy post for testing the blog layout. The text is filler, but it is long enough to show how paragraphs, headings and code sit together on the page.

A second paragraph keeps the reading time honest and shows the spacing between blocks. Real posts will replace all of this.

## An example

```rust
let mut accumulator = Duration::ZERO;
loop {
    accumulator += clock.tick();
    while accumulator >= STEP {
        world.update(STEP);
        accumulator -= STEP;
    }
    renderer.draw(&world, accumulator.as_secs_f32() / STEP.as_secs_f32());
}
```

The code above is only there to show highlighting for rust.
