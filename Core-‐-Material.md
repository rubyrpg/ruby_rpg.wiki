# [Engine::Material](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/material.rb)

A Material answers the question: **"How should this surface look?"**

When rendering, you need three things:
- **Mesh** - The shape (vertices, triangles)
- **Material** - The appearance (colours, textures, shininess)
- **Shader** - The code that combines them into pixels

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    Mesh     │     │  Material   │     │   Shader    │
│  (shape)    │ ──▶ │ (settings)  │ ──▶ │   (code)    │ ──▶ Pixels
│             │     │             │     │             │
│ vertices    │     │ textures    │     │ how to      │
│ triangles   │     │ colours     │     │ combine     │
│ normals     │     │ shininess   │     │ everything  │
└─────────────┘     └─────────────┘     └─────────────┘
```

## What's in a Material?

A Material contains:
1. **A [Shader](API-‐-Engine::Shader)** - The GPU program that does the actual rendering
2. **Uniforms** - Values the shader reads (textures, numbers, colours)

Think of it like this: the Shader is a recipe, and the Material provides the ingredients.

## When Do You Need One?

Any time you render something visible:
- `MeshRenderer` needs a material to draw 3D objects
- `SpriteRenderer` uses materials internally
- Custom renderers need materials

## Example: Shiny Red Metal

```ruby
# Create material with the default lit shader
material = Engine::Material.create(shader: Engine::Shader.default)

# Set the surface texture
material.set_texture("image", Engine::Texture.for("assets/metal.png"))

# Make it shiny (high specular)
material.set_float("specularStrength", 0.9)
material.set_float("specularPower", 64.0)

# Tint it red via ambient light
material.set_vec3("ambientLight", Vector[0.3, 0.1, 0.1])

# Use it on a mesh
Engine::GameObject.create(
  name: "Shiny Sphere",
  components: [
    Engine::Components::MeshRenderer.create(
      mesh: Engine::Mesh.for("assets/sphere"),
      material: material
    )
  ]
)
```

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
