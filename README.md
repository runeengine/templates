# Rune project templates

Projects to start from with [Rune](https://github.com/runeengine/rune):

| Template | What it is |
| --- | --- |
| [`2d`](2d) | Text that a mod written in Rust turns every frame |

```sh
rune new my_game --template runeengine/templates/2d
cd my_game
rune run
```

This needs [Git](https://git-scm.com/), [Rust](https://rustup.rs) with its target for WebAssembly
components (`rustup target add wasm32-wasip2`), and
[`rune`](https://docs.runeengine.org/installing.html) newer than 0.1.3, the first with
`--template`.

## Adding a template

Each is a directory here with a `rune.toml`. Only that directory is copied to a new project, so
its mods, `.gitignore` and README have to be in it. When a new runtime comes out, raise `rune` in
the `rune.toml` of each and in the `rmod.toml` of its mods.

## License

The templates are under the [MIT license](LICENSE-MIT) or the
[Apache License 2.0](LICENSE-APACHE), at your option.
