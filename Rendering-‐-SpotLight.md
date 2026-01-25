# [Engine::Components::SpotLight](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/spot_light.rb)

A light that shines in a cone, like a flashlight or stage light.

```ruby
Engine::Components::SpotLight.create(
  range: 300,
  colour: Vector[1.0, 1.0, 1.0],
  inner_angle: 12.5,
  outer_angle: 17.5,
  cast_shadows: false
)
```

## Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `range` | Float | `300` | How far the light reaches |
| `colour` | Vector | `[1, 1, 1]` | RGB colour |
| `inner_angle` | Float | `12.5` | Full brightness cone (degrees) |
| `outer_angle` | Float | `17.5` | Edge of light cone (degrees) |
| `cast_shadows` | Boolean | `false` | Whether to cast shadows |

## Notes

- Position and direction come from the GameObject
- Light fades between inner and outer angles
