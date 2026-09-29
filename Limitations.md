# Limitations

Illusion is young. Things that aren't there yet, or that work differently from what you might expect:

**Rendering**
- One active 3D camera and one directional light; no shadows or post-processing.
- `Hidden` isn't inherited: hiding a parent leaves its children visible.
- No interpolation between fixed steps, so physics-driven motion can look slightly stepped at high frame rates.

**Physics**
- Physics entities must be root entities.
- Colliders ignore `Transform.Scale`.
- No joints or constraints yet (Jolt has them; the glue doesn't expose them).

**ECS and scheduling**
- Systems run on one thread, because raylib must stay on the main thread.
- A reader in a fixed-step schedule running slower than the frame rate can miss events.
- Requesting the current state again doesn't re-run `OnExit`/`OnEnter`.
- Ark's `OnCreateEntity` observers see zero component values for entities spawned through `Commands`.

**Assets**
- References are counted by hand: `Loader.Release` drops one, and copying a handle into a component doesn't add one.
- A rewritten OBJ copy (for files with large faces) goes in the model's folder; if that folder isn't writable, textures named in its `.mtl` can't load.

**Platforms**
- CI builds and tests on Linux, macOS and Windows, but games have only been played on macOS (Apple Silicon) so far.
- Browser builds are experimental: they cover the raylib functions illusion and its examples use, only the default font, and not meshes you build yourself. See [[Web Builds]].
