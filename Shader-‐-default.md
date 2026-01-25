# Shader.default

The standard shader for 3D meshes with lighting. Supports textures, normal maps, and works with all light types (point, spot, directional).

```ruby
material = Engine::Material.create(shader: Engine::Shader.default)
material.set_texture("image", Engine::Texture.for("assets/brick.png"))
material.set_texture("normalMap", Engine::Texture.for("assets/brick_normal.png"))
material.set_float("specularStrength", 0.8)
```

## Uniforms

| Uniform | Type | Default | Description |
|---------|------|---------|-------------|
| `image` | Texture | white | Surface texture (diffuse/albedo map) |
| `normalMap` | Texture | flat normal | Adds surface detail without extra geometry |
| `baseColour` | Vec3 | `[1, 1, 1]` | Tint colour multiplied with texture |
| `diffuseStrength` | Float | `0.5` | How much light scatters across surface (0-1) |
| `specularStrength` | Float | `0.7` | How shiny/reflective the surface is (0-1) |
| `specularPower` | Float | `32.0` | Tightness of specular highlight (higher = smaller, sharper) |
| `roughness` | Float | `0.5` | Surface roughness for post-processing effects (0-1) |

## Typical Values

| Surface | diffuseStrength | specularStrength | specularPower |
|---------|-----------------|------------------|---------------|
| Matte plastic | 0.8 | 0.2 | 8 |
| Wood | 0.6 | 0.3 | 16 |
| Metal | 0.3 | 0.9 | 64 |
| Mirror | 0.1 | 1.0 | 128 |
| Rubber | 0.9 | 0.1 | 4 |

## Notes

- If no `image` texture is set, the surface will be solid `baseColour`
- Normal maps should be in tangent space (typical blue-ish normal maps)
- This shader responds to all engine lights automatically
