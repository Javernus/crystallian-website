+++
title = "Error handling I actually like"
description = "Results all the way down, and where that stops being fun."
date = 2026-05-06
draft = true

[taxonomies]
tags = ["rust"]
+++

This is a dummy post for testing the blog layout. The text is filler, but it is long enough to show how paragraphs, headings and code sit together on the page.

A second paragraph keeps the reading time honest and shows the spacing between blocks. Real posts will replace all of this.

## An example

```rust
fn load(path: &Path) -> Result<Config, LoadError> {
    let text = fs::read_to_string(path).map_err(LoadError::Read)?;
    toml::from_str(&text).map_err(LoadError::Parse)
}
```

The code above is only there to show highlighting for rust.
