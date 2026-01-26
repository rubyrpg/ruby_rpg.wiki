# [Engine::Shader](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/shader.rb)

**TL;DR:** Use `Engine::Shader.default` for most 3D objects. Create a [Material](Core-‐-Material) with it, set textures/colours, attach to a `MeshRenderer`. Done.

---

A shader is a small program that runs on your GPU. While your Ruby code runs on the CPU, shaders handle the actual drawing - they're what turn your meshes and textures into pixels on screen.

## Why Shaders?

GPUs are built for parallel processing. A shader runs simultaneously on thousands of vertices or pixels at once, making rendering fast. Without shaders, you'd be drawing pixels one at a time on the CPU.

## The Rendering Pipeline

```
Your Game                          GPU
────────                          ────

Mesh (vertices) ──┐
                  ├──▶ Vertex Shader ──▶ Fragment Shader ──▶ Pixels
Material (data) ──┘         │                  │
                            │                  │
                      "Where should      "What colour
                       this point be?"    should this
                                          pixel be?"
```

## Vertex vs Fragment Shaders

| Stage | Runs Once Per | Job |
|-------|---------------|-----|
| **Vertex Shader** | Vertex (corner of triangle) | Transform 3D positions to screen positions |
| **Fragment Shader** | Pixel (inside triangle) | Calculate final colour using textures, lighting |

The vertex shader positions geometry. The fragment shader colours it in.

## Uniforms

Shaders need data to work with - textures, colours, light positions, etc. This data is passed via **uniforms**. A uniform is a variable in the shader that stays constant for the entire draw call.

```
Ruby (CPU)                         GLSL Shader (GPU)
──────────                         ────────────────

material.set_texture("image", t)   uniform sampler2D image;
material.set_float("shininess", 32)   uniform float shininess;
material.set_vec3("lightPos", v)   uniform vec3 lightPos;
```

A [Material](Core-‐-Material) is essentially a shader + a collection of uniforms. The shader defines what uniforms it expects, and the material provides the values.

## How It Fits Together

1. Your game creates a [Material](Core-‐-Material) with a Shader
2. You set uniforms on the material (textures, colours, numbers)
3. A `MeshRenderer` sends the mesh and uniforms to the GPU
4. The vertex shader runs on every vertex, positioning the triangles
5. The fragment shader runs on every pixel, reading uniforms to calculate colour

```ruby
# Use a built-in shader
material = Engine::Material.create(shader: Engine::Shader.default)

# Use a custom shader (source: :game is default)
custom = Engine::Shader.for("custom_vertex.glsl", "custom_frag.glsl")
material = Engine::Material.create(shader: custom)
```

## Built-in Shaders

| Shader | Use Case |
|--------|----------|
| [`Shader.default`](Shader-‐-default) | 3D meshes with lighting and normal maps |
| [`Shader.vertex_lit`](Shader-‐-vertex_lit) | Meshes using vertex colours instead of textures |
| [`Shader.instanced_sprite`](Shader-‐-instanced_sprite) | 2D sprites with spritesheet animation |
| `Shader.text` | Text in 3D space |
| `Shader.ui_sprite` | 2D sprites on UI layer |
| `Shader.ui_text` | Text on UI layer |
| `Shader.colour` | Solid colour (no texture) |
| `Shader.fullscreen` | Post-processing effects |
| `Shader.skybox_cubemap` | Cubemap skybox |
| `Shader.shadow` | Directional/spot light shadows (internal) |
| `Shader.point_shadow` | Point light shadows (internal) |

## Writing Custom Shaders

### Includes (Mixins)

The engine preprocesses `#include` directives, letting you split shaders into reusable files:

```glsl
#version 400 core

#include "lighting/lighting.glsl"   // Include the lighting system
#include "my_shared_utils.glsl"     // Include your own files

void main() {
    // ...
}
```

Paths are relative to the including file. Circular includes are handled safely (each file included once).

Available engine includes:
- `lighting/lighting.glsl` - Full lighting system ([docs](Shader-‐-lighting-mixin))

### Texture Fallbacks

When a texture uniform isn't set on the material, you can specify a fallback using a comment:

```glsl
uniform sampler2D image;      // @fallback white
uniform sampler2D normalMap;  // @fallback normal
uniform sampler2D shadowMask; // @fallback black
uniform samplerCube skybox;   // @fallback skybox
```

| Fallback | Description |
|----------|-------------|
| `white` | 1x1 white texture (255, 255, 255) |
| `normal` | 1x1 flat normal map (128, 128, 255) - neutral blue |
| `black` | 1x1 black texture (0, 0, 0) |
| `skybox` | Engine's skybox cubemap (set via `RenderPipeline.set_skybox_colors`) |

This prevents errors when textures are optional. Without a fallback, missing textures cause undefined behaviour.

---

## Serialization

Shader is serializable. Use `.for()` to load custom shaders (results are cached).

| Attribute | Type | Description |
|-----------|------|-------------|
| `vertex_path` | String | Path to vertex shader file (just the filename, not full path) |
| `fragment_path` | String | Path to fragment shader file (just the filename, not full path) |
| `source` | Symbol | `:game` (default) for your shaders, `:engine` for built-in engine shaders |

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

### `Shader.for(vertex_path, fragment_path, source: :game)` → Shader

Creates a custom shader from GLSL files. Results are cached.

**Parameters:**
- `vertex_path` (String) - Vertex shader filename (e.g. `"custom_vertex.glsl"`)
- `fragment_path` (String) - Fragment shader filename (e.g. `"custom_frag.glsl"`)
- `source` (Symbol) - `:game` (default) for your shaders, `:engine` for built-in engine shaders
