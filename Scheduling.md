# Scheduling

## Schedules

A schedule is a list of systems that run together. Illusion runs these, in this order:

**Once, at startup:**

`PreStartup → Startup → PostStartup → StateTransition`

**Every frame:**

`First → PreUpdate → StateTransition → FixedFirst … FixedLast (zero or more times) → Update → PostUpdate → Render → Last`

| Schedule | Typically holds |
|---|---|
| `PreStartup` | Plugin setup that needs the window (GPU resources) |
| `Startup` | Spawning your initial scene |
| `First` | Clearing per-frame state |
| `PreUpdate` | Reading input |
| `StateTransition` | Applying state changes; see [[States]] |
| `FixedPreUpdate`, `FixedUpdate`, `FixedPostUpdate` | Fixed-rate simulation: gameplay that drives physics, physics itself |
| `Update` | Most game logic |
| `PostUpdate` | Transform propagation, audio streaming |
| `Render` | Drawing; see [[Rendering 3D]] |
| `Last` | End-of-frame work |

Custom schedules are just names. Run them yourself:

```go
const Spawn illusion.ScheduleName = "Spawn"
app.AddSystems(Spawn, illusion.Fn1(spawnWave))
// later, e.g. from a struct system holding the app:
app.RunSchedule(Spawn)
```

## Time and the fixed step

`*illusion.Res[illusion.Time]` gives `Delta()`, `DeltaSecs()`, `Elapsed()`, `ElapsedSecs()` and `Frame()`. A single frame's delta is capped at 250 ms, so a stall doesn't cause a burst of catch-up steps.

The Fixed* schedules run at a fixed rate, 60 Hz by default. Each frame they run as many times as the accumulated time allows: zero, one or several. While they run, `Time` reports the fixed step, so the same system works in both places, and `Time.InFixedStep()` returns true. Change the rate through the `FixedTime` resource:

```go
ecs.GetResource[illusion.FixedTime](app.World).Timestep = time.Second / 120
```

`FixedTime.Overstep()` is the fraction of a step accumulated but not yet simulated, for interpolating what you draw.

## Ordering

Within a schedule, systems run in the order you added them unless you say otherwise:

```go
move := illusion.Fn2(movePlayer)
app.AddSystems(illusion.Update,
	move,
	illusion.Fn2(followCamera).After(move),
	illusion.Chain(illusion.Fn1(a), illusion.Fn1(b), illusion.Fn1(c)), // a, then b, then c
)
```

- `.After(label...)` and `.Before(label...)` take a system (keep its `*SystemConfig` in a variable) or a set.
- `illusion.Chain(...)` runs systems in sequence. `illusion.Group(...)` just bundles them. Both return a `*SystemGroup` whose `InSet`, `RunIf`, `After` and `Before` apply to every system in it.
- A cycle, or ordering against a system that isn't in the schedule, panics with the systems' names.

## Sets

A set is a named group of systems you can order and gate together:

```go
const (
	Input illusion.SystemSet = "input"
	Logic illusion.SystemSet = "logic"
)

app.AddSystems(illusion.Update,
	illusion.Fn1(readKeys).InSet(Input),
	illusion.Fn2(movePlayer).InSet(Logic),
)
app.ConfigureSets(illusion.Update, Logic.After(Input))
```

Plugins expose their sets so you can order against them, for example `input.Sample`, `transform.Propagate`, the render sets (`render.Draw3D`, `render.Draw2D`, …) and the physics sets (`physics.Prepare`, `physics.Step`, `physics.Writeback`).

## Run conditions

`.RunIf(conditions...)` skips a system (or a whole set, via `ConfigureSets`) unless every condition holds:

```go
illusion.Fn1(spawnEnemies).RunIf(illusion.InState(Playing))
```

Built-in conditions:

| Condition | Holds when |
|---|---|
| `illusion.InState(s)` | state type `S` is `s` |
| `illusion.StateChanged[S]()` | state `S` changed this frame (and on the first check) |
| `illusion.ResourceExists[T]()` | resource `T` exists |
| `illusion.Once()` | the first time it's checked |
| `illusion.Not(c)` | `c` doesn't hold |

Write your own from a function returning `bool`, with any parameters:

```go
paused := illusion.Cond1(func(s *illusion.Res[Settings]) bool { return s.Get().Paused })
app.AddSystems(illusion.Update, illusion.Fn1(simulate).RunIf(illusion.Not(paused)))
```

A set's conditions are checked once per run of the schedule, when the set's first system comes up, and the answer applies to every system in the set.
