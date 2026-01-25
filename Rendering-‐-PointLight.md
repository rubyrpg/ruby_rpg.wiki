# [Engine::Components::PointLight](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/point_light.rb)

A light that shines outward in all directions from a point, like a light bulb.

```ruby
Engine::Components::PointLight.create(
  range: 300,
  colour: Vector[1.0, 0.8, 0.6],
  cast_shadows: false
)
```

## Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `range` | Float | `300` | How far the light reaches |
| `colour` | Vector | `[1, 1, 1]` | RGB colour |
| `cast_shadows` | Boolean | `false` | Whether to cast shadows |

## Notes

- Position comes from the GameObject's position
- Light falls off with distance (inverse square)
- Shadow-casting point lights are expensive (max 4)
