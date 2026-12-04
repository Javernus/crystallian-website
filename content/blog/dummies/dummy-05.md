+++
title = "Small tools, big relief"
description = "Scripts I wrote this month that saved more time than they cost."
date = 2025-03-04
draft = true

[taxonomies]
tags = ["tooling"]
+++

This is a dummy post for testing the blog layout. The text is filler, but it is long enough to show how paragraphs, headings and code sit together on the page.

A second paragraph keeps the reading time honest and shows the spacing between blocks. Real posts will replace all of this.

## An example

```bash
#!/usr/bin/env bash
set -euo pipefail
for file in content/blog/*.md; do
  grep -q "^draft = true" "$file" && echo "draft: $file"
done
```

The code above is only there to show highlighting for bash.
