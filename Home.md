# Illusion

Illusion is a small Go library that makes a few good tools work together for making games:

- [raylib](https://www.raylib.com) (via [raylib-go](https://github.com/gen2brain/raylib-go)) for the window, input, rendering and audio
- [Ark](https://github.com/mlange-42/ark) for the entity component system (ECS)
- [Jolt Physics](https://github.com/jrouwe/JoltPhysics) for physics

The way it fits them together is borrowed from [Bevy](https://bevyengine.org): your game is data in an ECS, and systems are plain Go functions that ask for what they need.

Illusion is **not a game engine**. There's no editor, no scene format and no renderer of its own. raylib, Ark and Jolt do the real work, and their types are used directly (`rl.Vector3`, `ecs.Entity`, `*ecs.World`), so you can always drop down to the library underneath.

```go
func main() {
	illusion.New().
		AddPlugins(defaults.Plugins(defaults.Config{})).
		AddSystems(illusion.Startup, illusion.Fn3(setup)).
		AddSystems(illusion.Update, illusion.Fn2(spin)).
		Run()
}

func spin(q *illusion.Query2[Spin, transform.Transform], t *illusion.Res[illusion.Time]) {
	dt := t.Get().DeltaSecs()
	q.Each(func(_ ecs.Entity, s *Spin, tr *transform.Transform) {
		tr.RotateY(s.Speed * dt)
	})
}
```

## Where to start

1. [[Getting Started]]: install, requirements and your first scene. To start a project with everything set up, use the [[Game Template]].
2. The core ideas, in order:
   - [[App and Plugins]]
   - [[Systems and Parameters]]
   - [[Queries]]
   - [[Commands and Hierarchy]]
   - [[Scheduling]]
   - [[Events]]
   - [[States]]
3. The plugins:
   - [[Window and Input]]
   - [[Transforms]]
   - [[Assets]]
   - [[Rendering 3D]]
   - [[Rendering 2D]]
   - [[Audio]]
   - [[Diagnostics]]
   - [[Physics]]
4. [[Web Builds]]: running the same game in the browser.
5. [[Testing and Tooling]]: headless tests, scripted input and code generation.
6. [[Limitations]]: what isn't there yet.

## Design choices

- **No reflection.** Systems are wrapped with generic adapters (`Fn0` … `Fn8`) that Go type-checks at compile time. A wrong parameter type is a build error, not a runtime panic.
- **Ark all the way down.** Queries, resources, relations and observers are Ark's. Illusion adds scheduling, parameters and commands on top, and never hides the world from you.
- **One thread.** raylib must run on the main thread, so systems run one after another. Jolt uses its own worker threads internally (except in the browser).
- **Desktop and web from one source.** The same code builds natively with cgo, or for the browser with raylib and Jolt compiled by emscripten. See [[Web Builds]].
