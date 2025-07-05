The new Context system is a two part system that goes hand-in-hand with the `ISceneManager` also available. It provides utilities for automating trivial events, such as UI interactions. Although a work-in-progress, there are features available with it ready to use.

As it is a rather streamlined process, there is a specific order to things to adhere to. To explain this best, we will break this page down into sections.

As always, the Core library of Twinspire is designed to be low-level, so don't expect any high-level concepts here.

----
## `UpdateContext` and `GraphicsContext`
The context system is broken up into `GraphicsContext` and `UpdateContext`. When using either `ISceneManager` or custom callbacks on the `Application.instance` object, both are constructed internally when calling `Application.instance.initContexts()`.

Typically, as found under [Managing Resources](https://github.com/twinspire/Core/wiki/Managing-Resources), we load in resources like so:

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
app.end = onEnd; // the end callback (takes both `GraphicsContext` and `UpdateContext`, in that order)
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
                app.init = onInit;
                app.update = onUpdate;
                app.render = onRender;
                app.end = onEnd;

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

Inside initialisation, our code changes from callbacks to setting the scene manager, like so:

```haxe
Application.noAssetLoading = true;
Application.create({ title: "Game Name", width: 1280, height: 720 }, () -> {
	Application.resources.loadFonts(["Font_*"]);
	Application.resources.loadImages(["TS_*"]);

	Application.resources.submitLoadRequest(() -> {
		var app = Application.instance;
                app.sceneManager = new SceneManager();

                app.initContexts();

                app.start();
	});
});
```

## Understanding the Loop
Twinspire provides us the tools through the context system to make real-time applications, but these tools are designed to be used in a specific order.

 1. During initialisation, we are given the `GraphicsContext` through which to build a stack of dimensions. These dimensions are stored in temporary memory at first, and moved into permanent memory at the end of the frame. So, the first frame will always be blank.
 2. Afterwards, the loop starts. During the loop, three callbacks are executed.
 3. The first is our `update` call, taking the `UpdateContext`. This context gives us the ability to check events and submit game events. **NOTE: We should never use this to change render states or update dimensions until after the current frame. We use `submitGameEvent` for this which we check later.**
 4. Next is the `render` call, taking the `GraphicsContext`. We will typically iterate over `dimensions`, retrieving our `queries` and determine what should be rendered. This is *purely* a render call. No business logic happens here and we do not recommend doing it here either.
 5. Finally, our `end` call is executed, taking both `UpdateContext` and `GraphicsContext`. Here, we iterate over `activities` from our `GraphicsContext` and do something with our dimensions. We can use `UpdateContext` to simulate events *one frame ahead* before the render state is changed. We will also do some general cleanup, such as clearing temporary variables we may have used before, and executing Game Events.

### Initialisation
When we initialise, we expect to have a window with a completed set of dimensions and their respective `RenderQuery`. Unlike a lot of frameworks/engines, we do not store callbacks for rendering or provide rendering facilities. Instead, we leave all the rendering up to you, so you must tell Twinspire what to store to determine what to render.

When we use either `addStatic`, `addUI` or `addSprite` from our `GraphicsContext`, there are two options for each:

 1. The first is the dimension that is the `x`, `y`, `width` and `height` of the thing to draw.
 2. The `Id` of the render type. `Id` is a new abstract type in Twinspire that provides unique identifiers. This can then be used in comparisons to determine what to draw.

For rendering, it is best to create a class with everything that needs rendering and their respective `Id` values.

```haxe
import twinspire.geom.Dim;

class RenderCalls {

    private static var buttonId:Id;

    public static function init() {
        buttonId = new Id();
    }

    public static function renderButton(dim:Dim) {
        // do something to render a button.
    }

}
```

Using the above example, we may use `addUI(new Dim(50, 50, 100, 30), buttonId)`.

Once we have initialised everything, call `GraphicsContext.end()` to store the temporary dimensions into permanent storage for immediate use. `init` is not called again during rendering.

### Update
Inside `UpdateContext`, we can call any number of the event handling process to check user interactions, where they might be and what element is most likely to be interacted with at the time.

Instead of performing logic here, we instead take advantage of Game Events, which are structures of data representing what to do at the end of a frame. When we perform any check, however, two things happen during the check.

For example, let's say we want to check if an index is hovered. The index is the position in dimensions we are checking.

```haxe
    public function update(ctx:UpdateContext):Void {
        ctx.begin();
        ctx.isMouseOver(0); // assume this is a reference to a rectangle
    }
```

When we perform a check like `isMouseOver()`, we check if the dimension was submitted with `addUI`, which would mean we can interact with it with our mouse. If successful, the function returns `true`, but we don't have to do anything if it does return true. Instead, we can wait until later as the other thing `isMouseOver` does, like most of our other event handling checks do, is create an `Activity`, which is submitted to the `GraphicsContext`.

Activities and Game Events are different things:

 1. Activities are generated from user input.
 2. Game Events are actions to execute, which can be submitted from our `update` or `end` call.

We would typically check activities and game events in our `end` call.

If we wanted to submit a game event from hovering a rectangle, there are a few standard game events. ID values can be gotten from the `GameEvent` class, and the function call is `submitGameEventById`. There is a function for `submitGameEventToTimeline`, but this is more complicated.

```haxe
public function update(ctx:UpdateContext):Void {
    ctx.begin();

    if (ctx.isMouseReleased(0)) {
        ctx.submitGameEventById(GameEvent.ExitApp);
    }

    ctx.end();
}
```

The above code tells us that when the user clicks the first index dimension on our stack, a game event is submitted requesting the closure of our game. We perform the check later and make the complete exit, assuming we are happy with this action.

There are more standard Game Events that have yet to be implemented. Documentation will follow.

### Render
Our `render` call should be very simple. We are iterating over our dimensions and then determining what to draw based on the queries. See the below example:

```haxe
import twinspire.render.GraphicsContext;
import twinspire.render.QueryType;

...

public function render(ctx:GraphicsContext):Void {
    ctx.begin();

    for (i in 0...ctx.dimensions.length) {
        var dim = ctx.getClientDimensionAtIndex(i);
        var query = ctx.queries[i];

        switch (query.type) {
            case QUERY_UI: {
                if (query.renderType == buttonId) {
                    renderButton(dim);
                }
            }
        }
    }
}
```

As you can tell, we are doing nothing special here. But what you may start to notice is this streamlined process allows us to make more sense of what's going on. Moreover, as we get to the next section, you will find how much more it makes sense to wait until the *end of the frame* to perform logic than it is to wait for the *beginning of the frame* and performing logic at event-handling stage.

In most recent updates, you can take advantage of the `Scene` class under `twinspire.scenes.Scene`, which can handle most of these callbacks, plus the `end` call we're about to talk about.

### End
The end is our logic centre. Most game engines or real-time applications will perform logic at event-handling stage rather than waiting. There are caveats to both, so let's see what they are first before we dig deep.

 1. If we perform logic at event-handling stage, we allow user input to have an immediate impact on rendering, but we often lose sight of simulations. We have to perform simulations at the backend of the previous frame, which means physics are being performed one frame before they are rendered. This is not ideal for games that rely heavily on physics. For example, the last frame shows our bullet has hit something but doesn't *show* the collision until the next frame.
 2. If we perform logic at the end of the frame, we are always simulating one frame ahead of what's being rendered. This provides greater accuracy and allows us to perform visual collisions on the frame it happens, rather than on the next frame. However, the caveat here is that user input must wait one frame before it has an impact. If you release a button, you don't stop moving the player until the next frame is rendered. This fraction of a second delay in user input, on the other hand, is less of an issue compared to the first, where visual impact is more susceptible to the human eye than the perception of user input delay.

Psychologically speaking, it makes more sense to choose option 2 over option 1 as this will *feel* better to most players and will be more natural to human perception.

```haxe
public function end(gtx:GraphicsContext, utx:UpdateContext):Void {
    for (i in 0...gtx.activities.length) {
        var activity = gtx.activities[i];
        // do something with the activity, including submitting more game events if required
    }

    utx.onEvent((e) -> {
        // do something with event
    });

    utx.end();
    gtx.end();

    // cleanup anything after this point.
}
```

The `end` call above is iterating over `activities`. Typically, it is better to store either a `DimIndex` or an integer variable of the dimension and track it through the application. This way, we can take advantage of calls such as `utx.hasActivity` taking an integer value to determine user input activity on a single dimension, rather than iterating through each which is slow on large amounts of data.

## Finally
We have discussed our new system in its entirety and offered what can be achieved with it. There are more specific ideas surrounding it which are documented in the API, so always check the function/field docs for additional information.