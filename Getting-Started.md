# Getting Started

## Requirements

- Go 1.25 or newer.
- A C and C++ toolchain for cgo. raylib and Jolt are compiled from source the first time you build (Jolt takes about half a minute); later builds come from Go's build cache.
  - **macOS:** Xcode Command Line Tools: `xcode-select --install`.
  - **Linux:** gcc/g++ plus raylib's X11/Wayland/OpenGL headers, e.g. on Debian/Ubuntu: `libgl1-mesa-dev libx11-dev libxi-dev libxcursor-dev libxrandr-dev libxinerama-dev libwayland-dev libxkbcommon-dev`.
  - **Windows:** MinGW-w64 gcc/g++ on your PATH, e.g. from [MSYS2](https://www.msys2.org) or [WinLibs](https://winlibs.com). The C++ runtime is linked statically, so the games you build run without MinGW's DLLs.

CI builds and tests Illusion on Linux, macOS and Windows; games have been played on macOS (Apple Silicon).

For browser builds you also need [emscripten](https://emscripten.org); see [[Web Builds]].

## Install

```bash
go get github.com/struckchure/illusion
```

Or start from the [[Game Template]], which sets up a module, a starter game and a Makefile for desktop and browser builds.

## Your first scene

A lit, spinning cube:

```go
package main

import (
	rl "github.com/gen2brain/raylib-go/raylib"
	"github.com/mlange-42/ark/ecs"
	"github.com/struckchure/illusion"
	"github.com/struckchure/illusion/asset"
	"github.com/struckchure/illusion/defaults"
	"github.com/struckchure/illusion/render"
	"github.com/struckchure/illusion/transform"
	"github.com/struckchure/illusion/window"
)

type Spin struct{ Speed float32 }

func main() {
	illusion.New().
		AddPlugins(defaults.Plugins(defaults.Config{
			Window: window.Config{Title: "My game", MSAA: true},
		})).
		AddSystems(illusion.Startup, illusion.Fn3(setup)).
		AddSystems(illusion.Update, illusion.Fn2(spin)).
		Run()
}

func setup(
	cmd *illusion.Commands,
	meshes *illusion.Res[asset.Assets[render.Mesh]],
	materials *illusion.Res[asset.Assets[render.StandardMaterial]],
) {
	cmd.Spawn(
		illusion.C(render.Camera3d{}),
		illusion.C(transform.FromXYZ(4, 3, 6).LookingAt(rl.Vector3{}, transform.Up)),
	)
	cmd.Spawn(
		illusion.C(render.DirectionalLight{Color: rl.White}),
		illusion.C(transform.Identity().LookingAt(rl.Vector3{X: -1, Y: -3, Z: -2}, transform.Up)),
	)
	cmd.Spawn(
		illusion.C(render.Mesh3d{Mesh: meshes.Get().Add(render.Cuboid(2, 2, 2))}),
		illusion.C(render.MeshMaterial3d{Material: materials.Get().Add(render.StandardMaterial{BaseColor: rl.Orange})}),
		illusion.C(transform.Identity()),
		illusion.C(Spin{Speed: 1}),
	)
}

func spin(q *illusion.Query2[Spin, transform.Transform], t *illusion.Res[illusion.Time]) {
	dt := t.Get().DeltaSecs()
	q.Each(func(_ ecs.Entity, s *Spin, tr *transform.Transform) {
		tr.RotateY(s.Speed * dt)
	})
}
```

What's happening:

- `defaults.Plugins` adds the window, assets, input, transforms, rendering, audio and diagnostics. See [[App and Plugins]].
- `setup` runs once at startup. It gets three **parameters**: `Commands` to spawn entities, and two asset stores. See [[Systems and Parameters]].
- Entities are just bundles of components. A camera is an entity with `Camera3d` and a `Transform`; a visible cube is `Mesh3d` + `MeshMaterial3d` + `Transform`.
- `spin` runs every frame over every entity that has both `Spin` and `Transform`. See [[Queries]].

## Examples

The repository has runnable examples. Run them from the repository root, since asset paths are relative to it:

```bash
go run ./examples/cube
```

| Example | Shows |
|---|---|
| `cube` | The smallest 3D scene: a spinning, lit cube |
| `states` | A menu, a timed game and a pause screen with states and events |
| `bee` | A physics garden: character controller, dynamic bodies, collision events, raycasts, a loaded model, hierarchy, sounds, collider debug view |
| `sprites` | 2D: sprites, a generated sprite-sheet animation, a 2D camera, text, gizmos, sound |
| `physics` | A platformer playground built from the models in `examples/assets` |

Every example also builds for the browser, e.g. `web/build.sh -a examples/assets ./examples/bee`; see [[Web Builds]].
