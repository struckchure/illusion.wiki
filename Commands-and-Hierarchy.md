# Commands and Hierarchy

## Commands

`*illusion.Commands` queues changes to the world. They're applied right after the system that queued them finishes, so they're safe to issue while iterating a query.

```go
func spawnWave(cmd *illusion.Commands) {
	cmd.Spawn(
		illusion.C(Enemy{}),
		illusion.C(Health{Value: 3}),
		illusion.C(transform.FromXYZ(0, 0, -10)),
	)
}
```

`illusion.C(value)` packages a component value. Components are plain Go structs; zero-size marker types (`type Enemy struct{}`) are fine.

| Call | Does |
|---|---|
| `cmd.Spawn(comps...)` | Creates an entity with all components in one step |
| `cmd.Entity(e)` | Commands for an existing entity |
| `cmd.Despawn(e)` | Removes `e` **and all its descendants** |
| `cmd.InsertResource(illusion.R(&v))` | Adds or replaces a resource |
| `cmd.Queue(func(w *ecs.World) { ... })` | Runs arbitrary code with the world |
| `cmd.Exit()` | Asks the app to stop after this frame |

`Spawn` and `Entity` return `EntityCommands`, which chain:

| Call | Does |
|---|---|
| `.Insert(comps...)` | Adds components; existing ones are overwritten |
| `.Remove(ecs.C[T]()...)` | Removes components; missing ones are ignored |
| `.Despawn()` | Removes the entity and its descendants |
| `.ChildOf(parent)` | Makes it a child of `parent` |
| `.RemoveParent()` | Detaches it from its parent |
| `.WithChildren(func(c *illusion.ChildBuilder))` | Spawns children |
| `.WithChild(comps...)` | Spawns a single child |
| `.Then(func(w *ecs.World, e ecs.Entity))` | Runs code with the real entity once it exists |

```go
cmd.Spawn(illusion.C(Player{})).Then(func(w *ecs.World, e ecs.Entity) {
	ecs.GetResource[Game](w).Player = e
})
```

Commands aimed at an entity that no longer exists, for example one despawned earlier in the queue, are skipped.

> Ark's `OnCreateEntity` observers fire before component values are written, so they see zero values for entities spawned through commands. Use `Then`, or spawn with a typed `ecs.Map`, if an observer needs the values.

## Hierarchy

Parents and children are linked with the `illusion.ChildOf` component, an Ark relation. Build trees while spawning:

```go
cmd.Spawn(illusion.C(Player{}), illusion.C(transform.FromXYZ(0, 1, 0))).
	WithChildren(func(c *illusion.ChildBuilder) {
		c.Spawn(illusion.C(render.Model3d{Model: bee}), illusion.C(transform.Identity()))
		c.Spawn(illusion.C(Halo{}), illusion.C(transform.FromXYZ(0, 1, 0))).
			WithChild(illusion.C(Sparkle{}), illusion.C(transform.Identity()))
	})
```

- Each child is created already attached to its parent, in a single step.
- `Despawn` removes the whole subtree.
- A child's `GlobalTransform` follows its parent's (see [[Transforms]]).
- Making an entity its own ancestor panics.

Read the tree with the `*illusion.Hierarchy` parameter:

| Method | Returns |
|---|---|
| `Parent(e)` | `e`'s parent and `ok` |
| `Root(e)` | the topmost ancestor |
| `Children(e)` | direct children |
| `EachChild(e, fn)` | calls `fn` for each direct child |
| `EachDescendant(e, fn)` | calls `fn` for every descendant, parents first |
