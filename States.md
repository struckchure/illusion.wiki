# States

States model the big modes of a game: a menu, playing, paused, a game-over screen. A state is any comparable type, usually an `int` enum:

```go
type AppState int

const (
	Menu AppState = iota
	InGame
)

func (s AppState) String() string { return [...]string{"Menu", "InGame"}[s] } // optional, for readable names
```

## Registering and switching

```go
illusion.AddState(app, Menu) // the starting state
```

Change state through the `NextState` resource. The switch happens in the next `StateTransition` schedule:

```go
func menuInput(keys *illusion.Res[input.Keys], next *illusion.Res[illusion.NextState[AppState]]) {
	if keys.Get().JustPressed(rl.KeyEnter) {
		next.Get().Set(InGame)
	}
}
```

Read the current state with `*illusion.Res[illusion.State[AppState]]` and `.Get()`.

## Reacting to changes

`OnEnter(s)` and `OnExit(s)` are schedules that run when the app enters or leaves `s`:

```go
app.AddSystems(illusion.OnEnter(InGame), illusion.Fn2(spawnLevel))
app.AddSystems(illusion.OnExit(InGame), illusion.Fn1(saveScore))
```

The starting state's `OnEnter` runs once, right after the startup schedules.

Gate systems on a state with run conditions:

```go
app.AddSystems(illusion.Update, illusion.Fn2(play).RunIf(illusion.InState(InGame)))
```

## Cleaning up a state

Give entities a `DespawnOnExit` component and they're removed, children included, when the app leaves that state:

```go
cmd.Spawn(
	illusion.C(Enemy{}),
	illusion.C(illusion.DespawnOnExit[AppState]{State: InGame}),
)
```

## Several state types

You can register as many state types as you like; each changes independently. Use this for pausing: a `Phase` state (`Running`/`Paused`) separate from `AppState` means pausing doesn't leave `InGame`, so the level isn't cleaned up:

```go
illusion.AddState(app, Menu)
illusion.AddState(app, Running)

const Gameplay illusion.SystemSet = "gameplay"
app.ConfigureSets(illusion.Update, Gameplay.RunIf(illusion.InState(InGame), illusion.InState(Running)))
```

The `states` example builds a whole menu → game → pause flow this way.

## Details

- Requesting the state you're already in does nothing: `OnExit` and `OnEnter` don't run again. To restart a level, go through another state.
- State schedule labels are typed, so `OnEnter(0)` for two different state types never collide.
