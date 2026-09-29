# Assets

The `asset` package stores meshes, textures, models, sounds and anything else you want to share between entities, and gives out typed handles to them.

## Stores and handles

`asset.Assets[T]` is a resource holding every asset of type `T`. Adding an asset returns an `asset.Handle[T]`, a small value you put in components:

```go
func setup(meshes *illusion.Res[asset.Assets[render.Mesh]], cmd *illusion.Commands) {
	cube := meshes.Get().Add(render.Cuboid(1, 1, 1))
	cmd.Spawn(illusion.C(render.Mesh3d{Mesh: cube}), illusion.C(transform.Identity()))
}
```

| Method | |
|---|---|
| `Add(v)` | Stores `v`, returns its handle |
| `Get(h)` | The asset, or nil if it's gone |
| `Contains(h)` | Whether `h` still refers to something |
| `Remove(h)` | Frees it now |
| `Len()`, `Clear()` | |

The zero handle refers to nothing. A handle to a removed asset keeps returning nil, even after its slot is reused.

Plugins register the stores they need (`render` registers meshes, materials, textures and models; `audio` registers sounds and music). Everything left in a store is freed at shutdown, while the GPU and audio device are still alive. Register your own type with `asset.Register[T](app, onRemove)`.

## Loading files

`*asset.Loader[T]` is a parameter that loads files into the matching store:

```go
func setup(models *asset.Loader[render.Model], textures *asset.Loader[render.Texture]) {
	bee := models.MustLoad("bee.obj")      // panics if it can't load
	tex, err := textures.Load("palette.png") // or handle the error
	...
}
```

Paths are relative to the asset root, `"assets"` by default. Set it with `defaults.Config{AssetRoot: "..."}` or `asset.Plugin{Root: "..."}`. Loading happens immediately, on the main thread, so GPU assets are ready right away.

In browser builds, bundle the asset directory into the page (`web/build.sh -a assets`); the same paths then work unchanged. See [[Web Builds]].

Loading is **reference counted**. Loading a path that's already loaded returns the same handle and adds a reference; equivalent paths (`"a.png"`, `"./a.png"`) count as the same file. `Release(h)` drops a reference, and the asset is freed when the last one goes. Copying a handle into a component doesn't add a reference; Go has no destructors to take it away again.

| Loader method | |
|---|---|
| `Load(path)` | Handle and error |
| `MustLoad(path)` | Handle, or panic |
| `Release(h)` | Drops one reference |
| `Get(h)` | The asset |
| `Path(h)` | The path it came from |

## What can be loaded

| Type | Files | Page |
|---|---|---|
| `render.Model` | .obj, .gltf, .glb, .iqm, .vox, .m3d | [[Rendering 3D]] |
| `render.Texture` | .png, .jpg, .bmp, .tga, … (whatever raylib reads) | [[Rendering 2D]] |
| `audio.Sound` | .wav, .ogg, .mp3, .flac, .qoa | [[Audio]] |
| `audio.Music` | .ogg, .mp3, .wav, .flac, .qoa, .xm, .mod | [[Audio]] |

Add your own with `asset.RegisterLoader(app, loadFunc, onRemove)`, where `loadFunc` is `func(path string) (T, error)`.
