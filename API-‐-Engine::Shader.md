## What is an `Engine::Shader`?
This class is used to manage shaders. Shaders are pieces of code written GLSL (OpenGL Shader Language) that runs on the GPU to decide how a piece of geometry should be drawn. This class loads the shaders from disk, compiles them, uploads the compiled program to the GPU and manages its lifecycle and uniform parameter usage. 

Shaders come in twwo halves, the vertex shader and the fragment shader. The vertex shader runs first, followed by the fragment shader, using data from the vertex shader to inform the fragment shader. You can think of shader code as the internal block of a for loop. In the vertex shader, the code will be run over every vertex of the geometry with the goal of setting the position of the vertex and passing any additional information to the fragment shader. The fragment shader runs for every pixel within the triangles bounded by the vertices. As there are more pixels (or fragments) than vertices in most cases, the data passed from vertex to fragment shader are interpolated and you will be given an intermediate value to work with in the fragment shader. 

Shaders also take different kinds of parameters. They have location parameters which are drawn straight from large buffers of data such as meshes or instance buffers and tend to remain static for a given vertex. They also have uniform parameters which can be changed on a per frame basis and are useful for animating the shader over time. Different systems limit the number of available uniforms you can use differently.

The `Engine::Shader` abstraction is used in conjunction with the rest of the rendering system to deal with a lot of these intricacies such as compilation and shader managment and caching. You'll need an `Engine::Shader` whenever you use an `Engine::Material`.

## API
### `self.default`
This gives you an `Engine::Shader` using the default shader with the standard lighting model. This shader is built to work with the provided lighting components. This shader also supports normal maps to add fine detail to the surface of the object.

### `self.vertex_lit`
This gives you an `Engine::Shader` using the vertex lit shader. This takes colour information from the mesh itself rather than using textures for UV coordinates.

### `self.skybox`
This gives you an `Engine::Shader` using the standard skybox. This shader contains a gradient near the ground for use on a plane at the back of the camera.

### `self.sprite`
This gives you an `Engine::Shader` using the sprite shader. Sprites are flat textures that can be animated using a spritesheet animation when providing the correct uniforms over time.

### `self.text`
This gives you an `Engine::Shader` using the text shader. It is for rendering text that hovers in 3D space using the relevant renderer. 

### `self.ui_sprite`
This gives you an `Engine::Shader` using the UI sprite shader. This is allows you to render 2D textures directly onto the UI so they won't be clipped through by other geometry.

### `self.ui_text`
This gives you an `Engine::Shader` using the UI text shader. This is allows you to render text directly onto the UI.

### Constructor
`vertex_shader`: The path to the vertex shader.

`fragment_shader`: The path to the fragment shader.


***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/shader.rb