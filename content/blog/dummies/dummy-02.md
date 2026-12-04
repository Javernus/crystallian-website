+++
title = "Gleam for game servers"
description = "Typed actors on the BEAM turn out to fit multiplayer state nicely."
date = 2025-01-22
draft = true

[taxonomies]
tags = ["gleam", "games"]
+++

This is a dummy post for testing the blog layout. The text is filler, but it is long enough to show how paragraphs, headings and code sit together on the page.

A second paragraph keeps the reading time honest and shows the spacing between blocks. Real posts will replace all of this.

## An example

```gleam
pub type Message {
  Join(player: String)
  Move(player: String, x: Int, y: Int)
}

pub fn handle(message: Message, state: State) -> State {
  case message {
    Join(player) -> add_player(state, player)
    Move(player, x, y) -> move_player(state, player, x, y)
  }
}
```

The code above is only there to show highlighting for gleam.
