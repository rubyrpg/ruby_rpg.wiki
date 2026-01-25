# [Engine::Components::DirectionLight](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/direction_light.rb)

A light that shines in one direction everywhere in the scene, like the sun.

```ruby
Engine::Components::DirectionLight.create(
  colour: Vector[1.4, 1.4, 1.2],
  cast_shadows: true,
  shadow_distance: 50.0
)
```

## Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `colour` | Vector | `[1, 1, 1]` | RGB colour (can exceed 1.0 for brightness) |
| `cast_shadows` | Boolean | `true` | Whether to cast shadows |
| `shadow_distance` | Float | `50.0` | How far shadows extend from camera |

## Notes

- Direction comes from the GameObject's rotation (points forward)
- Position doesn't matter - light is infinite
