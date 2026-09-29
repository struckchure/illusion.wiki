# App and Plugins

## The App

`illusion.App` holds three things: the Ark world (`app.World`, a plain `*ecs.World`), the schedules, and the plugins. You build it with chained calls and start it with `Run`:

```go
illusion.New().
	AddPlugins(defaults.Plugins(defaults.Config{})).
	InsertResource(illusion.R(&Score{})).
	AddSystems(illusion.Update, illusion.Fn1(tick)).
	Run()
```

| Method | What it does |
|---|---|
| `AddPlugins(p...)` | Builds each plugin immediately, in order |
| `AddSystems(schedule, systems...)` | Adds systems to a schedule (see [[Scheduling]]) |
| `ConfigureSets(schedule, sets...)` | Orders and gates system sets |
| `InsertResource(illusion.R(&v)...)` | Adds resources, replacing existing ones |
| `InitResource(illusion.R(&v)...)` | Adds resources only if missing (what plugins use for defaults) |
| `SetRunner(fn)` | Replaces the main loop |
| `Run()` | Finishes plugin setup, runs the runner, then cleans up |
| `Update()` / `Tick(dt)` | Runs one frame (wall clock / explicit delta) |
| `RunSchedule(label)` | Runs a schedule once, e.g. a custom one |

`New()` creates the core resources: `illusion.Time`, `illusion.FixedTime` and `illusion.AppExit`.

## Resources

A resource is a single value stored in the world, such as a score, settings, or a texture handle you share. Wrap a pointer with `illusion.R`:

```go
app.InsertResource(illusion.R(&Score{}))
```

Systems read resources with `*illusion.Res[T]` (see [[Systems and Parameters]]). They are ordinary Ark resources, so `ecs.GetResource[T](app.World)` works too.

## Plugins

A plugin is anything with a `Build(*illusion.App)` method. It adds systems, resources and other plugins:

```go
type ScorePlugin struct{ Start int }

func (p ScorePlugin) Build(app *illusion.App) {
	app.InitResource(illusion.R(&Score{Value: p.Start}))
	app.AddSystems(illusion.Update, illusion.Fn2(countKills))
}
```

For quick one-offs, `illusion.PluginFunc(func(app *illusion.App) { ... })` turns a function into a plugin.

A plugin can also implement two optional hooks:

- `Finish(*illusion.App)` runs once every plugin has been built. Use it when setup depends on other plugins.
- `Cleanup(*illusion.App)` runs at shutdown, in reverse order of plugins. Use it to release native resources.

## The default plugins

`defaults.Plugins(defaults.Config{...})` bundles the standard set:

| Plugin | Library | Page |
|---|---|---|
| `window.Plugin` | raylib | [[Window and Input]] |
| `asset.Plugin` | — | [[Assets]] |
| `input.Plugin` | raylib | [[Window and Input]] |
| `transform.Plugin` | raylib math | [[Transforms]] |
| `render.Plugin` | raylib | [[Rendering 3D]], [[Rendering 2D]] |
| `audio.Plugin` | raylib | [[Audio]] |
| `diag.Plugin` | raylib | [[Diagnostics]] |

Physics isn't in the bundle, so games that don't need it skip the Jolt build. Add it yourself:

```go
app.AddPlugins(defaults.Plugins(cfg), physics.Plugin{})
```

`defaults.Config` has two fields: `Window` (a `window.Config`) and `AssetRoot` (the folder asset paths are relative to, `"assets"` by default).

You don't have to use the bundle. Pick the plugins you want. Headless tools and tests often use just `transform.Plugin{}` and `physics.Plugin{}`.

## Runners

The runner owns the main loop. `illusion.New()` starts with `illusion.RunOnce`, which runs startup and one frame. The window plugin installs a raylib loop that runs until the window closes or something calls `cmd.Exit()`. A custom runner is just a function:

```go
app.SetRunner(func(app *illusion.App) {
	for !app.ShouldExit() {
		app.Tick(time.Second / 60)
	}
})
```
