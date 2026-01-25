# [Engine::Components::SpriteRenderer](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/renderers/sprite_renderer.rb)

Renders a 2D sprite in 3D space using a quad mesh.

```ruby
material = Engine::Material.create(shader: Engine::Shader.instanced_sprite)
material.set_texture("image", Engine::Texture.for("assets/player.png"))
material.set_vec4("spriteColor", Vector[1, 1, 1, 1])

Engine::Components::SpriteRenderer.create(material: material)
```

## Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `material` | Material | Material with sprite shader and texture |

## Methods

### `colour=(value)`

Set the sprite tint colour.

```ruby
sprite_renderer.colour = Vector[1, 0, 0, 1]  # Red tint
```

## Notes

- Use with `Shader.instanced_sprite`
- For spritesheet animation, set `frameCoords` on the material
