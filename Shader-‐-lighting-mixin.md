# Lighting Mixin

Include this in custom fragment shaders to use the engine's lighting system. Provides automatic support for point lights, spot lights, directional lights, shadows, and skybox ambient lighting.

```glsl
#version 400 core

// Your inputs
in vec3 Normal;
in vec3 FragPos;

out vec4 FragColour;

uniform vec3 cameraPos;

// Include the lighting system
#include "lighting/lighting.glsl"

void main()
{
    vec3 norm = normalize(Normal);
    vec3 viewDir = normalize(cameraPos - FragPos);

    // Calculate all lights with your material properties
    float diffuse = 0.5;
    float specular = 0.7;
    float specularPower = 32.0;

    vec3 lighting = CalcAllLights(norm, FragPos, viewDir, diffuse, specular, specularPower);

    vec3 baseColour = vec3(1.0, 0.5, 0.5);  // Your surface colour
    FragColour = vec4(baseColour * lighting, 1.0);
}
```

## CalcAllLights

The main function you'll use:

```glsl
vec3 CalcAllLights(
    vec3 normal,           // Surface normal (normalized)
    vec3 fragPos,          // Fragment position in world space
    vec3 viewDir,          // Direction from fragment to camera (normalized)
    float diffuseStrength, // How much light scatters (0-1)
    float specularStrength,// How shiny the surface is (0-1)
    float specularPower    // Tightness of specular highlight
)
```

Returns the combined light contribution from:
- All point lights (up to 16)
- All directional lights
- All spot lights (up to 16)
- Skybox ambient lighting

## Uniforms Added

The mixin adds these uniforms automatically:

| Uniform | Type | Description |
|---------|------|-------------|
| `skybox` | samplerCube | Skybox cubemap for ambient lighting (uses `@fallback skybox`) |
| `ambientStrength` | Float | Ambient light intensity (default 0.3) |
| `pointLights` | Array | Point light data (set by engine) |
| `directionalLights` | Array | Directional light data (set by engine) |
| `spotLights` | Array | Spot light data (set by engine) |
| `pointShadowMaps` | samplerCubeArray | Point light shadow maps |
| `directionalShadowMaps` | sampler2DArray | Directional shadow maps |
| `spotShadowMaps` | sampler2DArray | Spot shadow maps |

The light arrays and shadow maps are populated automatically by the engine's render pipeline. The skybox is set via `RenderPipeline.set_skybox_colors` and sampled for ambient lighting based on the surface normal.

## Requirements

Your vertex shader must output:
- `FragPos` - world space position of the fragment
- `Normal` - world space normal (doesn't need to be normalized)

Your fragment shader must have:
- `uniform vec3 cameraPos` - the engine sets this automatically

## Lighting Model

Uses Phong shading:
- **Diffuse**: Light scattered based on angle to surface
- **Specular**: Shiny highlights based on view angle
- **Ambient**: Base lighting from skybox to prevent pure black shadows

## Notes

- Shadows are handled automatically for lights with shadow casting enabled
- Point lights use inverse square falloff
- Spot lights have soft edges controlled by their inner/outer cone angles
