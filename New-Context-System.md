The new Context system is a two part system that goes hand-in-hand with the `ISceneManager` also available. It provides utilities for automating trivial events, such as UI interactions. Although a work-in-progress, there are features available with it ready to use.

As it is a rather streamlined process, there is a specific order to things to adhere to. To explain this best, we will break this page down into sections.

----
## `UpdateContext` and `GraphicsContext`
The context system is broken up into `GraphicsContext` and `UpdateContext`. When using either `ISceneManager` or custom callbacks on the `Application.instance` object, both are constructed internally when calling `Application.instance.initContexts()`.

Typically, as found under [Managing Resources](), we load in resources like so:

```haxe
Application.noAssetLoading = true;
Application.create({ title: "Game Name", width: 1280, height: 720 }, () -> {
	Application.resources.loadFonts(["Font_*"]);
	Application.resources.loadImages(["TS_*"]);

	Application.resources.submitLoadRequest(() -> {
		Game.init();

		System.notifyOnFrames(render);
	});
});
```

We would normally call `System.notifyOnFrames`, but the new context system requires us to let Twinspire manage the render loop for us. So, our initialisation code is different.

Depending on whether we use `ISceneManager` or custom callbacks, the code will be different.

### Custom Callbacks Method
Inside our `submitLoadRequest` complete callback, we will do the following:

```haxe
var app = Application.instance;
app.init = onInit; // initialise our game (takes a `GraphicsContext`)
app.update = onUpdate; // the update callback (takes an `UpdateContext`)
app.render = onRender; // the render callback (takes a `GraphicsContext`)
app.end = onEnd; // the end callback (takes both `UpdateContext` and `GraphicsContext`, in that order)
```

In both Custom Callbacks method or the `ISceneManager` method, we need to call the following:

```haxe
app.initContexts();

app.start();
```

Note that unlike previously, the `Animate` class is automatically initialised and runs. Delta time is also measured and given to us through our `update` callback, or `UpdateContext`.

Our complete init code looks like this:

```haxe
Application.noAssetLoading = true;
Application.create({ title: "Game Name", width: 1280, height: 720 }, () -> {
	Application.resources.loadFonts(["Font_*"]);
	Application.resources.loadImages(["TS_*"]);

	Application.resources.submitLoadRequest(() -> {
		var app = Application.instance;
                app.init = onInit; // initialise our game (takes a `GraphicsContext`)
                app.update = onUpdate; // the update callback (takes an `UpdateContext`)
                app.render = onRender; // the render callback (takes a `GraphicsContext`)
                app.end = onEnd; // the end callback (takes both `UpdateContext` and `GraphicsContext`, in that order)

                app.initContexts();

                app.start();
	});
});

```

### `ISceneManager` Method
To use `ISceneManager`, we need to create a class implementing this interface, such as the following:

```haxe
package;

import twinspire.render.UpdateContext;
import twinspire.render.GraphicsContext;
import twinspire.ISceneManager;

class SceneManager implements ISceneManager {

    public function new() {

    }

    public function init(ctx:GraphicsContext):Void {
        // initialise the scene manager, open the first scene on load
    }

    public function resize():Void {
        // called when Twinspire tells us the game window or client is resized.
    }

    public function changeScene(scene:Int):Void {
        // called when we process a change scene event (when available).
    }

    public function render(ctx:GraphicsContext):Void {
        // what gets rendered on screen.
    }

    public function update(ctx:UpdateContext):Void {
        // what we do when user input happens or background events are executed.
    }

    public function end(uctx:UpdateContext, gctx:GraphicsContext):Void {
        // ends the current frame.
    }

}
```