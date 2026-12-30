# A 2D project

A [Rune](https://github.com/runeengine/rune) project with a mod written in Rust, which spawns text
and turns it every frame.

```sh
rune run
```

This builds the mod and opens a window. It needs [Rust](https://rustup.rs) with its target for
WebAssembly components (`rustup target add wasm32-wasip2`). After a change to the mod, run it
again.

- `rune.toml`: the project, with the mods it is made of.
- `mods/spinner`: the mod. Its systems are in `src/lib.rs`, and are named in `wit/world.wit`.
- `assets`: the files of the project.

To go on, read [Writing a mod](https://docs.runeengine.org/writing-a-mod.html), and replace this
file with one about your project.
