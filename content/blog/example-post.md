+++
title = "Example post"
description = "A draft that shows what a post can contain. It only appears with zola serve --drafts."
date = 2026-12-04
draft = true

[taxonomies]
tags = ["meta", "rust"]
+++

The first paragraph is the opening of the post. Write in Markdown; the post page adds the date and reading time above the title.

## A heading

Lists, links and *emphasis* work as usual. Footnotes too.[^1]

- One point
- Another point

```rust
/// Grows a crystal one facet at a time.
#[derive(Debug, Clone)]
pub struct Crystal {
    facets: Vec<Facet>,
    clarity: f32,
}

impl Crystal {
    pub fn grow(&mut self, steps: u32) -> Result<(), GrowthError> {
        for step in 0..steps {
            let facet = Facet::cut(step as f32 * 60.0)?;
            self.facets.push(facet);
        }
        println!("{} facets, clarity {:.2}", self.facets.len(), self.clarity);
        Ok(())
    }
}
```

<p class="callout">Callouts work with plain HTML in Markdown.</p>

[^1]: Footnotes collect at the bottom of the post.
