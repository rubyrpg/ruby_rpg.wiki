# [Engine::ComputeShader](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/compute_shader.rb)

GPU compute shaders for massively parallel computation. Work groups specify execution dimensions (width, height, depth) - code runs for every point in the 3D grid.

## Platform Differences

On **Mac**, compute shaders use Metal instead of OpenGL. The engine automatically looks for a `.metal` file alongside your GLSL shader:

```
my_shader.comp   → used on Linux/Windows (GLSL)
my_shader.metal  → used on Mac (Metal Shading Language)
```

Metal shaders must have an entry point named `computeMain`.

## Example: Invert Colours

A simple shader that inverts the colours of a texture.

**shaders/invert.comp** (GLSL - Linux/Windows)
```glsl
#version 430

layout(local_size_x = 8, local_size_y = 8) in;
layout(rgba32f, binding = 0) uniform image2D img;

uniform float strength;

void main() {
    ivec2 pixel = ivec2(gl_GlobalInvocationID.xy);
    vec4 colour = imageLoad(img, pixel);
    vec4 inverted = vec4(1.0 - colour.rgb, colour.a);
    vec4 result = mix(colour, inverted, strength);
    imageStore(img, pixel, result);
}
```

**shaders/invert.metal** (Metal - Mac)
```metal
#include <metal_stdlib>
using namespace metal;

struct Uniforms {
    float strength;
};

kernel void computeMain(texture2d<float, access::read_write> img [[texture(0)]],
                        constant Uniforms& uniforms [[buffer(0)]],
                        uint2 gid [[thread_position_in_grid]]) {
    float4 colour = img.read(gid);
    float4 inverted = float4(1.0 - colour.rgb, colour.a);
    float4 result = mix(colour, inverted, uniforms.strength);
    img.write(result, gid);
}
```

**Ruby usage**
```ruby
# Create shader (automatically picks .comp or .metal based on platform)
shader = Engine::ComputeShader.new("shaders/invert.comp")

# Run on a texture
shader.dispatch(
  texture.width, texture.height, 1,
  textures: [texture],
  floats: { strength: 0.5 }
)
```

---

## Constructor

### `ComputeShader.new(shader_path)` → ComputeShader

**Parameters:**
- `shader_path` (String) - Path to shader file. On Mac, `.comp`/`.glsl` extension is replaced with `.metal`

---

## Instance Methods

### `dispatch(width, height, depth, textures:, floats:, ints:)` → void

Executes the compute shader.

**Parameters:**
- `width` (Integer) - Work group X size
- `height` (Integer) - Work group Y size
- `depth` (Integer) - Work group Z size
- `textures` (Array) - Textures for shader access. Default: `[]`
- `floats` (Hash) - Float uniforms. Default: `{}`
- `ints` (Hash) - Integer uniforms. Default: `{}`
