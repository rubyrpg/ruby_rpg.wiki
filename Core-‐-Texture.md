# [Engine::Texture](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/texture.rb)

Loads and caches image files for use in materials.

```ruby
texture = Engine::Texture.for("assets/player.png")
material.set_texture("image", texture)
```

## Methods

### `Texture.for(path, flip: false, source: :game)` → Texture

Loads a texture from a file path. Textures are cached - calling with the same path returns the same texture.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `path` | String | - | Path to image file (relative to game/engine directory) |
| `flip` | Boolean | `false` | Flip the image horizontally |
| `source` | Symbol | `:game` | `:game` for your assets, `:engine` for built-in engine textures |

## Supported Formats

PNG files are supported via ChunkyPNG.

## Example

```ruby
# Load a texture and apply to a material
material = Engine::Material.create(shader: Engine::Shader.default)
material.set_texture("image", Engine::Texture.for("assets/textures/brick.png"))

# Flip texture horizontally (useful for mirrored sprites)
flipped = Engine::Texture.for("assets/player.png", flip: true)
```

## Notes

- Textures are automatically cached - loading the same path twice returns the same texture
- Paths are relative to your game directory (or engine directory if `source: :engine`)
- The `flip` parameter creates a separate cached entry
- Use `source: :engine` to load textures bundled with the engine
