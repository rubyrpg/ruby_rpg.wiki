## What is an `Engine::Mesh`?
An `Engine::Mesh` contains the geometry used by the rendering system to know the shape of what to draw. They consist of vertices of different pieces of data such as position, texture coordinates, normals, tangents and colours. The `Engine::Mesh` also knows how to arrange these vertices into triangles. All of this information is neatly pre-generated at import time and loaded from disk at runtime to avoid certain heavy operations. The mesh data is formatted in the correct way for the rendering system to directly upload it to the GPU for rendering.

## API
### `self.for(path)`
This method replaces the constructor as it is heavily cached. This loads the given mesh from the imported data.

`path`: The path relative to the root of the game. This will be modified to work out where the imported data is.

***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/mesh.rb