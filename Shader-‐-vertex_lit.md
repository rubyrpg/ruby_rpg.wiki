# Shader.vertex_lit

For meshes that use vertex colours instead of textures. Useful for procedurally generated geometry or stylised low-poly art where colours are baked into the mesh vertices.

```ruby
material = Engine::Material.create(shader: Engine::Shader.vertex_lit)
material.set_float("diffuseStrength", 0.6)
material.set_float("specularStrength", 0.3)
```

## Uniforms

| Uniform | Type | Default | Description |
|---------|------|---------|-------------|
| `diffuseStrength` | Float | - | How much light scatters across surface (0-1) |
| `specularStrength` | Float | - | How shiny/reflective the surface is (0-1) |
| `specularPower` | Float | - | Tightness of specular highlight |
| `roughness` | Float | - | Surface roughness for post-processing effects (0-1) |

## When to Use

- Low-poly stylised art
- Procedurally generated meshes with per-vertex colours
- Debug visualisations
- Terrain with painted vertex colours

## Notes

- Colours come from the mesh's vertex data, not from uniforms
- Still responds to engine lights like the default shader
- No texture support - use `Shader.default` if you need textures
