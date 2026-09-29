# Window and Input

## Window

`window.Plugin` opens a raylib window and installs the main loop as the app's runner. raylib only works on the main thread, so the package pins the main goroutine to it; you don't need to do anything.

```go
defaults.Plugins(defaults.Config{
	Window: window.Config{
		Title:     "My game",
		Width:     1280, // default 1280x720
		Height:    720,
		TargetFPS: 60,   // default 60; negative = unlimited
		VSync:     false,
		Resizable: true,
		MSAA:      true, // 4x anti-aliasing
		KeepEscape: true, // stop Escape from closing the window
	},
})
```

The loop runs until the window is closed (or Escape is pressed, unless `KeepEscape` is set) or something calls `cmd.Exit()`. GPU resources are released before the window closes.

In the browser the window is the page's canvas and each frame runs from `requestAnimationFrame`: `TargetFPS` has no effect and Escape doesn't quit. See [[Web Builds]].

The `window.Window` resource is refreshed at the start of every frame:

| Field / method | |
|---|---|
| `Width`, `Height` | Current size |
| `Resized` | True on frames where the size changed |
| `Focused` | Whether the window has keyboard focus |
| `Title()`, `SetTitle(s)` | The window title |

## Input

`input.Plugin` reads raylib's input once per frame in `PreUpdate` (in the `input.Sample` set) into three resources:

| Resource | Holds |
|---|---|
| `input.Keys` | Keyboard state |
| `input.MouseButtons` | Mouse button state |
| `input.Mouse` | `Position`, `Delta` and `Wheel` |

`Keys` and `MouseButtons` are both `input.ButtonInput[T]`:

| Method | True when |
|---|---|
| `Pressed(b)` | `b` is held down |
| `JustPressed(b)` | `b` went down this frame |
| `JustReleased(b)` | `b` went up this frame |
| `AnyPressed(bs...)`, `AnyJustPressed(bs...)` | any of `bs` does |

Use raylib's key and button constants:

```go
func move(keys *illusion.Res[input.Keys], mouse *illusion.Res[input.Mouse], buttons *illusion.Res[input.MouseButtons]) {
	k := keys.Get()
	if k.AnyPressed(rl.KeyW, rl.KeyUp) { ... }
	if k.JustPressed(rl.KeySpace) { ... }
	if buttons.Get().JustPressed(rl.MouseButtonLeft) {
		click := mouse.Get().Position
		...
	}
}
```

To turn a mouse position into a world position, see `render.View3D` in [[Rendering 3D]] and `render.View2D` in [[Rendering 2D]].

## Driving input from code

For tests, replays and bots, set `input.Settings{Manual: true}`. The plugin then stops reading the real keyboard and mouse; your code calls `Press` and `Release` on the resources instead. The plugin still clears the just-pressed and just-released state each frame. See [[Testing and Tooling]].

```go
app.InsertResource(illusion.R(&input.Settings{Manual: true}))
```
