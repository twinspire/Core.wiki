This Quick Start is designed to help you quickly get started with Twinspire Core, going over some of the basic concepts and understand how to use it for your applications. It is primarily focused on 2D applications.

## Installation
You will require `Git` to install Twinspire on your computer. It is recommended to use it in conjunction with Haxelib for easier updating:

    haxelib git twinspire-core https://github.com/twinspire/Core.git

Alternatively, you can use `git clone` but you will have to setup a `haxelib dev` environment yourself.

You can now use the recently added Twinspire Core CLI tool to create new projects and setup a quick example:

    haxelib run twinspire-core create "My Project"

Use the CLI `help` command for more information, or omit the `create` command for CLI documentation.

## Understanding the Code
If using the defaults, your main focus will be on the `SceneManager` class generated.

```haxe
package;

import twinspire.render.GraphicsContext;
import twinspire.render.UpdateContext;
import twinspire.ISceneManager;

class SceneManager implements ISceneManager {
    
    public function new() {

    }

    public function resize() {

    }
    
    public function init(gtx:GraphicsContext) {

    }

    public function update(utx:UpdateContext) {

    }
    
    public function render(gtx:GraphicsContext) {

    }
    
    public function end(gtx:GraphicsContext, utx:UpdateContext) {

    }
}
```

There are a number of functions here that follow the "order of operations" necessary for running an application. You can read more about this [here](https://github.com/twinspire/Core/wiki/New-Context-System), which also discusses in detail how to use each context.

## Creating Scenes
By far the fastest way to start rendering things is to take advantage of the `Scene` class. The `Scene` class renders and updates things all in one go, with no limitations. For simple scenes, this approach is fine and useful for getting started with Twinspire and learning the ropes. However, in the long term, you will likely want more control over scene management. Therefore, it is arguably better to avoid the `Scene` class for complex scenes or large game worlds that involve large amounts of data that you need to manage more carefully.

However, if you're just getting started, continue reading and let's delve into how to use a `Scene` and manage them.

First, you will want to create a class that inherits the `Scene` class. Let's call this scene `MainMenu`.

```haxe
package scenes;

import twinspire.render.UpdateContext;
import twinspire.scenes.SceneObject;
import twinspire.render.GraphicsContext;
import twinspire.scenes.Scene;

class MainMenu extends Scene {
    
    public function new() {
        super();

    }

    public override function init(gtx:GraphicsContext, objects:Array<SceneObject>) {

    }

    public override function end(gtx:GraphicsContext, utx:UpdateContext) {
        
    }

}
```

This class can now be used in our `SceneManager` class, but we will need to modify our `SceneManager` code to have an array of scenes that we can swap between. To make things simple, I'm just going to paste some code to show the final result and explain things later.

```haxe
package;

import scenes.MainMenu;
import twinspire.scenes.Scene;
import twinspire.render.GraphicsContext;
import twinspire.render.UpdateContext;
import twinspire.ISceneManager;

class SceneManager implements ISceneManager {

    private var scenes:Array<Scene>;
    private var currentScene:Int;
    
    public function new() {
        scenes = [];
    }

    public function resize() {

    }
    
    public function init(gtx:GraphicsContext) {
        var mainMenu = new MainMenu();
        mainMenu.init(gtx, []);
        currentScene = scenes.push(mainMenu) - 1;


    }

    public function update(utx:UpdateContext) {
        utx.begin();

        scenes[currentScene].update(utx);
    }
    
    public function render(gtx:GraphicsContext) {
        gtx.begin();

        scenes[currentScene].render(gtx);
    }
    
    public function end(gtx:GraphicsContext, utx:UpdateContext) {
        scenes[currentScene].end(gtx, utx);

        utx.end();
        gtx.end();
    }
}
```

As you can see, we now use two new variables:

 * `scenes` is our array of `twinspire.scenes.Scene` that we use to manage our scenes.
 * `currentScene` is an integer that tells us which scene we want to view. We set this to `0` for the MainMenu.

If we run this, we still remain on a blank screen because nothing is being rendered. Let's fix that.

## Initialising Dimensions and Managing Scene Objects
We typically create dimensions, or `twinspire.geom.Dim` and add them to the `GraphicsContext` global instance. This is passed in and out of functions throughout the lifespan of our application that we use to actively monitor and render with. We call this the "Dimension Stack", as it is a linear array of dimensions. Much like how we explain in the New Context System how we add dimensions, we can manage where these dimensions go a little easier by taking advantage of the `twinspire.Dimensions` class. For more detail on how to use this, consider reading about the [Dimensions API](https://github.com/twinspire/Core/wiki/Using-the-New-Dimensions-API).

One thing that hasn't been discussed yet is `SceneObject`s, and most importantly, `DimIndex`.

The `SceneObject` class is designed to be derived to allow extending the data available to it. It's meant to serve as the underlying data representing render states to make it easier to manage it as a collective. You're likely mostly used to using `addStatic`, `addUI` and `addSprite` for a lot of dimensions. All these functions return a `DimIndex` which is stored in the `SceneObject` class.

To see this in practice, let's consider a basic example deriving from `SceneObject`.

```haxe

```