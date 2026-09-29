# Physics

`physics.Plugin` simulates rigid bodies and character controllers with [Jolt Physics](https://github.com/jrouwe/JoltPhysics). Jolt is vendored and compiled from source, with a small C glue layer (`internal/jolt`). It isn't part of `defaults.Plugins`; add it yourself:

```go
app.AddPlugins(defaults.Plugins(cfg), physics.Plugin{})
```

## Bodies

Give an entity a `RigidBody`, a `Collider` and a `Transform`, and the plugin creates a body for it:

```go
cmd.Spawn(illusion.C(physics.Static), illusion.C(physics.Cuboid(20, 1, 20)), illusion.C(transform.FromXYZ(0, -0.5, 0)))
cmd.Spawn(illusion.C(physics.Dynamic), illusion.C(physics.Sphere(0.5)), illusion.C(transform.FromXYZ(0, 5, 0)))
```

| `RigidBody` | |
|---|---|
| `physics.Dynamic` | Moved by gravity, forces and collisions |
| `physics.Static` | Never moves on its own; changing its Transform teleports it |
| `physics.Kinematic` | Follows its Transform and pushes dynamic bodies; nothing pushes it |

The simulation runs in `FixedPostUpdate` (sets `physics.Prepare`, `physics.Step`, `physics.Writeback`) and writes results back into `Transform`. Game code that drives physics (forces, character `Walk`, moving kinematic bodies) belongs in `FixedUpdate`.

Changing a body's `RigidBody`, `Collider` or optional components rebuilds it, keeping its velocity.

## Colliders

| Constructor | |
|---|---|
| `Cuboid(w, h, l)` | A box; full sizes, matching `render.Cuboid` |
| `Sphere(r)` | |
| `Capsule(r, height)` | Upright; total height including caps |
| `Cylinder(r, height)` | Upright, centered (`render.Cylinder` sits on its base) |
| `ConvexHull(points)` | |
| `TriMesh(vertices, indices)`, `MeshCollider(rl.Mesh)` | Exact triangles; for static level geometry |
| `ModelBox(model)`, `ModelConvexHull(model)`, `ModelTriMesh(model)` | Built from a loaded model (pass `models.Get(h).Model`) |

`.WithOffset(v)` moves a collider relative to its entity. Colliders ignore `Transform.Scale`.

## Optional components

| Component | |
|---|---|
| `Sensor{}` | Detects overlaps (as collision events) without colliding. A dynamic sensor still falls |
| `Material{Friction, Restitution}` | Defaults: friction 0.5, restitution 0 |
| `Mass(kg)` | Overrides the mass computed from the collider |
| `GravityScale(f)` | 0 makes it float |
| `Damping{Linear, Angular}` | |
| `LockRotation{}` | Keeps a dynamic body upright |
| `ContinuousCollision{}` | Stops small, fast bodies tunneling through thin walls |
| `Velocity{Linear, Angular}` | Written after every step; change it to set the velocity |

## Forces, impulses and raycasts

The `*physics.Physics` parameter acts on bodies:

```go
func kick(p *physics.Physics, ball *illusion.Query0Where[illusion.With[Ball]]) {
	if e, ok := ball.Single(); ok {
		p.AddImpulse(e, rl.Vector3{Y: 5})
	}
}
```

`AddForce`, `AddTorque`, `AddImpulse`, `AddAngularImpulse`, `Wake`, `Asleep`, and `CastRay(origin, direction, maxDistance)`, plus `CastRayExcluding(..., exclude)` to skip the caster. A ray hit gives the `Entity`, `Point`, `Normal` and `Distance`.

## Collision events

`physics.CollisionStarted{A, B, Point, Normal}` and `physics.CollisionEnded{A, B}` are [[Events]]:

```go
func pickups(started *illusion.EventReader[physics.CollisionStarted], player *illusion.Query0Where[illusion.With[Player]],
	coins *illusion.Query0Where[illusion.With[Coin]], cmd *illusion.Commands) {
	p, ok := player.Single()
	if !ok {
		return
	}
	for ev := range started.Read() {
		if other, ok := ev.Involves(p); ok && coins.Contains(other) {
			cmd.Despawn(other)
		}
	}
}
```

- There is exactly one Started and one Ended per pair of entities, however many triangles or parts of their shapes touch.
- A body falling asleep doesn't end its contacts.
- Despawning an entity ends its contacts; `A` or `B` may then no longer be alive.

## Character controller

`CharacterController` moves an entity as a capsule that slides along walls, climbs slopes and steps, and stands on moving platforms. It needs a `Transform` but no `RigidBody` or `Collider`:

```go
cmd.Spawn(illusion.C(Player{}), illusion.C(physics.CharacterController{Radius: 0.4, Height: 1.8, StepHeight: 0.3}),
	illusion.C(transform.FromXYZ(0, 1, 0)))

func walk(q *illusion.Query1Where[physics.CharacterController, illusion.With[Player]], keys *illusion.Res[input.Keys]) {
	q.Each(func(_ ecs.Entity, cc *physics.CharacterController) {
		cc.Walk = rl.Vector3{X: 5}                 // desired horizontal velocity
		if keys.Get().JustPressed(rl.KeySpace) && cc.Grounded {
			cc.Velocity.Y = 6                       // jump
		}
	})
}
```

The plugin applies gravity and writes `Velocity`, `Grounded` and `GroundNormal` back. `MaxSlope` (radians; 0 = 45°) and `StepHeight` tune movement. Changing `Radius`, `Height` or `MaxSlope` rebuilds the capsule. Moving the `Transform` yourself teleports the character.

## Settings and debugging

The `physics.Settings` resource has `Gravity` (default −9.81 on Y), `Substeps` (for more stable stacks) and `Paused`.

Add `physics.DebugPlugin{}` to draw every collider as a wireframe (F4 toggles it). The colors mark dynamic, sleeping, static, kinematic, sensor and character bodies.

## Rules to know

- Physics entities should be root entities, with no `ChildOf`. Put models and effects on child entities instead.
- Colliders ignore `Transform.Scale`, so size the collider to match a scaled model.
- Rendering isn't interpolated between fixed steps.
