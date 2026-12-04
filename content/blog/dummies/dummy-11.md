+++
title = "Shipping a CLI for my bed"
description = "bed.rs talks to an adjustable bed over Bluetooth. It is as silly as it sounds."
date = 2026-06-10
draft = true

[taxonomies]
tags = ["rust", "tooling"]
+++

This is a dummy post for testing the blog layout. The text is filler, but it is long enough to show how paragraphs, headings and code sit together on the page.

A second paragraph keeps the reading time honest and shows the spacing between blocks. Real posts will replace all of this.

## An example

```rust
#[derive(Parser)]
enum Command {
    /// Raise the head of the bed
    Up { degrees: u8 },
    /// Flatten the bed
    Flat,
}
```

The code above is only there to show highlighting for rust.
