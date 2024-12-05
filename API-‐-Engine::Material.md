## What is an `Engine::Material`?
Materials hold all the information in order to render a mesh, sprite, piece of text or UI element. The core of the material is the shader, a piece of code written in GLSL that runs on the GPU to decide on the colour of rendered pixels (among other things). The material also contains all the per-frame data that can be read by the shader as it runs in order to modify how the output looks at runtime. This might be a colour, texture or some other exotic piece of information.

## API
### Constructor
`shader`: The `Engine::Shader` used by the renderer.

### `set_mat4(name, value)`
Sets a 4x4 `Matrix` shader uniform for use by the shader.

`name`: The name of the uniform as defined by the GLSL in the shader.

`value`: The 4x4 `Matrix` that will be set in the shader.

### `set_vec3(name, value)`
Sets a 3 component `Vector` shader uniform for use by the shader.

`name`: The name of the uniform as defined by the GLSL in the shader.

`value`: The 3 component `Vector` that will be set in the shader.

### `set_vec4(name, value)`
Sets a 4 component `Vector` shader uniform for use by the shader.

`name`: The name of the uniform as defined by the GLSL in the shader.

`value`: The 4 component `Vector` that will be set in the shader.

### `set_float(name, value)`
Sets a float shader uniform for use by the shader.

`name`: The name of the uniform as defined by the GLSL in the shader.

`value`: The float that will be set in the shader.

### `set_texture(name, value)`
Sets an `Engine::Texture` shader uniform for use by the shader.

`name`: The name of the uniform as defined by the GLSL in the shader.

`value`: The `Engine::Texture` that will be set in the shader.

***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/material.rb