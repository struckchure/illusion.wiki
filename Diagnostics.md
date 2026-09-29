# Diagnostics

`diag.Plugin` adds debug drawing (gizmos) and a stats overlay.

## Gizmos

`*diag.Gizmos` is a parameter for drawing debug shapes. Shapes last one frame, so emit them every frame you want them visible:

```go
func debug(g *diag.Gizmos, q *illusion.Query1[transform.GlobalTransform]) {
	q.Each(func(_ ecs.Entity, t *transform.GlobalTransform) {
		g.Axes(t.Matrix, 1)
	})
	g.Sphere(rl.Vector3{Y: 2}, 0.5, rl.Red)
}
```

| 3D | 2D |
|---|---|
| `Line`, `Ray`, `Arrow` | `Line2D` |
| `Circle`, `Sphere` | `Circle2D` |
| `Box(matrix, halfExtents)`, `Cuboid(center, size)` | `Rect2D(center, size, angle)` |
| `Cylinder`, `Capsule` (placed by a matrix) | |
| `Axes(matrix, length)`: X red, Y green, Z blue | |

3D shapes are drawn through the 3D camera and 2D shapes through the 2D camera. Shapes emitted during a fixed step stay until the next fixed step, so gizmos drawn from `FixedUpdate` don't flicker or double up.

## Stats overlay

Press **F3** to toggle a small overlay with FPS, frame time, entity count, gizmo count and any stats you add. Show it from the start with `diag.Plugin{ShowOverlay: true}`, or toggle the `diag.Overlay{Visible}` resource. Change the key with `ToggleKey`.

Add your own lines through the `diag.Stats` resource:

```go
func report(stats *illusion.Res[diag.Stats], enemies *illusion.Query0Where[illusion.With[Enemy]]) {
	stats.Get().Set("enemies", fmt.Sprint(enemies.Count()))
}
```

The physics plugin reports its body count this way. For drawing colliders, see `physics.DebugPlugin` in [[Physics]].
