# Rendering 3D

`render.Plugin` draws the world with raylib. You describe what to draw with components; the plugin owns `BeginDrawing`/`EndDrawing` and the camera modes.

## Camera

```go
cmd.Spawn(
	illusion.C(render.Camera3d{Fovy: 50}), // Fovy 0 means 45°
	illusion.C(transform.FromXYZ(0, 5, 10).LookingAt(rl.Vector3{}, transform.Up)),
)
```

The camera looks along its entity's Forward (−Z). `Orthographic: true` switches projection (then `Fovy` is the view height in world units). With several cameras, the one with the highest `Order` is used.

## Meshes and materials

```go
func setup(
	cmd *illusion.Commands,
	meshes *illusion.Res[asset.Assets[render.Mesh]],
	materials *illusion.Res[asset.Assets[render.StandardMaterial]],
) {
	ball := meshes.Get().Add(render.Sphere(0.5))
	red := materials.Get().Add(render.StandardMaterial{BaseColor: rl.Red})
	cmd.Spawn(
		illusion.C(render.Mesh3d{Mesh: ball}),
		illusion.C(render.MeshMaterial3d{Material: red}),
		illusion.C(transform.FromXYZ(0, 1, 0)),
	)
}
```

Primitive meshes: `Cuboid(w, h, l)`, `Sphere(r)`, `Plane(w, l)`, `Cylinder(r, h)` (base on the origin) and `Torus(major, minor)`. They upload to the GPU when created, so create them in `Startup` or later. Wrap any `rl.Mesh` you build yourself in `render.Mesh{...}`.

`StandardMaterial` has:

| Field | |
|---|---|
| `BaseColor` | Tint |
| `Texture` | An `asset.Handle[render.Texture]`, multiplied with `BaseColor`; zero means none |
| `Unlit` | Ignore lights |

Without a `MeshMaterial3d`, a mesh is drawn white.

## Models

Load a model file with `*asset.Loader[render.Model]` and draw it with `Model3d`:

```go
bee := models.MustLoad("bee.obj")
cmd.Spawn(illusion.C(render.Model3d{Model: bee}), illusion.C(transform.Identity()))
```

A model draws with its own materials. Add a `MeshMaterial3d` to the entity to replace them all. This is handy for low-poly kits whose models share one palette texture:

```go
palette := materials.Get().Add(render.StandardMaterial{
	BaseColor: rl.White,
	Texture:   textures.MustLoad("palette.png"),
})
cmd.Spawn(illusion.C(render.Model3d{Model: crate}), illusion.C(render.MeshMaterial3d{Material: palette}), ...)
```

> raylib's OBJ reader crashes on faces with more than five corners, which Blender exports for flat n-gons. Illusion splits such faces into triangles before loading, so those files just work.

## Lights

The built-in shader supports one directional light plus ambient light:

```go
cmd.Spawn(
	illusion.C(render.DirectionalLight{Color: rl.White}),
	illusion.C(transform.Identity().LookingAt(rl.Vector3{X: -1, Y: -3, Z: -2}, transform.Up)), // shines along Forward
)
app.InsertResource(illusion.R(&render.AmbientLight{Color: rl.White, Brightness: 0.3}))
```

The background color is the `render.ClearColor` resource. Add `render.Hidden{}` to an entity to stop drawing it.

## Drawing with raylib directly

The `Render` schedule runs these sets in order:

`Begin → Begin3D → Draw3D → End3D → Begin2D → DrawWorld2D → End2D → Draw2D → End`

Add your own raylib calls to the right set:

```go
app.AddSystems(illusion.Render,
	illusion.Fn0(func() { rl.DrawGrid(10, 1) }).InSet(render.Draw3D),  // through the 3D camera
	illusion.Fn0(func() { rl.DrawFPS(10, 10) }).InSet(render.Draw2D),  // screen space, on top
)
```

`Draw3D` is skipped when there's no camera.

## Picking

The `render.View3D` resource describes this frame's camera. Use it to turn the mouse into a ray:

```go
ray := view.Get().ScreenToWorldRay(mouse.Get().Position)
```

It also has `WorldToScreen(p)`, and the raw `rl.Camera3D`. Pair the ray with `physics.Physics.CastRay` to find what's under the cursor.
