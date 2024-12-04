## What is the `Engine::Cursor`?
This is used to modify cursor behaviour. Depending on your game you may wish to hide the cursor and lock it to the middle of the screen for example in an FPS game or if you just want to get it out the way. You may need to get it back sometimes for interacting with menus or other things. This is where the methods to do that are.

# API
### `self.supported_modes`
A `Hash` of the different modes you can use and their `GLFW` consts that back them.

### `self.enable`
Enables the cursor. This mode sets the cursor to behave how you're used to. It can move freely and is visible.

### `self.hide`
Makes the cursor invisible. It can still move around, you may wish to render your own pointer.

### `self.disable`
Disables and locks the cursor to the middle of the screen. You can still use the input system to get cursor deltas for things like camera controls. This is best for first person games. 

### `self.set_input_mode(mode)`
Sets the input mode. All the other mode functions call this directly.

`mode`: A symbol. Either `:enable`, `:disable` or `:hide`.

### `self.get_input_mode`
The current input mode. This is a hash of either `:enable`, `:disable` or `:hide`.

### `self.restore_input_mode(original)`
Alias for `set_input_mode`.


***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/cursor.rb