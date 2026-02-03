> 💻 [View the complete code for this guide](https://github.com/rubyrpg/hello_ruby_rpg/tree/main/guides/02_your_first_component)

## 🎯 What we're building

In this guide we'll create a component that lets you spin a cube with your mouse. You'll learn:
- How components work
- How to lock the mouse cursor
- How to read mouse movement
- How to use `update` to run code every frame

By the end you'll have a cube you can spin by moving your mouse around.

## 📦 Setting up the scene

First, let's create a new file called `spinning_cube.rb` with a basic scene - a camera, a light, and a cube:

```ruby
require "ruby_rpg"

Engine.start do
  # Camera
  Engine::GameObject.create(
    name: "Camera",
    pos: Vector[0, 0, 0],
    components: [
      Engine::Components::PerspectiveCamera.create(fov: 45.0, aspect: 1920.0 / 1080.0, near: 0.1, far: 1000.0)
    ]
  )

  # Light
  Engine::GameObject.create(
    name: "Light",
    rotation: Vector[-45, 45, 0],
    components: [
      Engine::Components::DirectionLight.create(colour: Vector[1.4, 1.4, 1.2])
    ]
  )

  # Cube
  Engine::StandardObjects::Cube.create(pos: Vector[0, 0, -5])
end
```

Run it with `bundle exec ruby spinning_cube.rb` and you should see a white cube. Not very exciting yet - it just sits there. Let's fix that!

> 💡 If any of this is confusing, check out [Hello ruby_rpg](Guides-‐-Hello-ruby_rpg) first - it explains GameObjects, components, and the basics.

## 🔧 Creating a component

Components are Ruby classes that inherit from [`Engine::Component`](Core-‐-Component). Create a new file called `mouse_spinner.rb`:

```ruby
class MouseSpinner < Engine::Component
  def update(delta_time)
    delta = Engine::Input.mouse_delta
    game_object.rotation *= Engine::Quaternion.from_euler(Vector[delta[1], delta[0], 0])
  end
end
```

Let's break down what's happening:

- **`update(delta_time)`** - This method runs every frame. The engine calls it automatically.
- **[`Engine::Input.mouse_delta`](Core-‐-Input)** - A Vector containing how many pixels the mouse moved since the last frame `[x, y]`.
- **`game_object`** - The [GameObject](Core-‐-GameObject) this component is attached to. Every component has access to this.
- **`game_object.rotation`** - A [Quaternion](Core-‐-Quaternion) representing the object's rotation.
- **[`Quaternion.from_euler(Vector[x, y, z])`](Core-‐-Quaternion)** - Creates a rotation from angles in degrees around each axis.
- **`*=`** - Multiplying quaternions combines rotations.

> 💡 **What's a Quaternion?** It's a way to represent 3D rotations that avoids problems you'd get using simple angles (like "gimbal lock"). You don't need to understand the maths - just know that `Quaternion.from_euler(Vector[x, y, z])` converts familiar degree angles into a quaternion, and multiplying quaternions combines rotations together. See [Quaternion](Core-‐-Quaternion) for more.

We're mapping mouse X movement to Y rotation (spinning left/right) and mouse Y movement to X rotation (tilting up/down).

## 🔌 Attaching the component

Now let's use our MouseSpinner. Add the require at the top of `spinning_cube.rb`:

```ruby
require "ruby_rpg"
require_relative "mouse_spinner"
```

Then update the cube to include our component:

```ruby
Engine::StandardObjects::Cube.create(
  pos: Vector[0, 0, -5],
  components: [MouseSpinner.create]
)
```

Run it and try moving your mouse - the cube should spin! 🎉

## 🔒 Locking the cursor

You probably noticed a problem - when your mouse leaves the window, you can't spin anymore. For this kind of control, we want to lock the cursor to the center of the screen.

Update the component to lock the cursor when it starts:

```ruby
class MouseSpinner < Engine::Component
  def start
    Engine::Cursor.disable
  end

  def update(delta_time)
    delta = Engine::Input.mouse_delta
    game_object.rotation *= Engine::Quaternion.from_euler(Vector[delta[1], delta[0], 0])
  end
end
```

**`start`** runs once on the first frame the component is active - perfect for setup that needs the game running. **[`Engine::Cursor.disable`](Core-‐-Cursor)** locks the cursor to the center of the screen and hides it. `Engine::Input.mouse_delta` still works - it tells you how far the mouse *would* have moved.

Run it again - now you can spin forever without the cursor escaping! Press Escape to quit.

## ⚙️ Adding sensitivity

The spinning might feel too fast or too slow. Let's make it configurable:

```ruby
class MouseSpinner < Engine::Component
  serialize :sensitivity

  def start
    Engine::Cursor.disable
  end

  def update(delta_time)
    delta = Engine::Input.mouse_delta
    game_object.rotation *= Engine::Quaternion.from_euler(
      Vector[delta[1], delta[0], 0] * @sensitivity
    )
  end
end
```

**`serialize :sensitivity`** declares `sensitivity` as a configurable attribute. Components inherit from a base class that already includes the [serialization](Serialization) system, so you just need to declare which attributes to serialize.

Now update how you create the component:

```ruby
MouseSpinner.create(sensitivity: 0.5)
```

Try different values! `0.5` is slower, `2.0` is faster. Find what feels right to you.

## 🧠 The component lifecycle

See the full [Component](Core-‐-Component) docs for more details. We used two lifecycle methods in this guide:

| Method | When it runs |
|--------|--------------|
| `start` | Once, on the first frame the component is active |
| `update(delta_time)` | Every frame |

There are also:

| Method | When it runs |
|--------|--------------|
| `awake` | Once, when the component is first created |
| `destroy` | When the component or its GameObject is destroyed |

## ✅ What you learned

- [Components](Core-‐-Component) add behaviour to [GameObjects](Core-‐-GameObject)
- `start` runs once on the first frame - use it for setup like locking the cursor
- `update(delta_time)` runs every frame
- [`Engine::Cursor.disable`](Core-‐-Cursor) locks and hides the cursor
- [`Engine::Input.mouse_delta`](Core-‐-Input) gives you mouse movement even when the cursor is locked
- [Quaternions](Core-‐-Quaternion) represent rotations - multiply them to combine
- `serialize :attribute` makes component attributes configurable (see [Serialization](Serialization))
- Always use `.create()` instead of `.new()`

## 🚀 Next steps

Now that you can create interactive components, try:
- Adding keyboard controls to move the cube (see [Input](Core-‐-Input))
- Making a component that resets the rotation when you click
- Creating multiple cubes with different sensitivities
