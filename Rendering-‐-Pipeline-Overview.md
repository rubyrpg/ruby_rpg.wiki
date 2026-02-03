# Rendering Pipeline Overview

**TL;DR:** The render pipeline handles all drawing automatically. Just add `MeshRenderer` components to your GameObjects, add lights, optionally configure a skybox and post-processing effects. Everything else happens behind the scenes.

---

## What It Does For You

When you call `Engine.start`, the render pipeline:
1. Renders shadow maps from each light's perspective
2. Draws all 3D objects with lighting
3. Renders the skybox
4. Applies post-processing effects (bloom, SSAO, etc.)
5. Draws UI on top
6. Outputs to screen

You don't call the pipeline directly - it runs every frame automatically.

## Pipeline Stages

```
┌────────────────────────────────────────────────────────────────────────┐
│                         FRAME RENDER                                   │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  1. SHADOWS              2. MAIN 3D              3. SKYBOX             │
│  ┌──────────────┐       ┌──────────────┐       ┌──────────────┐       │
│  │ Directional  │       │              │       │ Gradient or  │       │
│  │ Spot         │──────▶│  All meshes  │──────▶│ Cubemap      │       │
│  │ Point (cube) │       │  + lighting  │       │              │       │
│  └──────────────┘       └──────────────┘       └──────────────┘       │
│                                │                      │                │
│                                ▼                      ▼                │
│  4. POST-PROCESSING  ◀─────────┴──────────────────────┘                │
│  ┌────────────────────────────────────────────────────┐               │
│  │  SSR → SSAO → Bloom → DOF → Tint → ...             │               │
│  └────────────────────────────────────────────────────┘               │
│                                │                                       │
│                                ▼                                       │
│  5. UI                    6. SCREEN                                    │
│  ┌──────────────┐       ┌──────────────┐                              │
│  │ Sorted by    │──────▶│ Final        │                              │
│  │ z_layer      │       │ Output       │                              │
│  └──────────────┘       └──────────────┘                              │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

## Configuring the Skybox

Set a gradient skybox with three colours:

```ruby
Rendering::RenderPipeline.set_skybox_colors(
  ground: Vector[0.1, 0.1, 0.1],    # Colour below horizon
  horizon: Vector[0.3, 0.3, 0.4],   # Colour at horizon
  sky: Vector[0.1, 0.2, 0.4],       # Colour at zenith
  ground_y: -0.3,                   # Where ground starts (optional)
  horizon_y: 0.0,                   # Where horizon is (optional)
  sky_y: 1.0                        # Where sky colour is full (optional)
)
```

The skybox is rendered to a cubemap, which is used for reflections in materials.

## Multiple Render Targets (MRT)

The main 3D pass outputs to two textures simultaneously:

| Attachment | Contents |
|------------|----------|
| Color (ATTACHMENT0) | RGB colour + Alpha |
| Normal (ATTACHMENT1) | World-space normals (RGB) + Roughness (A) |

This G-buffer data enables effects like SSR (screen-space reflections) and SSAO (ambient occlusion) without extra geometry passes.

## Instanced Rendering

Objects with the same mesh + material are batched automatically:

```
┌─────────────────────────────────────────────────────────────┐
│ InstanceRenderer [mesh, material]                           │
│                                                             │
│   MeshRenderer 1 ──┐                                        │
│   MeshRenderer 2 ──┼──▶ Single draw call (GPU instancing)   │
│   MeshRenderer 3 ──┘                                        │
└─────────────────────────────────────────────────────────────┘
```

If you have 100 trees using the same mesh and material, they're drawn in one GPU call instead of 100.

## Shadow Mapping

Three shadow map arrays, one per light type:

| Light Type | Storage | Max Shadow Casters |
|------------|---------|-------------------|
| Directional | 2D Texture Array | 4 |
| Spot | 2D Texture Array | 4 |
| Point | Cubemap Array (6 faces each) | 4 |

Enable shadows on a light:
```ruby
DirectionLight.create(colour: [1, 1, 1], cast_shadows: true, shadow_distance: 50.0)
PointLight.create(range: 20, colour: [1, 0.9, 0.8], cast_shadows: true)
SpotLight.create(range: 30, inner_angle: 15, outer_angle: 20, cast_shadows: true)
```

## Post-Processing

Effects are applied in order, ping-ponging between two render textures:

```ruby
PostProcessingEffect.add(PostProcessingEffect.ssao)
PostProcessingEffect.add(PostProcessingEffect.bloom(threshold: 0.8))
PostProcessingEffect.add(PostProcessingEffect.depth_of_field(focus_distance: 10))
PostProcessingEffect.add(PostProcessingEffect.tint(color: [1.0, 0.9, 0.8]))
```

See the [PostProcessing pages](PostProcessing-‐-PostProcessingEffect) for available effects and parameters.

## GPU Profiling

Enable timing with the `GPU_PROFILE` environment variable:

```bash
GPU_PROFILE=1 bundle exec ruby my_game.rb
```

Every 60 frames, the console shows timing for each stage:

```
=== GPU Timing ===
shadows              0.52 ms ( 12.3%) ██
main_3d              2.14 ms ( 50.7%) ██████████
skybox               0.08 ms (  1.9%)
pp:Bloom             0.82 ms ( 19.4%) ███
ui                   0.21 ms (  5.0%) █
blit                 0.10 ms (  2.4%)
TOTAL                4.22 ms
====================
```

This helps identify performance bottlenecks.

## Key Classes

| Class | Role |
|-------|------|
| [`Rendering::RenderPipeline`](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/render_pipeline.rb) | Orchestrates the full frame |
| [`Rendering::InstanceRenderer`](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/instance_renderer.rb) | Batches same mesh+material objects |
| [`Rendering::RenderTexture`](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/render_texture.rb) | Off-screen render target |
| [`Rendering::ShadowMapArray`](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/shadow_map_array.rb) | 2D shadow storage for directional/spot |
| [`Rendering::CubemapShadowMapArray`](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/cubemap_shadow_map_array.rb) | Cubemap shadow storage for point lights |
| [`Rendering::SkyboxRenderer`](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/rendering/skybox_renderer.rb) | Renders skybox to cubemap and screen |

## Example: Minimal Lit Scene

```ruby
# Skybox
Rendering::RenderPipeline.set_skybox_colors(
  ground: Vector[0.05, 0.05, 0.05],
  horizon: Vector[0.2, 0.2, 0.3],
  sky: Vector[0.1, 0.15, 0.3]
)

# A light
Engine::GameObject.create(
  rotation: Quaternion.from_euler(45, -30, 0),
  components: [DirectionLight.create(colour: [1, 1, 0.9], cast_shadows: true)]
)

# A mesh
Engine::GameObject.create(
  pos: Vector[0, 0, 0],
  components: [
    MeshRenderer.create(
      mesh: Engine::Mesh.from_file("models/tree.obj"),
      material: Engine::Material.create(
        shader: Engine::Shader.default,
        properties: { "albedo" => Engine::Texture.from_file("textures/tree.png") }
      )
    )
  ]
)

# Optional post-processing
PostProcessingEffect.add(PostProcessingEffect.bloom(threshold: 1.0, intensity: 0.3))
```

The pipeline handles shadows, lighting calculations, skybox reflections, and bloom automatically.
