# [Rendering::BloomEffect](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/post_processing/bloom_effect.rb)

Makes bright areas of the scene glow, simulating how cameras capture bright light sources.

```ruby
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.bloom(threshold: 0.7, intensity: 1.0, blur_passes: 2, blur_scale: 1.0)
)
```

## How It Works

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Extract    │     │    Blur     │     │   Combine   │
│  Bright     │────▶│  (multiple  │────▶│  Original   │
│  Pixels     │     │   passes)   │     │  + Bloom    │
└─────────────┘     └─────────────┘     └─────────────┘
```

1. Extract pixels above brightness threshold
2. Blur the bright pixels (ping-pong blur passes)
3. Add blurred glow back to the original image

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `threshold` | Float | `0.7` | Minimum brightness to glow (0.0-1.0) |
| `intensity` | Float | `1.0` | Glow strength multiplier |
| `blur_passes` | Integer | `2` | Number of blur iterations (more = softer) |
| `blur_scale` | Float | `1.0` | Blur radius multiplier |

## Examples

```ruby
# Subtle glow
Rendering::PostProcessingEffect.bloom(threshold: 0.9, intensity: 0.5)

# Strong neon effect
Rendering::PostProcessingEffect.bloom(threshold: 0.5, intensity: 2.0, blur_passes: 4)
```
