# [Engine::Components::MeshRenderer](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/renderers/mesh_renderer.rb)

Renders a 3D mesh with a material.

```ruby
Engine::Components::MeshRenderer.create(
  mesh: Engine::Mesh.for("assets/spaceship"),
  material: my_material
)
```

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `mesh` | Mesh | The 3D geometry to render |
| `material` | Material | How the surface looks (shader + uniforms) |
| `static` | Boolean | If true, transform is never updated (optimization) |

## Notes

- See [Mesh](API-‐-Engine%3A%3AMesh) for loading meshes
- See [Material](API-‐-Engine%3A%3AMaterial) for creating materials
- For simple shapes, use [StandardObjects](API-‐-Engine%3A%3AStandardObjects) instead
