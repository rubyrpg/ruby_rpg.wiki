# [Engine::Texture](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/texture.rb)

Loads and caches image files for use in materials.

```ruby
texture = Engine::Texture.for("assets/player.png")
material.set_texture("image", texture)
```

## Methods

### `Texture.for(path, source: :game)` → Texture

Loads a texture from a file path. Textures are cached - calling with the same path returns the same texture.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `path` | String | - | Path to image file (relative to game/engine directory) |
| `source` | Symbol | `:game` | `:game` for your assets, `:engine` for built-in engine textures |

## Supported Formats

PNG files are supported via ChunkyPNG. Images are automatically flipped vertically on load to follow OpenGL convention (V=0 at bottom).

## Example

```ruby
# Load a texture and apply to a material
material = Engine::Material.create(shader: Engine::Shader.default)
material.set_texture("image", Engine::Texture.for("assets/textures/brick.png"))
```

## Notes

- Textures are automatically cached - loading the same path twice returns the same texture
- Paths are relative to your game directory (or engine directory if `source: :engine`)
- Use `source: :engine` to load textures bundled with the engine
