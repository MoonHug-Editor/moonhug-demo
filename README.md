# MoonHug Demo

The demo game of the [MoonHug](https://github.com/MoonHug-Editor/moonhug) engine. It is a MoonHug project: the game is the plugin in `packages/app`, and every engine plugin and sample is linked in `packages/`, so the editor opens each sample scene.

## Run

It needs [Odin](https://odin-lang.org), git and make. See the engine's Install, Build and Run page for the rest.

```sh
git clone https://github.com/MoonHug-Editor/moonhug-demo.git
cd moonhug-demo
make setup
make run
```

- The first `make` command installs the engine version `ProjectSettings/engine.json` names into `~/.moonhug/engines` and links it as `engine`.
- `make setup` builds what the engine needs, once per machine.
- `make run` builds the editor and opens the project. `make play` builds and runs the game, and `make help` lists every command.

## Engine work

The demo is also the project engine changes are tested in. Point it at an engine checkout, from that checkout:

```sh
make projects-engine NAME=../moonhug-demo ENGINE=.
```

`make projects-engine NAME=../moonhug-demo` goes back to the version the project names.

## License

zlib, see [LICENSE](LICENSE).
