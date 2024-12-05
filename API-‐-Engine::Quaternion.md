## What is an `Engine::Quaternion`?
An `Engine::Quaternion` is a mathematical quantity similar to a matrix or vector that is very good for representing 3D angles. All the rotations under the hood use`Engine::Quaternion`. Whilst the components of an `Engine::Quaternion` might be opaque, the way multiple `Engine::Quaternion` objects combine together works the same as when you would rotate a real object in space. This might seem like a strange choice as a 3 component `Vector` can hold x, y and z rotations known as euler angles to achieve something similar. Using euler angles poses several issues. Firstly there are multiple ways to represent the same orientation using euler angles, for example `[0, 91, 0] == [180, 89, 180]` where the y component increments in a different direction in both cases. This causes a bug known as gimble lock and can be very tricky to fix without the use of an `Engine::Quaternion`. The second reason is that it can be very hard to compute how to manipulate euler angles to make a given rotation. `Engine::Quaternion` can fix this by providing methosds to generate rotations between given directions or about a given axis which can then be combined with the corrent orientation via a multiplication operation to apply the rotation. Once you understand that a given `Engine::Quaternion` represents the action of rotating an object they can be very useful.

## API
### `self.from_euler(euler)`
Create a new `Engine::Quaternion` that represents the same rotation as the given euler angles.

`euler`: The 3 component `Vector` of the euler angles in degrees for the rotation to convert.

### `self.from_angle_axis(angle, axis)`
Generate an `Engine::Quaternion` that rotates an object a given number of degrees about a fixed axis. This is useful for pivoting an object to look a certain direction.

`angle`: The angle in degrees through which to rotate.

`axis`: The 3 component `Vector` about which to rotate. Must be non-zero.

### Constructor
`w`: The `w` component of the `Engine::Quaternion`. This isn't human readable.

`x`: The `x` component of the `Engine::Quaternion`. This isn't human readable.

`y`: The `y` component of the `Engine::Quaternion`. This isn't human readable.

`z`: The `z` component of the `Engine::Quaternion`. This isn't human readable.

### `==(other)`
Compares the component values of the `Engine::Quaternion` with the `other`.

`other`: The `Engine::Quaternion` to be compared.

### `*(other)`
The resulting `Engine::Quaternion` rotation if you perform this rotation and then the `other` rotation.

`other`: The second rotation to be performed in the sequence to form the final, overall, rotation.

### `to_euler`
Converts the `Engine::Quaternion` to a 3 component `Vector` of euler angles in degrees. Beware that this may produce unexpected results due to multiple different, valid, representations of the same rotation in euler angles.

### `to_angle_axis`
A 3 component `Vector` representing an axis about which an object may be rotated to achieve the same rotation. The magnitude of the `Vector` is the angle in degrees that the rotation represents. This is useful when dealing with angular velocity as it is often represented in this form in equations.


***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/quaternion.rb