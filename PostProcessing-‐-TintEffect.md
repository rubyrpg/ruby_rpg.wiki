# [Rendering::TintEffect](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/post_processing/tint_effect.rb)

Applies a colour overlay for colour grading and mood effects.

```ruby
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.tint(color: [1.0, 1.0, 1.0], intensity: 0.5)
)
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `color` | Array | `[1.0, 1.0, 1.0]` | RGB tint colour (0.0-1.0 each) |
| `intensity` | Float | `0.5` | Blend strength (0.0 = no effect, 1.0 = full tint) |

## Examples

```ruby
# Warm sunset tint
Rendering::PostProcessingEffect.tint(color: [1.0, 0.9, 0.7], intensity: 0.3)

# Cool night tint
Rendering::PostProcessingEffect.tint(color: [0.7, 0.8, 1.0], intensity: 0.4)

# Sepia tone
Rendering::PostProcessingEffect.tint(color: [1.0, 0.9, 0.6], intensity: 0.6)

# Horror red
Rendering::PostProcessingEffect.tint(color: [1.0, 0.3, 0.3], intensity: 0.5)
```
