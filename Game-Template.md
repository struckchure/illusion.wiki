# Game Template

The repository has a [scaffold](https://hay-kot.github.io/scaffold/) template for starting a game in its own module. The project it creates runs on the desktop and in the browser from the same source.

## Creating a project

```bash
go install github.com/hay-kot/scaffold@latest
scaffold new https://github.com/struckchure/illusion#templates/game
```

Or, from a checkout of illusion, `scaffold new ./templates/game`. The template asks for:

| Question | |
|---|---|
| Project name | Used for the directory (kebab-cased) and the window title |
| Go module path | e.g. `github.com/you/my-game` |
| Starter game | **3D**: a cube you drive over a textured ground, with a following camera. **2D**: a sprite that collects coins, with a pickup sound |
| Physics (3D only) | Adds Jolt: the cube becomes a kinematic body, and Space drops crates for it to push |
| Local illusion checkout | Optional. Adds a `replace` so the project builds against that directory instead of the published module |
| GitHub Actions workflow | Adds `.github/workflows/ci.yml`; see [CI](#ci) |

Afterwards it runs `go mod tidy` and `gofmt`.

To answer without prompts (in scripts, say), pass the answers as variables:

```bash
scaffold new --no-prompt --preset default ./templates/game \
	Project=my-game module=github.com/you/my-game kind=2D
```

## The project

```
my-game/
├── .github/    the CI workflow, if you asked for it
├── main.go     the game: plugins, a startup system, update systems
├── assets/     files the game loads by path
├── Makefile
├── README.md
└── go.mod
```

| `make` target | |
|---|---|
| `run` | Runs the game in a desktop window (`go run .`) |
| `build` | Builds a desktop binary into `build/` |
| `web` | Builds for the browser into `build/web/`, bundling `assets/` |
| `serve` | `web`, then serves it on http://localhost:8080 (`PORT=…` to change) |
| `test` | `go test ./...` |
| `clean` | Removes `build/` |

Desktop builds need a C toolchain (see [[Getting Started]]); web builds need emscripten (see [[Web Builds]]). `make web` uses the web scripts from the illusion version in your `go.mod`, so the two always match.

Desktop builds read `assets/` from the working directory, so run the game from the project directory. Web builds bundle it into the page.

## CI

With the workflow, every push to `main` and every pull request:

- vets, tests and builds the game on Linux, macOS and Windows, and uploads each binary as an artifact;
- builds it for the browser with emscripten (`make web`) and uploads `build/web` as an artifact, ready to host.

The emscripten version is pinned in the workflow, and the compiled raylib and Jolt are cached between runs.

A `replace` pointing at a local illusion checkout can't work on GitHub's machines, so for projects made with one, the workflow drops it and uses illusion's `main` branch from GitHub instead.

## Working on the template

`templates/test.sh` generates every variant against the checkout it's in, then checks that each is gofmt-clean, passes `go vet`, and builds for the desktop and the browser. Generated workflows are checked with [actionlint](https://github.com/rhysd/actionlint) when it's installed. Run it after changing the template or the web build; illusion's own CI runs it on every pull request.
