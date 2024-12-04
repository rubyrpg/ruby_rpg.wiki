# API
## `self.instance`
The camera that is currently used to render the scene.

## `self.instance=(new_instance)`
Updates the camera to change which camera is rendering the scene.

`new_instance`: The `Engine::OrthographicCamera` or `Engine::PerspectiveCamera` to be used as the new instance. This mehtod will be called when the camera is created so you don't need to call it yourself unless you want to.


***
https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/camera.rb