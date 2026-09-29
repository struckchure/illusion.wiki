# Rendering 2D

2D uses the same `render.Plugin` and the same `Transform`, with raylib's 2D conventions: +X is right, **+Y is down**, and one unit is one pixel at zoom 1. 2D is drawn over the 3D scene, so you can mix them.

## Camera

```go
cmd.Spawn(illusion.C(render.Camera2d{Zoom: 1}), illusion.C(transform.FromXY(0, 0)))
```

The point at the camera's translation (X, Y) appears at the center of the screen. Rotating the entity around Z rotates the view. With several cameras, the highest `Order` wins.

## Sprites

```go
tex := textures.MustLoad("player.png")
cmd.Spawn(
	illusion.C(render.Sprite{Texture: tex}),
	illusion.C(transform.FromXY(100, 50)),
)
```

| `Sprite` field | |
|---|---|
| `Texture` | The image; the zero handle draws a solid rectangle |
| `Color` | Tint, or fill color for a rectangle; zero means white |
| `Size` | Size before scaling; zero means the texture (or `Source`) size, or 1×1 for a rectangle |
| `Source` | Part of the texture to draw; zero means all of it |
| `Anchor` | Pivot relative to the center, −0.5…0.5 on each axis |
| `FlipX`, `FlipY` | Mirror the texture |

Sprites with a larger translation Z are drawn on top. Rotation (around Z) and scale come from the transform.

Generate textures in code with raylib's image functions and `render.TextureFromImage(img)`, then store the result in `asset.Assets[render.Texture]`.

## Animation

`SpriteAnimation` steps a sprite through frames of a sprite sheet:

```go
cmd.Spawn(
	illusion.C(render.Sprite{Texture: sheet}),
	illusion.C(render.SpriteAnimation{Frames: render.GridFrames(8, 1, 32, 32), FPS: 12}),
	illusion.C(transform.FromXY(0, 0).WithScale(3)),
)
```

`GridFrames(columns, rows, frameWidth, frameHeight)` cuts a sheet into frames, left to right then top to bottom. Set `Once: true` to stop on the last frame; `Frame()` and `Finished()` report progress.

## Text

```go
cmd.Spawn(illusion.C(render.Text2d{Text: "Hello", Size: 32, Color: rl.Gold}), illusion.C(transform.FromXY(0, -100)))
```

Text is centered on the entity and follows its rotation and scale. For HUD text fixed to the screen, draw with raylib in the `render.Draw2D` set instead.

## Mouse to world

The `render.View2D` resource converts between screen and world coordinates:

```go
world := view.Get().ScreenToWorld(mouse.Get().Position)
```

Immediate-mode 2D drawing through the camera goes in the `render.DrawWorld2D` set.
