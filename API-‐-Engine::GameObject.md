## What is an `Engine::GameObject`?
All entities in the game are game objects. You can think of them a bit like you would think of an element in the DOM of a browser. You can move them around, add behaviour and add children.

They have `pos`, `rotation` and `scale` to locate them in the scene. They also form a hierachy of children and parents. A child will have position, rotation and scale relative to that of it's parent (and recursively up the tree). This means if you have an object at [0, 100, 0] with a child at [100, 0, 0], then the child will be at [100, 100, 0] in world coordinates as its posiiton is expressed in the local coordinates of its parent. This nesting helps solve all sorts of useful problems. 

The game object also has `components`. These are classes that inherit from `Engine::Component` the describe the behaviour of the object. They will be destroyed along with the object. This is where the majority of the programming you will do will be. There are various important components you can choose from to get started but most you will wrtie yourself for your own needs.

## API
### `self.objects`
An `Array` of `Engine::GameObject`. This is updated when new objects are created or when objects are destroyed.

### `self.destroy_all`
Marks all the objects for destruction. They will then be destroyed at the end of the current frame. This delay reduces the unexpected impact of destruction midframe that would cause disappearing objects.

### `self.destroyed_objects`
All the objects that are scheduled for deletion.


### Constructor

`name`: Defaults to `"Game Object"`. Sets the `name` of the object for identification later on.

`pos`: Defaults to `Vector[0, 0, 0]`. The position of the object relative to its parent.

`rotation`: Defaults to `0`. Can be a `Vector`, `Engine::Quaternion` or `Numeric` but will be converted to an 
 `Engine::Quaternion` right away. Relative to the object's parent.

`scale`: Defaults to `Vector[1, 1, 1]`. Sets the scale of the object relative to its parent.

`components`: Defaults to `[]`. An array of `Engine::Component` instances for the behaviour of the object. They will be destroyed with the object.

`parent`: Defaults to `nil`. Another `Engine::GameObject` that will be the parent of this object. This object will be destroyed if the pareent is destroyed.

### `pos`
The position of the object relative to the parent as a `Vector` with 3 components.

### `pos=(pos)`
Sets the position of the object relative to the parent.

`pos`: The `Vector` to set the position to. Should have 3 components (x, y and z).

### `rotation`
The orientation of the object relative to the parent. This is an `Engine::Quaternion`.

### `rotation=(rotation)`
Sets the rotation of the object relative to the parent. 

`rotation`: The `Engine::Quaternion` to set the rotation to relative to the parent. 

### `scale`
The scale of the object relative to the pareent. This is a `Vector` with 3 components.

### `scale=(scale)`
Sets the scale of the object relative to the parent.

`scale`: The `Vector` to set the scale to relative to the parent.

### `euler_angles`
The rotation of the object expressed in euler angles. Be careful using these for calculations as there are multiple ways to express a rotation in euler angles for the same rotation, not all increment in the same direction! This method is handy for debugging or simple situations. Use the `rotation` instead for most applications.

### `model_matrix`
A 4x4 `Matrix` representing position, rotation and scale. This `Matrix` constructed from the `model_matrix` of the `parent` and is heavily cached. It is used for calculating points relative to this object. It is a crucial part of the rendering process as it allows the engine to know where triangles are in world space.

### `components`
An `Array` of `Engine::Component` that are attached to this object. Each `Engine::Component` has access to this object as `game_object`. All `components` are destroyed when this object is destroyed.

### `parent`
The `Engine::GameObject` that is the parent of this object. Position, rotation and scale are relative to the position, rotation and scale of the parent. When the parent is destroyed, so is this object.

### `parent=(parent)`
Sets the parent. This will also remove this game object from the list of the children of the old parent as it is no longer a child of that object.

`parent`: The `Engine::GameObject` for the new parent. This can be `nil` to make the object exist in world space.

### `children`
A `Set` containing all `Engine::GameObject` instances that have their `parent` as this object. 

### `add_child(child)`
Adds a child to the `Set` of `children`. This also updates the parent of the `Engine::GameObject` passed in.

`child`: The child to add to the `Set` of `children`.

### `world_to_local_coordinate(world)`
Converts a point in world space to this object's local space. For example an object at [100, 0, 0] would see the point [50, 50, 50] as [-50, 50, 50].

`world`: The `Vector` to convert. It should have 3 coordinates.

### `local_to_weorld_coordinate(local)`
Converts a point in this object's local space to world space. For example an object at [100, 0, 0] would convert the point [50, 50, 50] to [150, 50, 50].

`local`: The `Vector` to convert. It should have 3 coordinates.

### `local_to_world_direction(local)`
Converts a direction `Vector` in local space to world space. This is different from converting a coordinate as the position must be decremented.

`local`: The direction `Vector` to convert. This should have 3 coordinates.

### `destroy!`
Marks the object for destruction. It will then be destroyed at the end of the frame along with any children recursively and all `components`. When an object is destroyed, all the methods except `destroyed?` are replaced with a method that raises an exception. This prevents accessing data on destroyed objects or trying to use them in any way.

### `destroyed?`
Checks if this object is destroyed and cannot be used.


***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/game_object.rb