+++
title = "Testing game logic without a game"
description = "Pure functions make simulations easy to test."
date = 2026-10-07
draft = true

[taxonomies]
tags = ["rust", "games"]
+++

This is a dummy post for testing the blog layout. The text is filler, but it is long enough to show how paragraphs, headings and code sit together on the page.

A second paragraph keeps the reading time honest and shows the spacing between blocks. Real posts will replace all of this.

## An example

```rust
#[test]
fn tower_hits_enemy_in_range() {
    let mut world = World::with_tower_at(0, 0);
    world.spawn_enemy_at(2, 0);
    world.update(STEP);
    assert_eq!(world.enemies()[0].health, 90);
}
```

The code above is only there to show highlighting for rust.
