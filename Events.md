# Events

Events carry messages between systems: "the player picked up a coin", "a bomb exploded". Any type can be an event.

```go
type Hit struct {
	Target ecs.Entity
	Damage int
}

func attack(hits *illusion.EventWriter[Hit], ...) {
	hits.Send(Hit{Target: e, Damage: 3})
}

func applyDamage(hits *illusion.EventReader[Hit], health *illusion.Query1[Health]) {
	for hit := range hits.Read() {
		if h, ok := health.Get(hit.Target); ok {
			h.Value -= hit.Damage
		}
	}
}
```

There's nothing to register: readers and writers set up their event type the first time they're used.

## How delivery works

- Each reader keeps its own position, so **every reading system sees each event exactly once**, whether it runs before or after the sender in the frame.
- Several readers of the same event type each get every event. In the `states` example, the score counter and the popup effect both react to the same coin pickup.
- Events are kept for two frames and then dropped.

| Reader method | Does |
|---|---|
| `Read()` | An iterator over unread events; marks them read. `break` leaves the rest unread |
| `Len()`, `IsEmpty()` | How many are unread |
| `Clear()` | Marks everything read |

| Writer method | Does |
|---|---|
| `Send(e)` | Sends one event |
| `SendBatch(e...)` | Sends several |

## Outside systems

The events live in an `illusion.Events[T]` resource. Call `illusion.AddEvent[T](app)` to create it up front if you need it before any system runs, for example to send from setup code:

```go
illusion.AddEvent[Hit](app)
ecs.GetResource[illusion.Events[Hit]](app.World).Send(Hit{})
```

## Caveat: fixed-step readers

A reader in `FixedUpdate` running slower than the frame rate can miss events, because an event is dropped two frames after it was sent. Read events in `Update`, or keep fixed-step readers at or above the frame rate.
