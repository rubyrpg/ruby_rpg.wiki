# Engine::ComputeShader

GLSL compute shaders for massively parallel GPU computation. Unlike vertex/fragment shaders, not bound to geometry - you control invocation count.

Work groups specify execution dimensions (x, y, z). Code runs for every point in the 3D grid. Useful for image processing where indices map to pixels.

---

## Constructor

### `ComputeShader.new(compute_shader)` → ComputeShader

**Parameters:**
- `compute_shader` (String) - Path to compute shader file

---

## Instance Methods

### `dispatch(x, y, z, floats:, textures:, ints:, vec3s:, vec4s:, mat4s:)` → void

Executes the compute shader.

**Parameters:**
- `x` (Integer) - Work group X size (>= 1)
- `y` (Integer) - Work group Y size (>= 1)
- `z` (Integer) - Work group Z size (>= 1)
- `floats` (Hash) - Float uniforms. Default: `{}`
- `textures` (Array) - Textures for texture layouts. Default: `[]`
- `ints` (Hash) - Integer uniforms. Default: `{}`
- `vec3s` (Hash) - Vec3 uniforms. Default: `{}`
- `vec4s` (Hash) - Vec4 uniforms. Default: `{}`
- `mat4s` (Hash) - Mat4 uniforms. Default: `{}`

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/compute_shader.rb
