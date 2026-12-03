+++
title = "bed.rs"
description = "Move your adjustable bed from the terminal. No app required."
weight = 4

[extra]
status = "Open source"
+++

bed.rs moves an adjustable bed over Bluetooth, straight from the terminal. No app to install, no remote to dig out from under the covers.

You bought the hardware, so you get to decide what talks to it.

```sh
bed scan                          # find your bed
export BED="(part of) its name"
bed move head up --duration 5
bed move feet down
bed flat
```

It works with my bed. Yours may well speak the same language.

Written in Rust. The source is on [Codeberg](https://codeberg.org/Javernus/bed).
