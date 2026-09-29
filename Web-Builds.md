# Web Builds

Illusion games also run in the browser, from the same source as the desktop build. Web support is experimental: the examples all run, but it covers less of raylib than the desktop does (see [What's different](#whats-different)).

## Building

You need [emscripten](https://emscripten.org) (`brew install emscripten`, or the [emsdk](https://emscripten.org/docs/getting_started/downloads.html)) on your PATH, plus Go.

From a checkout of illusion:

```bash
web/build.sh ./examples/cube                         # writes build/web/cube/
web/build.sh -a examples/assets ./examples/physics   # bundles the files it loads
python3 -m http.server -d build/web/physics 8080
```

From your own game module (projects made from the [[Game Template]] run this as `make web`):

```bash
sh "$(go list -m -f '{{.Dir}}' github.com/struckchure/illusion)/web/build.sh" -m . -a assets -o build/web .
```

| Flag | |
|---|---|
| `-m dir` | The Go module to build from. Defaults to illusion itself |
| `-a dir` | Bundle a directory into the page at the same relative path, so `AssetRoot` works unchanged. Repeatable |
| `-o dir` | Output directory. Defaults to `build/web/<package name>` in the module |
| `-t title` | The page title |

The output is static files (`index.html`, the wasm modules and the bundled assets): serve them from anything that serves files over HTTP. Opening `index.html` from disk doesn't work.

The first build compiles raylib (and Jolt, if the game uses physics) with emscripten, which takes about half a minute. The objects are cached in `~/.cache/illusion/web` (set `ILLUSION_WEB_CACHE` to move it), so later builds take a few seconds.

## How it works

Go can't use cgo when it compiles to WebAssembly, so each C library is built with emscripten as its own wasm module, and Go calls it through `syscall/js`:

```
game.wasm    Go: your game, illusion, Ark
  │ syscall/js
  ├─▶ raylib.wasm  raylib, drawing to a WebGL 2 canvas
  └─▶ jolt.wasm    Jolt, only when the game imports physics
```

For web builds, raylib-go is replaced with a browser version (`web/raylib` in the repository) that has the same package and API, so your code, including direct `rl.*` calls, compiles unchanged. The scripts do this with a temporary Go workspace; nothing in your `go.mod` changes.

## What's different

**The main loop.** The window plugin runs one frame per `requestAnimationFrame`, so the browser paces frames to the display. `window.Config.TargetFPS` has no effect, and Escape doesn't close anything (`rl.WindowShouldClose` is always false). `cmd.Exit()` still stops the loop and releases resources.

**Files.** Bundled directories (`-a`) are unpacked into an in-memory filesystem before the game starts. Both Go's `os` package and raylib's loaders use it, so asset paths work as on the desktop. Files you write last until the page is closed. Everything bundled is downloaded up front, so bundle only what the game loads.

**Audio.** Browsers keep sound off until the player clicks, taps or presses a key on the page; after that, sounds and music play normally.

**Physics.** Jolt runs single-threaded (browser threads need special server headers), using wasm SIMD. Results match the desktop build.

**Shaders.** The browser uses WebGL 2, so custom shaders must be GLSL ES 3.00 (`#version 300 es`, with a `precision` line in fragment shaders). The built-in material shader switches automatically.

**raylib coverage.** The browser version of raylib-go implements the functions illusion and its examples use, plus some common drawing calls. Calling one it doesn't have fails the web build with `undefined: rl.X`; the desktop build is unaffected. Also not there yet:

- Meshes you build yourself can't be drawn; generated meshes (`render.Cuboid` and friends) and loaded models can.
- Only raylib's default font.
- Mesh vertex arrays other than positions, texcoords, normals and indices aren't copied to the Go side.

## Checking web builds

```bash
web/go.sh vet ./...                  # any go command, as a web build sees the code
web/test.sh ./internal/jolt ./physics  # tests compiled to wasm, run under Node
```

`web/test.sh` needs Node. It loads the C modules the tests use (Jolt, for example), so the same tests check the desktop and browser bindings. Tests that open a window need a real browser.
