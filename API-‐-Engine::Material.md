# [Engine::Material](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/material.rb)

Holds all rendering data for a mesh, sprite, text, or UI element. Contains a shader plus per-frame uniforms (textures, colours, values) that the shader reads at runtime.

```ruby
material = Engine::Material.create(shader: Engine::Shader.default)
material.set_texture("image", my_texture)
material.set_float("specularPower", 32.0)
material.set_vec3("ambientLight", Vector[0.1, 0.1, 0.1])
```

---

## Serialization

Material is serializable. Use `.create()` instead of `.new()`.

| Attribute | Type | Description |
|-----------|------|-------------|
| `shader` | Shader | The GLSL shader program |
| `floats` | Hash | Float uniforms |
| `ints` | Hash | Integer uniforms |
| `vec2s` | Hash | 2-component vector uniforms |
| `vec3s` | Hash | 3-component vector uniforms |
| `vec4s` | Hash | 4-component vector uniforms |
| `mat4s` | Hash | 4x4 matrix uniforms |
| `textures` | Hash | Texture uniforms |

---

## Class Methods

### `Material.create(shader:)` → Material

Factory method. **Do not use `.new()` directly.**

**Parameters:**
- `shader` (Shader) - The `Engine::Shader` to use

---

## Instance Methods - Setting Uniforms

### `set_mat4(name, value)` → void

Sets a 4x4 matrix uniform.

**Parameters:**
- `name` (String) - Uniform name as defined in GLSL
- `value` (Matrix) - 4x4 matrix

### `set_vec3(name, value)` → void

Sets a 3-component vector uniform.

**Parameters:**
- `name` (String) - Uniform name as defined in GLSL
- `value` (Vector) - 3-component vector

### `set_vec4(name, value)` → void

Sets a 4-component vector uniform.

**Parameters:**
- `name` (String) - Uniform name as defined in GLSL
- `value` (Vector) - 4-component vector

### `set_float(name, value)` → void

Sets a float uniform.

**Parameters:**
- `name` (String) - Uniform name as defined in GLSL
- `value` (Float) - Float value

### `set_texture(name, value)` → void

Sets a texture uniform.

**Parameters:**
- `name` (String) - Uniform name as defined in GLSL
- `value` (Texture) - `Engine::Texture` instance
