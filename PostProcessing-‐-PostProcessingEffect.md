# [Rendering::PostProcessingEffect](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/post_processing/post_processing_effect.rb)

Add visual effects like bloom, ambient occlusion, and depth of field to your scene.

```ruby
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.bloom(threshold: 0.7, intensity: 1.0, blur_passes: 2, blur_scale: 1.0)
)
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.ssao(kernel_size: 16, radius: 0.5, bias: 0.025, power: 2.0, blur_size: 2, depth_threshold: 1000.0)
)
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.ssr(max_steps: 64, max_ray_distance: 50.0, thickness: 0.5, ray_offset: 2.0)
)
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.depth_of_field(focus_distance: 10.0, focus_range: 50.0, blur_amount: 3.0, near: 0.1, far: 1000.0)
)
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.tint(color: [1.0, 1.0, 1.0], intensity: 0.5)
)
```

## How It Works

```
┌─────────────────────────────────────────────────────┐
│  3D Scene → Effect 1 → Effect 2 → ... → Screen     │
└─────────────────────────────────────────────────────┘
```

Effects are applied in order after the main 3D pass. Each effect reads from one texture and writes to another, ping-ponging between them.

## Methods

### `add(effect)`
Add an effect to the pipeline.

### `remove(effect)`
Remove an effect.

### `clear`
Remove all effects.

## Built-in Effects

- [BloomEffect](PostProcessing-‐-BloomEffect) - Makes bright areas glow
- [SSAOEffect](PostProcessing-‐-SSAOEffect) - Darkens corners and crevices
- [SSREffect](PostProcessing-‐-SSREffect) - Screen-space reflections
- [DepthOfFieldEffect](PostProcessing-‐-DepthOfFieldEffect) - Blurs objects outside focus range
- [TintEffect](PostProcessing-‐-TintEffect) - Colour grading overlay

## Example

```ruby
# Cinematic look
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.ssao(power: 1.5)
)
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.bloom(threshold: 0.8, intensity: 0.6)
)
Rendering::PostProcessingEffect.add(
  Rendering::PostProcessingEffect.tint(color: [1.0, 0.95, 0.9], intensity: 0.3)
)
```

## Notes

- Order matters - effects are applied sequentially
- More effects = lower performance
- Effects can be toggled with `effect.enabled = false`
