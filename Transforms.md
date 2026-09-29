# Transforms

`transform.Plugin` positions entities in 3D (and 2D) space.

- `transform.Transform` is an entity's local position, rotation and scale: `Translation rl.Vector3`, `Rotation rl.Quaternion`, `Scale rl.Vector3`.
- `transform.GlobalTransform` is the final world matrix (`Matrix rl.Matrix`). The plugin computes it in `PostUpdate` (the `transform.Propagate` set), and rendering reads it. Entities with a `Transform` get one automatically.

## Building transforms

> The zero `Transform` has zero scale and is invisible. Always start from a constructor.

```go
transform.Identity()                // origin, no rotation, scale 1
transform.FromXYZ(1, 2, 3)
transform.FromXY(100, 50)           // for 2D
transform.FromTranslation(v)
transform.FromRotation(q)

transform.FromXYZ(0, 5, 10).LookingAt(rl.Vector3{}, transform.Up)
transform.Identity().WithScale(2).WithRotation(q)
```

A zero `Rotation` is treated as no rotation.

## Moving things

```go
tr.Translation.X += 1
tr.RotateY(angle)               // also RotateX, RotateZ, Rotate(q); world axes
tr.LookAt(target, transform.Up)
tr.Forward()                    // also Right(), Up()
```

Forward is **−Z**, as in raylib and Bevy. `transform.Deg(90)` converts degrees to radians.

## Hierarchy

A child's `GlobalTransform` is its own `Transform` applied inside its parent's. Move the parent and the children follow; see [[Commands and Hierarchy]].

```go
cmd.Spawn(illusion.C(transform.FromXYZ(10, 0, 0))).
	WithChild(illusion.C(transform.FromXYZ(0, 1, 0))) // ends up at (10, 1, 0)
```

Children of an entity without a `Transform` aren't reached by propagation.

## Reading world positions

`GlobalTransform` has `Translation()`, `Forward()`, `Up()`, `Right()` and `Decompose()` (back to a `Transform`).

If you read `GlobalTransform` in `PostUpdate`, order your system after `transform.Propagate`. In `Update`, it holds last frame's values.
