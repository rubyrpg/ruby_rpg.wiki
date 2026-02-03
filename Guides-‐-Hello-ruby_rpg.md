> 💻 [View the complete code for this guide](https://github.com/rubyrpg/hello_ruby_rpg/tree/main/guides/01_hello_ruby_rpg)

## 📁 Setting up your project

```bash
mkdir hello_ruby_rpg && cd hello_ruby_rpg
bundle init
bundle add ruby_rpg
touch hello_ruby_rpg.rb
```

See [Installation](Installation) if you run into issues.

## 🚀 Starting the engine

Paste this into your `hello_ruby_rpg.rb` file. It starts the engine and creates a camera on the first frame:

```ruby
require "ruby_rpg"

Engine.start do
  Engine::GameObject.create(
    name: "Camera",
    pos: Vector[0, 0, 0],
    rotation: Vector[0, 0, 0],
    components: [
      Engine::Components::PerspectiveCamera.create(fov: 45.0, aspect: 1920.0 / 1080.0, near: 0.1, far: 1000.0)
    ])
end
```

This opens a window with the engine running inside. The block runs during the first frame, letting us set up our game. We've added a camera - it's required for the engine to run.

Run it now! Type `bundle exec ruby hello_ruby_rpg.rb`. You should see the sky 🌅 - there's nothing in the scene yet, but we're up and running! Press Escape to quit.

> 💡 We use `.create()` instead of `.new()` because ruby_rpg uses a [serialization](Serialization) system that requires factory methods.

## 🧱 How games are built

Now we've got something running, let's cover some theory.

**GameObjects** are the building blocks. Each one has a `pos`, `rotation` and `scale` - so it exists somewhere in your world. They can have `children` too - move the parent and the children follow.

**Components** add behaviour to GameObjects. The engine provides components like `MeshRenderer` (makes things visible) and `PerspectiveCamera` (what we just added). You can write your own too - like a spaceship thruster that listens to keyboard input. 🚀

That's it! A camera is just a GameObject with a camera component. Everything follows this pattern.

## 💡 Shedding some light

Next we'll add a light so we can see our 3D objects:
```ruby
Engine::GameObject.create(
  name: "Direction Light",
  rotation: Vector[-60, 180, 30],
  components: [
    Engine::Components::DirectionLight.create(
      colour: Vector[1.4, 1.4, 1.2],
    )
  ])
```

A directional light works like the sun ☀️ - light comes from the same direction everywhere in the scene.


## 🎬 Adding something to look at

Now let's add something we can actually see. The engine comes with some built-in shapes:

```ruby
Engine::StandardObjects::Sphere.create(pos: Vector[0, 0, -10])
```

This creates a sphere 10 units in front of the camera (negative Z is forward).

Run the game again and you should see a white sphere! 🎉

![hello_ruby_rpg screenshot](hello_ruby_rpg_screenshot.png)
