This page is a guide to get you up off the ground. We'll build a basic game from scratch to get a window open and a simple object to show up. You'll learn the basics of how to make game objects and add components, what a camera is and how to setup lights in your scene. 

You can see all the code at the [hello_ruby_rpg](https://github.com/rubyrpg/hello_ruby_rpg) page.


## Setting up your project

First things first, we'll start a new project. Go to some appropriate directory on your computer where you keep your projects (I use ¬/dev) and make a new folder. In a terminal run `mkdir hello_ruby_rpg && cd hello_ruby_rpg`. If you intend to use git, `git init` now.

Now we've got a directory setup we can add `ruby_rpg` as a dependency. As usual with a new ruby project we'll run `bundle init` to add a `Gemfile` into the project. You can now either add `gem "ruby_rpg", "0.0.2"` to the Gemfile or use the `bundle add ruby_rpg` command. 

Run `bundle install` to make sure ruby_rpg gets downloaded and installed correctly on your machine, if not feel free to get in touch.

You'll also need to add your main ruby file. This file will be what we run when we run our game. We'll name it after our project. Running `touch hello_ruby_rpg.rb` will create it, or use your text editor of choice to create it.

That should be most of the boring setup out of the way, we can start to write some code!

## Starting the engine
