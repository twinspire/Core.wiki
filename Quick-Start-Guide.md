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

```