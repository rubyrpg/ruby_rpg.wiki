## What is an `Engine::ComputeShader`?
This class is used to manage compute shaders. Compute shaders are pieces of code written GLSL (OpenGL Shader Language) that runs on the GPU to do massively parallel computations on the GPU. This class loads the compute shader from disk, compiles it, uploads the compiled program to the GPU and manages its lifecycle and uniform parameter usage. 

Compute shaders are similar to regular shaders in the way the code is written however they allow a bit more flexibility in how they are used. You are not bound by the geometry of an object you wish to draw like you are with vertex or fragment shaders so you can specify how many times the code is invoked. Specifying the number of invocations is known as the work group and it consists of x, y and z integer parameters, invoking the code for every integer in the product of the ranges 1...x, 1...y, 1...z for a total of x * y * z invocations. This may seem odd but when you're often dealing with textures it is very handy as you can retrieve the index of the execution from the GLSL in order to process input images.

Compute shaders also take different kinds of parameters. They have location parameters which are drawn straight from large buffers of data such as meshes or instance buffers and tend to remain static for a given vertex. They also have uniform parameters which can be changed on a per frame basis and are useful for animating the shader over time. Different systems limit the number of available uniforms you can use differently.

## API
### Constructor
`compute_shader`: The path to the compute shader.

### `dispatch(x, y, z, floats: {}, textures: [], ints: {}, vec3s: {}, vec4s: {}, mat4s: {})`
Execute the compute shader with given work group size and uniforms.

`x`: The integer `x` size of the work group, must be `>= 1`.

`y`: The integer `y` size of the work group, must be `>= 1`.

`z`: The integer `z` size of the work group, must be `>= 1`.

`floats`: Hash of float uniforms to be used in the dispatch.

`textures`: Array of textures for use in texture layouts.

`ints`: Hash of integer uniforms to be used in the dispatch.

`vec3s`: Hash of vec3 uniforms to be used in the dispatch.

`vec4s`: Hash of vec4 uniforms to be used in the dispatch.

`mat4s`: Hash of mat4 uniforms to be used in the dispatch. 

***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/compute_shader.rb