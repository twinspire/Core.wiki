The new `GraphicsContext` class hosts a large quantity of functions that can be somewhat overwhelming if you're not familiar with them. Although documented in the API, it is sometimes nice to have a guide to understand the ins and outs of it all and understand which parts should be used and where.

## General Guidelines
One of the first things you come across in the `GraphicsContext` is the `add*` functions which all do different things.

The most basic ones are `addStatic`, `addSprite` and `addUI`. The differences are mostly semantic, but there is a difference in the `UpdateContext` when it runs simulations. User Input simulations are handled mostly on UI dimensions. These include mouse movements, keyboard input, etc. Sprites are not simulated via user input, but rather by custom behaviour manipulated through "Game Events".

The `GameEvent` class is used to create a set of events custom-made by the user that is used later in the update loop. This is not currently implemented yet, and is not worth discussing at present. It is worth mentioning, however, as the purpose of the `GraphicsContext` is initialisation and rendering, while the `UpdateContext` is strictly for simulations and managing business logic.

Either at scene initialisation or at the end of a frame, dimensions are either added, manipulated or deleted. It is unwise to use the `dimensions` variable in the `GraphicsContext` directly. The same with all the other variables declared with this documentation.

The reason is because Twinspire Core does clean-up at the end of each frame that is dependent on the use of its public functions. Not using the required functions for manipulating or changing the state in any way can lead to unexpected behaviour. The reason to make the variables you see public is for convenience between the `UpdateContext` and `GraphicsContext`. Both these classes manipulate and/or change the variables you see publicly very frequently, so changing them manually yourself is dangerous and should not be done unless specified otherwise.

Each `add` function adds to the state the following (using the same index as the created dimension):

 * `activities` - These are an activity produced by user input. Typically, activity is used to determine that a dimension has received an event. It is arguably better to use `GlobalEvents` directly for any complex user interactions, particularly involving the keyboard. You can ensure that a specific dimension only operates on subsequent events by using the `getActivatedIndex()` or `getFocusedIndex()` of the `UpdateContext` and comparing it with the dimension index.
 * `queries` - These are the specific render queries used to store the render reference. You can access the member variables to change specific things about them.

## Using `addStatic`
The `addStatic` function is perhaps the most trivial of the functions. Static rendering is semantically referred to as dimensions holding a single, static state, like an image. Static dimensions are not considered interactive, and thus do not get affected by simulations in the `UpdateContext`. Use this function to generate content not expected to receive user input.

This function returns the index of the dimension when it's added to state.

## Using `addUI`
The `addUI` function is used to define a region accepting user input. It could be mouse movement, text input, keyboard input, etc. All these are simulated for you by the `UpdateContext`. You can define additional behaviour you want for this dimension.

UI components can take advantage of the `drag` functionality that exists inside `queries`, allowing you to create dimensions that are draggable, and optionally constrained to a parent index via the optional `linkTo` argument of the `addUI` function.

UI dimensions created from this function are not containers. They are considered singular images or shapes confined to the given dimension. For containers, it is advised to use the `addContainer` function.

## Using `addSprite`
Sprites are added in the same way UI and Static dimensions are, except they are specifically designed to render with images and complex animations.

### Notice
Prior to patch 1.0.0 release, sprites will have functions within `UpdateContext` that are designed to make business logic happen, particularly around movement, collision detection and physics.

## Using `addContainer`
The `addContainer` function is slightly more complicated. First, the return value is a structure containing the dimension index and a container index. The `containers` variable of the `GraphicsContext` class stores these containers you add for reference.

Again, you can choose various options for these containers. However, not all are currently implemented.

### Notice
Due to the addition of `VectorSpace`, container behaviour is likely to change. Current container behaviour is not currently reflected with the `getClientDimensionsAtIndex` function, due to disparity between the use of vector spaces and the `offset` value of the `Container` class.

Currently, it is recommended to avoid using `addContainer` and prefer `beginVectorSpace` / `endVectorSpace`. It is more powerful and also handles zooming which containers previously didn't have.

## Rendering Overhaul
The `GraphicsContext` has recently been given `draw*` functions which are designed to be used for rendering and preferred over `using twinspire.extensions.Graphics2`. The reason for this switch is to manage the new `VectorSpace` class recently added and manage the way in which things are rendered, particularly circles. Now, when drawing circles, zoomed in vector spaces will correctly tesselate circles, meaning you won't lose quality of basic shapes. Text will also be rendered in vector space, meaning the font size will be changed according to the zoom level.

### Changing your Code
If you're used to writing `gtx.g2.drawString`, this can now be written as simply, `gtx.drawString`. In addition, you no longer need to call `getClientDimensionsAtIndex` to obtain your dimensions. Instead, pass in your `DimIndex` reference to the first parameter of these draw calls, and Twinspire will take care of positioning and obtaining dimensions for you.

This eliminates two issues:

 1. Constantly needing to write repetitive, boilerplate code.
 2. Reducing complications by removing complex architecture.

Expanding on point 2, simpler APIs and points of reference eliminates confusion. There may be multiple ways to do the same thing in Twinspire, but ideally we want to keep things as close to the `GraphicsContext` and `UpdateContext` as possible.

On that note, `addContainer` and `addTextInput` will likely be removed in future with the aim of having a `drawTextInput` in `GraphicsContext` and `isTextInput` function in `UpdateContext`, removing excessive reference points.

## Animations
`GraphicsContext` now has a simple animation system which is aimed for simple, static animations.

There are two functions:

 * `createAnimationTween` - Tween an animation going `from` a state `to` a state.
 * `createAnimationContinuous` - Continuously run an animation forever, using a given state as the progress with a given speed.

A simple example:

```haxe
package scenes;

import twinspire.geom.Dim;
import twinspire.render.UpdateContext;
import twinspire.render.GraphicsContext;
import twinspire.Application;
import twinspire.DimIndex;

import kha.Image;

class TitleScreen {
    
    public static var starsIndex:DimIndex;
    public static var starsImage:Image;

    public static function init(gtx:GraphicsContext) {
        starsImage = Application.resources.getImage("Title_StarsBG");
        starsIndex = gtx.addStatic(new Dim(-300, -300, 1500, 1500), Id.None);

        gtx.createAnimationContinuous(starsIndex, 0.5, { rotation: 0.35 });
    }

    public static function render(gtx:GraphicsContext) {
        gtx.drawScaledImage(starsIndex, starsImage);
    }

}
```

