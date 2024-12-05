## What is `Engine::Input` for?
This module is to get information about the current state of the user's mouse and keybaord. It tracks if a button is currently down, has just been released or has just been pressed. You can also get the screen cooridnates of the cursor along with the delta of the cursor (even when it is disabled).

## API
### `self.key?(key)`
Checks to see if a keyboard button (or mouse button) is pressed. This is true for the first, last and all intermediate frames that the key is down.

`key`: The key code for the key. These are the same as the `GLFW` keycodes such as `GLFW::KEY_S`.

### `self.key_down?(key)`
Checks if a keyboard or mouse button was pressed this frame. This will only be true once per press.

`key`: The key code for the key. These are the same as the `GLFW` keycodes such as `GLFW::KEY_S`.

### `self.key_UP?(key)`
Checks if a keyboard or mouse button was released this frame. This will only be true once per press.

`key`: The key code for the key. These are the same as the `GLFW` keycodes such as `GLFW::KEY_S`.

### `self.mouse_pos`
The `Vector` representing the mouse position in pixels. This has 2 coordinates. `[0, 0]` is in the bottom left.

### `self.mouse_delta`
How many pixels the mouse pointer has moved in the last frame. This is still correct even when the cursor is disabled or hidden. Useful for first person camera controls.

***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/input.rb