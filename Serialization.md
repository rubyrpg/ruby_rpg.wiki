# Serialization

Serialization lets you save and load game state - scenes, game objects, components, and their relationships. This is essential for:

- **Scene files**: Design levels in code, save as YAML, load at runtime
- **Save games**: Snapshot the entire game state
- **Editor workflows**: Modify scenes without recompiling

## How It Affects Your Code

To support serialization, the engine uses a different object creation pattern than typical Ruby.

### The Problem

Ruby's `initialize` runs when you call `.new()`. But when loading from a file, we need to:
1. Create the object
2. Set its attributes from the saved data
3. *Then* run setup logic

If setup logic is in `initialize`, it runs before we've loaded the attributes - breaking everything.

### The Solution

```
Normal Ruby                    Serializable Classes
────────────────               ────────────────────

MyClass.new(args)              MyClass.create(attrs)
    │                              │
    ▼                              ▼
initialize(args)               allocate (empty object)
    │                              │
    ▼                              ▼
 (ready)                       set attributes
                                   │
                                   ▼
                               awake()
                                   │
                                   ▼
                                (ready)
```

**Rules:**
- Use `.create()` instead of `.new()`
- Use `awake` instead of `initialize`
- Declare saved attributes with `serialize`

## Writing Serializable Classes

```ruby
class Inventory
  include Engine::Serializable

  serialize :slots, :max_size  # These get saved

  def awake
    @cached_weight = nil  # Internal state, not saved
  end

  def add_item(item)
    return false if slots.length >= max_size
    slots << item
    @cached_weight = nil
    true
  end
end

# Create an inventory
inventory = Inventory.create(slots: [], max_size: 20)
```

### What Gets Saved

Only attributes listed in `serialize` are persisted:

```ruby
serialize :health, :speed  # ✓ Saved to file
@internal_cache = []       # ✗ Not saved (set in awake)
```

### Inheritance

Subclasses inherit parent's serialized attributes:

```ruby
class Character < Engine::Component
  serialize :health
end

class Player < Character
  serialize :inventory  # Gets both :health and :inventory
end
```

## Saving and Loading

```ruby
# Save a game object (includes all components and children)
Engine::YamlPersistence.save(game_object, "scenes/level1.yaml")

# Save multiple root objects
Engine::YamlPersistence.save_all([player, enemies, world], "savegame.yaml")

# Load
loaded = Engine::YamlPersistence.load("scenes/level1.yaml")
```

## Object References

The system handles references between objects automatically:

```ruby
class Follower < Engine::Component
  serialize :target  # Can reference another GameObject
end

follower.target = some_other_game_object  # This just works
```

When saved, references become UUIDs. When loaded, they're resolved back to the actual objects.

## Common Mistakes

### Using initialize

```ruby
# ✗ WRONG - will raise an error
class BadComponent < Engine::Component
  def initialize(speed)
    @speed = speed
  end
end

# ✓ CORRECT
class GoodComponent < Engine::Component
  serialize :speed

  def awake
    @internal_state = []
  end
end
```

### Using .new()

```ruby
# ✗ WRONG - bypasses serialization setup
obj = MyComponent.new

# ✓ CORRECT
obj = MyComponent.create(speed: 10)
```

### Forgetting to declare attributes

```ruby
class Oops < Engine::Component
  serialize :health
  # Forgot to add :speed!

  def awake
    @speed = 10  # This won't be saved
  end
end
```

## Already Serializable

These engine classes already include Serializable:

- `Engine::GameObject` - use `.create()`
- `Engine::Component` (and all subclasses) - use `.create()`
- `Engine::Material` - use `.create()`
- `Engine::Shader` - use `.for()` (cached)
- `Engine::Font` - use `.for()` (cached)
- `Engine::Mesh` - use `.for()` (cached)
- `Engine::Texture` - use `.for()` (cached)
