# [Engine::Shader](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/shader.rb)

Manages GLSL shader programs that run on the GPU. Handles loading, compilation, uploading, and uniform management.

Shaders have two parts:
- **Vertex shader** - Runs per vertex, sets position, passes data to fragment shader
- **Fragment shader** - Runs per pixel, outputs final colour

Use `Engine::Shader` with `Engine::Material` for rendering.

```ruby
# Use a built-in shader
material = Engine::Material.create(shader: Engine::Shader.default)

# Use a custom shader
custom = Engine::Shader.from_file("shaders/custom_vertex.glsl", "shaders/custom_frag.glsl")
material = Engine::Material.create(shader: custom)
```

---

## Serialization

Shader is serializable. Use `.from_file()` for custom shaders or the built-in static methods.

| Attribute | Type | Description |
|-----------|------|-------------|
| `vertex_path` | String | Path to vertex shader file |
| `fragment_path` | String | Path to fragment shader file |

---

## Class Methods - Built-in Shaders

### `self.default` → Shader

Standard lighting model with normal map support. Works with lighting components.

### `self.vertex_lit` → Shader

Uses vertex colours from mesh instead of textures.

### `self.skybox_cubemap` → Shader

Cubemap skybox shader.

### `self.sprite` → Shader

Flat textures with spritesheet animation support.

### `self.text` → Shader

Text rendering in 3D space.

### `self.ui_sprite` → Shader

2D textures on UI layer (not clipped by geometry).

### `self.ui_text` → Shader

Text on UI layer.

### `self.instanced_sprite` → Shader

Efficient instanced sprite rendering.

### `self.fullscreen` → Shader

Fullscreen post-processing effects.

### `self.colour` → Shader

Solid colour rendering.

### `self.shadow` → Shader

Directional light shadow mapping.

### `self.point_shadow` → Shader

Point light shadow mapping.

---

## Class Methods - Custom Shaders

### `Shader.from_file(vertex_path, fragment_path)` → Shader

Creates a custom shader from GLSL files. Results are cached.

**Parameters:**
- `vertex_path` (String) - Path to vertex shader file
- `fragment_path` (String) - Path to fragment shader file
