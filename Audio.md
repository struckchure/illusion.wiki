# Audio

`audio.Plugin` opens the audio device and plays sounds and music through raylib.

- `audio.Sound` is a short effect, kept in memory.
- `audio.Music` is a long track, streamed from disk.

Load them with `*asset.Loader[audio.Sound]` and `*asset.Loader[audio.Music]` (see [[Assets]]), then play them with the `*audio.Audio` parameter:

```go
type Sounds struct {
	Jump asset.Handle[audio.Sound]
	Song asset.Handle[audio.Music]
}

func setup(sounds *asset.Loader[audio.Sound], music *asset.Loader[audio.Music], cmd *illusion.Commands) {
	cmd.InsertResource(illusion.R(&Sounds{
		Jump: sounds.MustLoad("jump.wav"),
		Song: music.MustLoad("theme.ogg"),
	}))
}

func jump(a *audio.Audio, s *illusion.Res[Sounds], keys *illusion.Res[input.Keys]) {
	if keys.Get().JustPressed(rl.KeySpace) {
		a.PlayWith(s.Get().Jump, audio.Playback{Pitch: 1.2})
	}
}
```

| `Audio` method | |
|---|---|
| `Play(h)` | Plays a sound once. A sound can overlap itself, up to 8 copies |
| `PlayWith(h, audio.Playback{Volume, Pitch, Pan})` | The same, adjusted; zero fields mean defaults |
| `PlayMusic(h, loop)` | Starts a track from the beginning |
| `StopMusic(h)`, `MusicPlaying(h)` | |
| `SetMusicVolume(h, v)` | 0..1 |

The master volume is the `audio.Settings{Volume}` resource.

In the browser, sound stays off until the player clicks, taps or presses a key on the page (browsers require it); nothing needs to change in your code.

## Sounds from code

No sound files yet? Generate beeps:

```go
blip := audio.SoundFromSamples(audio.Tone(880, 0.1), audio.SampleRate) // 880 Hz for 0.1 s
h := soundStore.Get().Add(blip) // soundStore *illusion.Res[asset.Assets[audio.Sound]]
```

`Tone` makes a sine wave with a short fade in and out, so it doesn't click. `SoundFromSamples` takes any mono samples in −1…1. Both need the audio device, so call them from `Startup` or later.
