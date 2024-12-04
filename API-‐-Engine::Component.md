## What is an `Engine::Component`?
Components form the behaviour of your game. You attach any number of them onto your `Engine::GameObject` instances and they will tell the object what to do. This class should be used as a base class for your own implementations and is not intended to be used directly. They are destroyed along with their host `Engine::GameObject`.

# API
## `self.destroyed_components`
An `Array` of components that have been destroyd and will be erased at the end of the frame.

## `game_object`
The `Engine::GameObject` this component is attached to.

## `renderer?`
Defaults to `false`. Can be overridden to ensure updates take place during the render loop.

## `ui_renderer?`
Defaults to `false`. Can be overridden to ensure updates take place during the ui render loop.

## `set_game_object(game_object)`
Sets the `game_object`.

`game_object`: The new host `Engine::GameObject`.

## `destroyed?`
Checks if this component is destroyed and cannot be used.

## `start`
Empty by default. Override this to add behaviour when the object is added to the `Engine::GameObject`.

## `update(delta_time)`
Empty by default. Override this to add behaviour that occurs every frame.

`delta_time`: The duration in seconds since the last frame. Use this to make animations and motion frame rate independant. 

## `destroy`
Empty by default. Override this to add behaviour when the component is destroyed.

## `destroy!`
Mark the component for destruction at the end of this frame. When destroyed all the methods exept `destroyed?` are replaced with a method that raises an exception. This prevents accessing data or using the component in any way.

## `destroyed?`
Checks if this component has been destroyed.


***

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/component.rb