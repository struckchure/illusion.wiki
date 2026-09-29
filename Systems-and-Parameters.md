# Systems and Parameters

## Function systems

A system is a plain Go function. Its parameters say what it needs; Illusion creates them once, when the system first runs, and reuses them every frame. Wrap the function with `Fn0` … `Fn8`, where the number is how many parameters it takes:

```go
app.AddSystems(illusion.Update, illusion.Fn2(move))

func move(q *illusion.Query2[Position, Velocity], t *illusion.Res[illusion.Time]) {
	dt := t.Get().DeltaSecs()
	q.Each(func(_ ecs.Entity, p *Position, v *Velocity) {
		p.X += v.X * dt
	})
}
```

Go infers every type parameter from the function, so there's no reflection involved. Passing a function with the wrong number or kind of parameters is a compile error:

```
in call to illusion.Fn1, type func(a *Query2[...], b *Res[Time]) of move does not match func(PA)
```

Conditions work the same way with `Cond0` … `Cond8`, for functions that return `bool` (see [[Scheduling]]).

## Parameters

| Parameter | What it gives you |
|---|---|
| `*illusion.Query1[A]` … `*Query8[...]` | Entities with those components. See [[Queries]] |
| `*illusion.Query1Where[A, F]` … `*Query0Where[F]` | The same, filtered with `With`, `Without` and `And` |
| `*illusion.Res[T]` | A resource: `Get()` panics if missing; `TryGet()` and `Has()` don't |
| `*illusion.Local[T]` | State private to this system, kept between runs: `Get()` returns `*T` |
| `*illusion.Commands` | Deferred spawn, insert, remove and despawn. See [[Commands and Hierarchy]] |
| `*illusion.EventReader[T]`, `*illusion.EventWriter[T]` | See [[Events]] |
| `*illusion.Hierarchy` | Parent and child lookups |
| `*illusion.World` | The Ark world itself, for anything else |
| `*asset.Loader[T]` | Loading files as assets. See [[Assets]] |
| `*audio.Audio` | Playing sounds and music. See [[Audio]] |
| `*diag.Gizmos` | Debug drawing. See [[Diagnostics]] |
| `*physics.Physics` | Forces, impulses and raycasts. See [[Physics]] |

A system can take up to eight parameters. If you need more, group some into a custom parameter.

## Custom parameters

Any struct with an `InitParam(*ecs.World)` method is a parameter. Build one from other parameters by calling their `InitParam`:

```go
type RoundContext struct {
	Time illusion.Res[illusion.Time]
	Next illusion.Res[illusion.NextState[AppState]]
}

func (c *RoundContext) InitParam(w *ecs.World) {
	c.Time.InitParam(w)
	c.Next.InitParam(w)
}

func endRound(ctx *RoundContext, round *illusion.Res[Round]) { ... }
```

## Struct systems

When a system needs setup that parameters can't express, implement `illusion.System` on a struct and add it with `illusion.Sys`:

```go
type Spawner struct {
	cmd   illusion.Commands
	timer float32
}

func (s *Spawner) Init(w *ecs.World) { s.cmd.InitParam(w) }
func (s *Spawner) Run(w *ecs.World)  { /* ... */ }

app.AddSystems(illusion.Update, illusion.Sys(&Spawner{}))
```

A struct system can also implement `Cleanup(*ecs.World)`, which runs when the app shuts down. Give it a name for error messages with `.Named("spawner")`, or by implementing `Name() string`.

## Naming

Function systems are named after their function (`main.move`), which shows up in ordering errors. Override it with `.Named(...)`.
