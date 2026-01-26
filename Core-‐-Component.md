# [Engine::Component](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/component.rb)

Base class for all game behaviour. Attach components to `Engine::GameObject` instances to define what they do. Subclass this for your own implementations.

Components are destroyed along with their host GameObject.

```ruby
class Spinner < Engine::Component
  serialize :speed  # declare serialized attributes

  def awake
    @total_rotation = 0
  end

  def update(delta_time)
    # Rotate the game object this component is attached to
    @total_rotation += speed * delta_time
    game_object.rotation = Quaternion.from_euler(Vector[0, @total_rotation, 0])

    # Move forward when space is held
    if Input.key?(Engine::Input::KEY_SPACE)
      direction = game_object.local_to_world_direction(Vector[0, 0, -1])
      game_object.pos += direction * delta_time * 5
    end
  end
end

# Usage:
Engine::GameObject.create(
  name: "Spinning Cube",
  components: [Spinner.create(speed: 45)]  # 45 degrees per second
)
```

---

## Serialization

Component is serializable. **Never use `initialize`** - serialization bypasses it. Use `.create()` and `awake()`.

Subclasses declare their own serialized attributes using `serialize`:

```ruby
serialize :speed, :health, :damage  # these become .create() parameters
```

---

## Class Methods

### `self.destroyed_components` → Array

Components scheduled for deletion at end of frame.

---

## Instance Methods - References

### `game_object` → GameObject

The `Engine::GameObject` this component is attached to.

### `set_game_object(game_object)` → void

Called internally when attaching a component to a GameObject. You typically don't need to call this directly.

**Parameters:**
- `game_object` (GameObject) - The new host object

---

## Instance Methods - Rendering Flags

### `renderer?` → Boolean

Override to return `true` if this component renders during the main render loop. Default: `false`

### `ui_renderer?` → Boolean

Override to return `true` if this component renders during the UI render loop. Default: `false`

---

## Instance Methods - Lifecycle Hooks

### `awake` → void

Called after creation. **Use this instead of `initialize`** for internal state setup.

### `start` → void

Called when attached to a GameObject. Runs after `awake`.

### `update(delta_time)` → void

Called every frame.

**Parameters:**
- `delta_time` (Float) - Seconds since last frame. Use for frame-rate independent motion.

### `destroy` → void

Called when the component is being destroyed. Override for cleanup.

---

## Instance Methods - Destruction

### `destroy!` → void

Marks for destruction at end of frame. After destruction, all methods except `destroyed?` raise exceptions.

### `destroyed?` → Boolean

Returns `true` if component has been destroyed.
