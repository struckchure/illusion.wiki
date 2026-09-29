# Queries

A query is a system parameter that finds every entity with a given set of components. Queries wrap Ark filters, and they're registered with Ark (cached), so iterating them is fast.

## Query types

```go
*illusion.Query1[A]              // entities with A
*illusion.Query2[A, B]           // entities with A and B
...                              // up to Query8
*illusion.Query2Where[A, B, F]   // the same, narrowed by filter F
*illusion.Query0Where[F]         // entities matching F, without fetching components
```

## Filters

Filters are types, so they're checked at compile time:

| Filter | Matches entities that |
|---|---|
| `illusion.With[T]` | also have `T` (not fetched) |
| `illusion.Without[T]` | don't have `T` |
| `illusion.And[F1, F2]` | match both; nest it for more |
| `illusion.NoFilter` | everything (what `QueryN` uses) |

```go
func chase(
	enemies *illusion.Query1Where[transform.Transform, illusion.And[illusion.With[Enemy], illusion.Without[Dead]]],
	player *illusion.Query1Where[transform.Transform, illusion.With[Player]],
) { ... }
```

## Iterating

`Each` is the simplest:

```go
q.Each(func(e ecs.Entity, pos *Position, vel *Velocity) {
	pos.X += vel.X
})
```

`Iter` gives you Ark's native query for full control. Call `Close` if you stop early:

```go
query := q.Iter()
for query.Next() {
	pos, vel := query.Get()
	if pos.X > 100 {
		query.Close()
		break
	}
}
```

The pointers you get point into Ark's storage. Change them freely, but don't keep them after the system returns.

## Looking up one entity

| Method | Returns |
|---|---|
| `Get(e)` | `e`'s components and `ok`; `ok` is false if `e` doesn't match the query (filters included) |
| `Contains(e)` | whether `e` is alive and matches |
| `Single()` | the only matching entity and its components; `ok` is false if there are none or several |
| `Count()` | how many entities match |

```go
func follow(camera *illusion.Query1Where[transform.Transform, illusion.With[Camera]],
	player *illusion.Query1Where[transform.Transform, illusion.With[Player]]) {
	_, p, ok := player.Single()
	if !ok {
		return
	}
	camera.Each(func(_ ecs.Entity, c *transform.Transform) {
		c.LookAt(p.Translation, transform.Up)
	})
}
```

## Changing entities while iterating

Ark locks the world while a query is open, so adding or removing components, or spawning and despawning, inside a loop would panic. Use [[Commands and Hierarchy]] instead. Commands are applied right after the system finishes.

## Relations

`Iter` accepts Ark relation targets, which is how you find, for example, the children of one parent quickly:

```go
children := q.Iter(ecs.RelIdx(2, parent)) // 2 = index of the relation component in the filter
```

Most of the time the `illusion.Hierarchy` parameter is the easier way (see [[Commands and Hierarchy]]).

## Dropping down to Ark

`q.Filter()` returns the underlying `*ecs.FilterN`. `*illusion.World` gives you the whole `*ecs.World`, so Ark maps, batches, observers and anything else are all available.
