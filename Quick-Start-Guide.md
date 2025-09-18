# Notice
This Quick Start guide is being re-written and there may be gaps while this is being completed.

# Quick Start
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

    public function resize(gtx:GraphicsContext) {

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

## Pre-launch Configuration
There are some options you can set before launching the application, before calling `Application.create` in your `Main.hx` file.

```
Application.setFrameRate(60, true)
```

This will set the frame rate to a target frame rate. On HTML5 target, we use our own custom rendering pipeline to ensure this can be performed, as kha does not have a solution to this. On native targets, we use Kha's native render pipeline and keep frame rate limited based on the kha's frame buffer `frequency`.

## Initialisation
Inside the `init` command, create dimensions using any one of the below functions:

```haxe
gtx.addEmpty(); // create a dimension that's considered empty. Doesn't produce activities or queries. Designed for quick referencing.
gtx.addStatic(); // create a dimension that is not affected by user input or simulations
gtx.addUI(); // create a dimension acting as a UI element
gtx.addSprite(); // create a dimension that can be simulated
```

Dimensions can be created using `twinspire.geom.Dim`. The first argument is the initial state of this dimension, and Twinspire will own this copy. Functions will return a `DimIndex` which you use to refer to one or more dimensions.

In addition, use an `twinspire.Id` value for the second argument. This acts as your unique identifier representing what is rendered. You can use `Id.None` if you're rendering is considered complex and requires multiple dimensions inside one.

`linkTo` argument refers to the "parent" dimension. This can be useful for dragging items simultaneously.

To assist in creating Dimensions, refer to the `Dimensions` API.

### Groups of Dimensions
Groups of dimensions can be collected by wrapping `add` calls between `beginGroup()` and `endGroup()`.

`endGroup()` returns an integer index of the group recently created, unless an index is specified for `beginGroup`, in which case the index passed here is returned.

Create a `DimIndex` of `Group(endGroup())` for convenience and to use group-related dimensions functions.

Since most of `GraphicsContext` and `UpdateContext` uses `DimIndex`, both individual and groups of dimensions are handled accordingly.

### `IdAssoc`
When creating Id values, it is advised to use `twinspire.Application.createId()` function. Pass `true` to ensure `IdAssoc` values are created.

`IdAssoc` is a helper that maps callbacks for `init`, `update`, `render` and `end` functions for visual objects. You can use this manually if you're feeling adventurous, or use the `Scene` class to manage this for you.

`IdAssoc` values can be automatically filled in when using the CLI:

```
haxelib run twinspire-core add Button
```

This can create the boilerplate callback functions for a class named `Button` and generate an `IdEntries` class in which you call `init` once at launch.

### Resources
At initialisation, you will likely use resources. Typically, you will want to load initial resources. To do this, use `Application.resources` to access the global resource manager.

Load functions find resources by exact name or wildcard (`*`).

```haxe
Application.resources.loadFonts([ "Font_*" ]);
Application.resources.loadImages([ "UI_*" ]);
Application.resources.loadMusic([ "Music_Title" ]);
```

Loading resources simply finds them. To actually load into memory, use `Application.resources.submitLoadRequest()`. This takes a `complete` and optional `progress` callback.

Sometimes, you may want to load in groups, for that you can use:

```haxe
Application.resources.loadGroup({
  fonts: [ "Font_*" ],
  images: [ "UI_*" ],
  music: [ "Music_Title" ]
});
```

All names are resources Kha understands.

To use resources, use:

```haxe
Application.resources.getImage("UI_MenuBackground");
```

Unload resources using:

```haxe
Application.resources.clearImage("UI_MenuBackground");
```

For more information on resources, go to [Resource Management](https://github.com/twinspire/Core/wiki/Managing-Resources).

### Dimensions API
There have been multiple iterations of the Dimensions API, mostly revolving around the best way to organise dimensions and give the user back pre-calculated regions on the screen. The iterations have involved various back and forth, and as a result, most documentation in this WIKI is out-of-date.

Please consider the following guide the most up-to-date version of the Dimensions API.

For creating and managing a `twinspire.geom.Dim`, using the Dimensions API for user interfaces is the most ideal method. Creating dimensions can come in any one of the following functions:

```haxe
createFromDim
centreScreenFromSize
centreScreenY
centreScreenX
createDimAlignScreen
createFromOffset
dimGridEquals
dimGridFloats
dimGrid
dimFixedFlow
dimVariableFlow
dimOffsetX
dimOffsetY
```

All these functions accept logic that calculates where dimensions go. These have an extra parameter at the end of each function known as `addLogic`. This parameter defines how the resulting dimension should be added to the Dimension Stack in `GraphicsContext`. Using the same patterns as the `add*` in `GraphicsContext` functions, use either `Empty()`, `Ui()`, `Static()` or `Sprite()`.

All these functions return a `DimResult`:

```haxe
typedef DimResult = {
    var ?index:DimIndex;
    var ?dim:Dim;
}
```
The `index` is the resulting `DimIndex` after the dimension is added to the `GraphicsContext` (done automatically for you) and the `dim` value is the *initial* pre-calculated dimension.

If using the `resize()` callback or function from `ISceneManager`, you can re-position dimensions by calling `gtx.recalculateDimensions();` which will call any assigned callbacks to `useDimension`. Importantly, the `gtx.useDimension` call, taking the subject `DimIndex`, followed by a callback function receiving a `DimIndex` parameter, will execute any time `gtx.recalculateDimensions()` is called. This takes care of your dimension re-assignments so that your UI stays at their relative positions.

If you need precise positioning/sizing, prefer using raw `twinspire.geom.Dim` and manage it manually with the `GraphicsContext`.

You can change ordering or visibility of dimensions before calling any of the above functions, using the following:

```haxe
advanceOrder() / reduceOrder()
beginInvisibility() / endInvisibility()
```

For manipulating dimensions such as by aligning to other dimensions, consider the functions prefixed with `dim`. You can scale, grow, shrink and copy dimensions at will using these functions.

Moreover, you may want to organise dimensions in a "hierarchical" state. However, neither `Dimensions` nor `GraphicsContext` has hierarchies, and manages everything in a linear pattern. You can mimic a hierarchy by referencing other dimensions created from the functions above.

In more complex scenarios, you may want to create grids or flows.

In the case of grids, you have three options: `dimGridEquals`, `dimGridFloats` and `dimGrid`.

`dimGridEquals` simply takes a number of columns and rows as integer values and will calculate the widths and heights of each according to the size of the grid. Equally, `dimGridFloats` does the same, but as percentages.

In `dimGrid`, this mixes the logic of both worlds. In this case, you provide a `DimCellSize` taking a `value` and a `sizing` parameter defining how the value should be interpreted. `sizing` can be either `DIM_SIZING_PERCENT` or `DIM_SIZING_PIXELS`, measuring to percentage or raw pixels accordingly.

You can use `dimMultiCellSize` to create `DimCellSize` of the same value multiple times for convenience.

Flows are a little more complex. There are two options:

 * `dimFixedFlow` - A flow type that allows generating a series of dimensions in a given direction at a specific size.
 * `dimVariableFlow` - A flow type that generates dimensions in a given direction where each dimension has different sizes.

For `dimFixedFlow`, simply call `getNewDim` to obtain a new dimension for the next item in the flow.
For `dimVariableFlow`, you must call `dimVariableSetNextDim` to set the size of the current item (you define this) in order to get a new dimension in the flow.

In both cases, the flow does not care how long it goes on for. There is no wrapping or clipping as such, but extra functions may arrive for better convenience later.

Always call `endFlow` once you're finished, this will give back an `Array<DimIndex>` for all dimensions created using each flow.

There are no guards for protecting against switching between different types of flows. You need to make sure you know what you're doing when using the flow system.

### Templates
A recent addition to Twinspire is the `Template` class. Unlike `haxe.Template` which is for parsing and executing template text (for things like HTML), the `twinspire.Template` class is designed to aid in re-organising dimensions when they change.

To make best use of the `Dimensions` API, it's best to use it in conjunction with the `Template` class.

To use a Template, create one as a variable somewhere in your code. Your `Template` instance can act as a scene of sorts for user interfaces. Unlike the `Scene` class, `Template` is specifically designed to alter dimensions automatically based on their original values, using relative coordinates.

Usage:

```haxe
// Initialise a Template and assign to a function.

var myTemplate:Template = new Template();
myTemplate.addOrUpdateDim("main", mainTemplateBuild);

// ... some code ...

function mainTemplateBuild(builder:DimBuilder) {
   // add dimensions here
}
```

This will assign a callback function to the `Template` which establishes how dimensions are added and stored. The results of these dimensions can be stored locally as `DimResult`, while the actual dimension data is referenced within the `DimBuilder`. This is done so next time we call `addOrUpdateDim` on screen resize, for example, all dimensions added in this context gets updated.

For best practice, consider each callback a different layout within the scene. This means you can control each layout according to your needs, instead of updating all in one go. By layout, we mean a container containing all the dimensions of a given group.

For using the `DimBuilder`, consider the following example:

```haxe
function mainTemplateBuild(builder:DimBuilder) {
   mainMenuWrapper = Dimensions.createFromDim(Application.getScreenDim(), Ui());
   builder.add(mainMenuWrapper); // add a menu that uses the full width and height of the screen
}
```

Then, to use this for rendering:

```haxe
gtx.fillRect(mainMenuWrapper.index);
```

All dimensions are laid out and managed in the `DimBuilder` through the callback. Any time they change, your render state changes accordingly.

There is also a work-in-progress `UIBuilder` and `UITemplate` under `twinspire.ui` package, designed to build `SceneObject` instances from its own `DimBuilder`. In this case, when calling something like `builder.button("Click Me!");`, use the `Button` type return value, like so:

```haxe
// local variable
var btnClickMe:twinspire.ui.widgets.Button;

// callback function
function uiTemplateBuild(builder:UIBuilder) {
   builder.setFont(myFont);
   builder.setFontSize(18);
   btnClickMe = builder.button("Click Me!");
}
```

It follows the same principles as `DimBuilder`, so call `addOrUpdateDim` to update dimensions when you need to. There are additional functions inside the template you need to use in their respective places:

```haxe
// in `update` function
uiTemplate.updateUI(utx);

// in `render` function
uiTemplate.renderUI(gtx);

// in `end` function
uiTemplate.endUI(gtx, utx);
```

To control what's rendered, you can access `UITemplate` static fields for `Id` values for each widget. In `twinspire.IdAssoc`, use the following to override render functions:

```haxe
IdAssoc.assoc[UITemplate.buttonId].render = myCustomButtonRenderer;

// somewhere else
public static function myCustomButtonRenderer(gtx:GraphicsContext, obj:SceneObject) {
  var casted = cast(obj, Button); // make sure to cast to the target type

  // your custom render code here
}
```

## Rendering
In Twinspire, rendering is completely done through `GraphicsContext`. It has wrapper functions equivalent in name to traditional kha render functions, such as `drawRect` and `fillCircle`, and also adds additional render functions for convenience.

The difference between kha and Twinspire is Twinspire owns and manages Dimensions, while you own the references. In this case, this means instead of passing in raw `twinspire.geom.Dim` values to render something on-screen, you use a `DimIndex` value instead.

```haxe
gtx.drawImage(imageIndex, myImage);
```

This makes managing dimensions far easier and requires less boilerplate.

Manipulating dimensions in the `GraphicsContext` class is easy:

```haxe
gtx.overrideDimension(imageIndex, new Dim(50, 50, 75, 75));
```

Or:

```haxe
imageIndex = gtx.setOrReinitDim(imageIndex, new Dim(50, 50, 75, 75), Static());
```

The difference is that `overrideDimension` requires the index to already exist, while `setOrReinitDim` will take the existing supplied `DimIndex` or create a new one if it's null. Prefer `setOrReinitDim` for better initialisation and updating.

For changing dimensions without requiring raw re-writes, it is better to use other utilities in `GraphicsContext`.

### Changing Dimensions
There are multiple ways to change dimensions, which includes some advanced positioning manipulation.

A simple move can be done per frame. Here is an example:

```haxe
// sprite variable
var mySprite:DimIndex;

// inside `end` function
gtx.moveDimIndexTowards(mySprite, new FastVector2(100, 50), 1);
```

This will move a sprite (assuming it's start position is `(50, 50)`) towards `(100, 50)` at `1` pixel per frame. The reason to apply this in `end` function is because we consider this our logic centre and allows us to perform calculation before the next frame.

In this case, we could stop a sprite from moving if it is about to collide with another.

Other move functions include:

```haxe
gtx.moveDimIndexTowardsArch(mySprite, new FastVector2(100, 50), 1, 20);
```

Where `20` in this case is a radius as it moves towards it's target.

```haxe
moveDimIndexTowardsBezier(mySprite, new FastVector2(100, 50), 1, new FastVector2(80, 75));
```

Where `new FastVector2(80, 75)` is the control point determining how the curve should be translated.

Other utility functions include:

```haxe
gtx.advanceOrderOf(mySprite, 3);
```

The `order` value of `mySprite`'s underlying `Dim` is advanced by `3`. Can be a negative number to reduce.

```haxe
gtx.makeInvisible(mySprite);
gtx.makeVisible(mySprite);
```

The `visible` value of `mySprite` is changed to either `false` or `true`, respectively.

All these functions can manipulate arrays of `DimIndex` using their `Collection` suffix, respectively.

# Old Guides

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
        // take advantage of the twinspire.Dimensions class for creating layouts for your dimensions.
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
package widgets;

import kha.Color;
import twinspire.render.UpdateContext;
import twinspire.render.GraphicsContext;
import twinspire.scenes.SceneObject;
using twinspire.extensions.Graphics2;

class Button extends SceneObject {

    private var mouseDown:Bool;
    private var mouseOver:Bool;

    public var text:String;
    public var fontSize:Int;

    public function new() {
        super();

        text = "Click Me!";
        fontSize = 24;
    }

    public static function init(gtx:GraphicsContext, obj:SceneObject):SceneObject {
        var button = cast(obj, Button);
        button.index = gtx.addUI(button.targetContainer, button.type);

        return button;
    }

    public static function update(utx:UpdateContext, obj:SceneObject):Void {
        var casted = cast(obj, Button);

        casted.mouseDown = utx.isMouseDown(obj.index);
        casted.mouseOver = utx.isMouseOver(obj.index);
        utx.isMouseReleased(obj.index);
    }

    public static function render(gtx:GraphicsContext, obj:SceneObject):Void {
        var casted = cast(obj, Button);
        var backColor = Color.fromFloats(0, .5, .7);
        if (casted.mouseDown) {
            backColor = Color.fromFloats(0, .4, .6);
        }
        else if (casted.mouseOver) {
            backColor = Color.fromFloats(0, .6, .8);
        }

        gtx.g2.color = backColor;
        gtx.g2.fillRectDim(gtx.getClientDimensionsAtIndex(casted.index)[0]);
    }

    public static function end(gtx:GraphicsContext, utx:UpdateContext, obj:SceneObject):Void {
        
    }

}
```

This may seem like a lot to take in, but the idea here is the derived `SceneObject`, which in this case is `Button`, takes only a constructor which we use to create and add to the scene later. The rest of the functions are `static`, which may seem odd at first, but there is a reason for this.

In Twinspire, because we refer to dimensions as `DimIndex` values, it is arguably best to consider each `DimIndex` as it were a render state itself. Therefore, instead of creating objects that inherits and overrides an `init`, `update`, `render`, `end`, we instead create callbacks that are used to refer to the specific render state we're looking at from `DimIndex`.

In a recent update, `DimIndex` also takes a `renderType`, which is the same type used in any of the `add*` functions from our `GraphicsContext`. This is designed to make it easier to iterate through `DimIndex` values, or in this case, `SceneObject`s that have this `index` variable in place.

In addition, the `SceneObject` takes a `targetContainer` which is a `Dim`. This is the initial dimension of the object when initially rendered on screen, but we use `getClientDimensionsAtIndex` as this correctly takes into account position based on whether the object is in a container.

Finally, the `gtx.g2.fillRectDim` is a function coming from `twinspire.extensions.Graphics2`. You will find that there are a lot of [extension functions](https://github.com/twinspire/Core/blob/master/twinspire/extensions/Graphics2.hx) for the kha `Graphics` class for 2D rendering, mostly designed to support use of the `Dim` class. You will find this class likely one of your most used classes within Twinspire. Not everything is complete yet, but you can find documentation in the API with guided information to follow.

There is a function that allows you to create `SceneObject` boilerplate and `Id` codes generated in a predefined `IdEntries` class. To use this, use the following command on the command line:

    haxelib run twinspire-core add Button

`Button` can be replaced with the name of anything else. Make sure you have a `tsproj.json` file in the root of your projects directory. To see more info on this, see the page on [Project setup](https://github.com/twinspire/Core/wiki/Project-Setup).

To use this new object, we need to create it in our `MainMenu` class:

```haxe
package scenes;

import twinspire.geom.Dim;
import widgets.Button;
import twinspire.render.UpdateContext;
import twinspire.scenes.SceneObject;
import twinspire.render.GraphicsContext;
import twinspire.scenes.Scene;

class MainMenu extends Scene {
    
    private var button:Button;

    public function new() {
        super();

    }

    public override function init(gtx:GraphicsContext, objects:Array<SceneObject>) {
        var temp = objects.copy();

        button = new Button();
        button.index = Direct(-1);
        button.targetContainer = new Dim(50, 50, 130, 32);
        button.type = SceneManager.buttonType;
        temp.push(button);

        super.init(gtx, temp);
    }

    public override function end(gtx:GraphicsContext, utx:UpdateContext) {

    }

}
```

Once again, this is a full version of our `MainMenu` class with some added code. When we create our `Button`, we add it to a `temp` variable, taking a copy of the `objects` argument. The reason to do this is in case we decide to copy items from another scene into this one.

When we create our button, we assign `Direct(-1)` as our `DimIndex` value. This is because we do not know our `DimIndex` yet. We give it a target dimension and the type assigned with an `Id` value.

Finally, we call the super class `init` function with our new object array.

In our `SceneManager` class, we update to include our button type and assign our callbacks through the `IdAssoc` class.

```haxe
package;

import widgets.Button;
import twinspire.IdAssoc;
import twinspire.Application;
import twinspire.Id;
import scenes.MainMenu;
import twinspire.scenes.Scene;
import twinspire.render.GraphicsContext;
import twinspire.render.UpdateContext;
import twinspire.ISceneManager;

class SceneManager implements ISceneManager {

    private var scenes:Array<Scene>;
    private var currentScene:Int;

    public static var buttonType:Id;
    
    public function new() {
        scenes = [];

        buttonType = Application.createId(true);
        IdAssoc.assoc[buttonType].init = Button.init;
        IdAssoc.assoc[buttonType].update = Button.update;
        IdAssoc.assoc[buttonType].render = Button.render;
        IdAssoc.assoc[buttonType].end = Button.end;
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

The premise behind this method is to allow you to add code from other libraries or codebases that does not restrict you to a certain coding style or be required to conform to certain practices, albeit only the Twinspire coding practice, which in this case is you own the reference to things, not Twinspire. This is a flexible approach as it means you don't have to change the way your code is written for it to function with someone else's code.

This approach will work for both the "procedural" and "oop" styles generated through the Twinspire CLI.

You may have also noticed the use of `Application.createId`. Originally, it was advised to create using `new Id()` and in some out-of-date documentation on this WIKI, it might still advise this. However, it is recommended to use the `Application.createId()` function to create unique identifiers, as this will correctly advance the `IdAssoc.assoc` array.

When you run this code, you will find a button that you can hover over and interact with, but it won't do anything yet when we click it. Let's fix that.

## Using Game Events and Activities
As discussed before, `activities` are generated from user input. The reason to use this rather than to specifically check for user input using `GlobalEvents` is because the `UpdateContext` will correctly determine which dimension receives input and only allocate that input to that dimension. This significantly reduces the burden of user input control and eliminates errors when handling user input events.

However, as you may have also noticed in our `Button` class, we use `isMouseOver`, `isMouseDown`, etc. on our object, passing in the `index` value. What this does in the background is check if a specific index is receiving a mouse event, and then creating an activity for it if the condition passes. Most of the time, you can get the result of these functions and use that to change render states, and it is advised to do so.

For handling user input like clicks, on the other hand, that are designed to execute business logic, it is best instead not to execute that logic immediately. For this, we use `GameEvent`s. The reason for this is simple. You may have a game which runs a multitude of simulations, and Game Events are used to determine if certain conditions are met and also to determine whether or not certain business logic is executed. It is always recommended to check these things once all Game Events from the current frame are available, sort them and execute them in the order we need it. This ensures once again, our "proper order of operations", which reduces errors.

Let's use a simple example and test the `ExitApp` event, which is handled internally by Twinspire.

Inside our `MainMenu` class, let's add the following to the `end` call:

```haxe
if (utx.hasActivityData(gtx.getIndicesFromDimIndex(button.index)[0], ACTIVITY_MOUSE_CLICKED)) {
    utx.submitGameEventById(GameEvent.ExitApp);
}
```

Then, in our `SceneManager` class, add an additional piece of code that handles our events to the `end` call, just before we call `gtx.end()` and `utx.end()`.

```haxe
public function end(gtx:GraphicsContext, utx:UpdateContext) {
    scenes[currentScene].end(gtx, utx);

    utx.onEvent((e) -> {
        
    });

    utx.end();
    gtx.end();
}
```

We're not doing anything here as `ExitApp` is handled by Twinspire automatically, but if we run our code again, we will find when we click the button in our game, it will close the window.

There are so many more things you can do with Twinspire. Explore the API docs and our other WIKI information to help understand how everything works.