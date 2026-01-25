# Engine::Camera

Singleton that holds a reference to the active camera component. The actual camera implementations are components:

- `Engine::Components::PerspectiveCamera` - Objects further away appear smaller
- `Engine::Components::OrthographicCamera` - No perspective distortion

## Usage

```ruby
Engine::GameObject.create(
  name: "Camera",
  pos: Vector[0, 0, 0],
  components: [
    Engine::Components::PerspectiveCamera.create(
      fov: 45.0,
      aspect: 1920.0 / 1080.0,
      near: 0.1,
      far: 1000.0
    )
  ]
)

# Get the current camera's GameObject position
Engine::Camera.instance.game_object.pos

# Get the view matrix for rendering calculations
Engine::Camera.instance.view_matrix
```

---

## Class Methods

### `self.instance` → PerspectiveCamera | OrthographicCamera

The camera component currently rendering the scene.

### `self.instance=(value)` → void

Sets which camera renders the scene. Called automatically when a camera component is created.

**Parameters:**
- `value` (PerspectiveCamera | OrthographicCamera) - The new active camera

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/camera.rb
