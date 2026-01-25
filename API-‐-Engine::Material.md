# Engine::Material

Holds all rendering data for a mesh, sprite, text, or UI element. Contains a shader plus per-frame uniforms (textures, colours, values) that the shader reads at runtime.

---

## Constructor

### `Material.new(shader)` → Material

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

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/material.rb
