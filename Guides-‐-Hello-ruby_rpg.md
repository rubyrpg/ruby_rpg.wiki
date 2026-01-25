This page is a guide to get you up off the ground. We'll build a basic game from scratch to get a window open and a simple object to show up. You'll learn the basics of how to make game objects and add components, what a camera is and how to setup lights in your scene. 

You can see all the code at the [hello_ruby_rpg](https://github.com/rubyrpg/hello_ruby_rpg) page.


## Setting up your project

First things first, we'll start a new project. Go to some appropriate directory on your computer where you keep your projects (I use ¬/dev) and make a new folder. In a terminal run `mkdir hello_ruby_rpg && cd hello_ruby_rpg`. If you intend to use git, `git init` now.

Now we've got a directory setup we can add `ruby_rpg` as a dependency. As usual with a new ruby project we'll run `bundle init` to add a `Gemfile` into the project. You can now either add `gem "ruby_rpg"` to the Gemfile or use the `bundle add ruby_rpg` command. 

Run `bundle install` to make sure ruby_rpg gets downloaded and installed correctly on your machine, if not feel free to get in touch.

You'll also need to add your main ruby file. This file will be what we run when we run our game. We'll name it after our project. Running `touch hello_ruby_rpg.rb` will create it, or use your text editor of choice to create it.

That should be most of the boring setup out of the way, we can start to write some code!

## Starting the engine

In our `hello_ruby_rpg.rb` file, we'll add a `require "ruby_rpg"` to the top of the file. This will load the engine ready for us to start using it.

In order to open a window we'll need to tell the engine to start.
```
Engine.start(base_dir: File.dirname(__FILE__)) do
end
```

This tells the engine to open a window with the engine running inside. The `base_dir` parameter is to make it easier to load all of our components automatically. In the block we pass, we can run some code that will be executed during the first frame of the game, letting us setup everything we need for our specific game.

Now we should be at a point where we can run the code! Fair warning, it's going to just be an infinite black abyss, but at least it's running! Pressing esc will quit the program. Type `bundle exec ruby hello_ruby_rpg.rb` to run the file in the context of the installed packages. 


## How games are built

Before we get any further we'll need to cover some theory. In our games everything is made of `Engine::GameObject`s. These are a bit like our idea of an object in the real world, they have a positoin (`pos`), `rotation` and `scale`. This way they are at a location in our game world, facing in a direction and with some idea of size. They also have `children` (and conversely a `parent` too). As you move a game object around, the children follow along, as you rotate the object the children will move relative to the parent and similary as you scale the parent, all the children grow and shift in the way you would expect. This is really helpful when we need a whole chain of objects to make up some complex feature of our game, like a car. As the car moves, you don't want the driver to be left behind!

Game objects also have `components`, these are scripts that inherit from `Engine::Component` that hold the behaviour of the object. A component could be something provided by the engine like a `MeshRenderer` so we can see the object or something you write yourself, like the thruster of a space ship that listens to the keyboard and moves the game object around.

## Adding the camera

With that theory out of the way let's start by adding a camera to the scene. In our first frame block add:
```
Engine::GameObject.create(
  name: "Camera",
  pos: Vector[0, 0, 0],
  rotation: Vector[0, 0, 0],
  components: [
    Engine::Components::PerspectiveCamera.create(fov: 45.0, aspect: 1920.0 / 1080.0, near: 0.1, far: 1000.0)
  ])
```

This snippet creates a brand new game object named "Camera", places it at the center of our game universe `(0, 0, 0)` and uses the default rotation of `(0, 0, 0)`. The `components` array contains only one component, the `Engine::Components::PerspectiveCamera`.

Note: We use `.create()` instead of `.new()` because ruby_rpg uses a serialization system that requires factory methods. 

A camera allows us to observe the scene from a specific location. `ruby_rpg` provides both a perspective and orthographic camera, in this case we pick the perspective camera as objects rendered further away from this kind of camera appear smaller on the screen. 

## Shedding some light

Next up we'll need to add some light to the scene. Not all renderers need light as their particular rendering code doesn't take lighting information into account, for example UI won't care about the lighting level. For this scene however we'll use the standard shader which does care. Add a light:
```
Engine::GameObject.create(
  name: "Direction Light",
  rotation: Vector[-60, 180, 30],
  components: [
    Engine::Components::DirectionLight.create(
      colour: Vector[1.4, 1.4, 1.2],
    )
  ])
```

The directional light component acts a bit like the sun, no matter where you are in the scene light will be shed in the same direction. This is very different to the other kind of light known as a point light where light comes from a point and shines away from it in all directions. We specify a colour, usually each channel is from 0-1 but you can make it as bright as you choose.


## Importing a mesh

As this is going to be a 3D game, we'll add a mesh to the assets we can use. Create an `assets` folder. Download the sphere.obj file from the [hello_ruby_rpg repo](https://github.com/rubyrpg/hello_ruby_rpg/blob/master/assets/sphere.obj) and place it in the assets folder. Run `bundle exec import .` to run the ruby_rpg importer. 

The importer iterates through all the assets in your project the require a special import and processes them into a format that the rendering system can efficiently use. As this import can be intensive and require other 3rd party tools that we don't want to include in the final build, we run this every time we change an asset so we don't need to do it at runtime. 

You might notice a new _imported folder. This contains a mirror of our project that contains all the processed assets, ready to be loaded when the game runs.


## Creating a material

Materials are used to hold information used during the rendering of a mesh. Start by pasting the following code:
```
  material = Engine::Material.new(Engine::Shader.default)
  material.set_texture("image", Engine::Texture.for(ASSETS_DIR + "/chessboard.png").texture)
  material.set_texture("normalMap", Engine::Texture.for(ASSETS_DIR + "/brick_normal.png").texture)
  material.set_float("diffuseStrength", 0.5)
  material.set_float("specularStrength", 0.7)
  material.set_float("specularPower", 32.0)
  material.set_vec3("ambientLight", Vector[0.1, 0.1, 0.1])
```

This might seem a bit daunting at first but we'll go through it one step at a time. Don't be afraid to come back and re-read this again later.

The core of a material is the shader. This is a special program written in a language called GLSL, it tells the graphics card how to work out what colour a pixel should be when drawn to the screen. These shaders can be somewhat complex to write so ruby_rpg comes with a few different options to get you off the ground that should cover most cases you'll find to start with. Shaders come in two parts, the fragment and the vertex shader, the fragment shader is run for every vertex (corner) of your mesh, OpenGL then interpolates the results of this shader across the triangle in question and runs the fragment shader over every pixel using these outputs as the inputs to the fragment shader. The fragment shader should then output what colour should be drawn.

In the above snippet we also provide various pieces of information to the material. These are called "uniforms" and are a bit like parameters to the shader, you can change them every frame to do interesting things. 

You'll notice we reference 2 textures that have not yet been added to the project, download the [brick_normal](https://github.com/rubyrpg/hello_ruby_rpg/blob/master/assets/brick_normal.png) and [chessboard](https://github.com/rubyrpg/hello_ruby_rpg/blob/master/assets/chessboard.png) pngs and put them in your assets directory. There's no need to run the importer for textures like this.


## Rendering the model

Now we've got everything ready we're finally ready to create a game object that we can actually see. Add this code:
```
Engine::GameObject.create(
  name: "Sphere",
  pos: Vector[0, 0, -20],
  rotation: Vector[0, 0, 0],
  scale: Vector[1, 1, 1],
  components: [
    Engine::Components::MeshRenderer.create(
      mesh: Engine::Mesh.for("assets/sphere"),
      material: material
    ),
  ]
)
```

This creates our new game object and places it at (0, 0, -20), note that it needs to be in the -ve z side of the scene as this is the direction the camera is looking in.

We've added an `Engine::Components::MeshRenderer` and loaded our mesh and use our material to draw it.

Run the game (`bundle exec ruby hellp_ruby_rpg.rb`) and you should see something liek this:
![Screenshot 2024-10-28 at 14 30 40](https://github.com/user-attachments/assets/c4f99a40-a78f-4b84-98a4-a6691c0f25b7)
