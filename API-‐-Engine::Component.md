# Engine::Component

Base class for all game behaviour. Attach components to `Engine::GameObject` instances to define what they do. Subclass this for your own implementations.

Components are destroyed along with their host GameObject.

## Serialization Pattern

**Never use `initialize`** - serialization bypasses it. Use `.create()` and `awake()`:

```ruby
class MyComponent < Engine::Component
  include Serializable
  serialize :speed, :health  # declare serialized attributes

  def awake
    @internal_cache = []  # initialize internal state here
  end

  def update(delta_time)
    # game logic
  end
end

# Usage:
MyComponent.create(speed: 10, health: 100)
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

---

https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/component.rb
