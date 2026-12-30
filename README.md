# Rune project template

A small [Rune](https://github.com/runeengine/rune) project to start from: a mod written in Rust
spawns text and turns it every frame.

## Using it

This needs [Git](https://git-scm.com/), [Rust](https://rustup.rs) with its target for WebAssembly
components (`rustup target add wasm32-wasip2`), and
[`rune`](https://docs.runeengine.org/installing.html) newer than 0.1.3, the first with
`--template`.

```sh
rune new my_game --template runeengine/template
cd my_game
rune run
```

`rune run` builds the mod and opens a window. After a change to the mod, run it again.

## What is in it

- `rune.toml`: the project, with the mods it is made of.
- `mods/spinner`: the mod. Its systems are in `src/lib.rs`, and are named in `wit/world.wit`.
- `assets`: the files of the project.

To go on, read [Writing a mod](https://docs.runeengine.org/writing-a-mod.html), and replace this
file with one about your project.

## License

The template is under the MIT license or the Apache License 2.0, at your option, as Rune is.
