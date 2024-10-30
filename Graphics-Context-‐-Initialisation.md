Expanding on our information on the new Context System, let's explain how we might use the `GraphicsContext` class in practice.

This page will talk only about initialising a render state before it is rendered.

## A Typical Scene
Twinspire doesn't really understand "scenes" in the way we would normally describe them. A scene might consist of varying user interfaces, or there might be scenes within scenes. How we do this is up to us.

It is important to understand that Twinspire only works on a dimension stack. It takes any number of dimensions, small to large, irrespective of the number of "scenes" active, so we define our scenes the way we want them.

Let's consider for a moment that we want to make a main menu.

On this main menu, we have a background image, a title for the game and a menu for menu selection.

We have three different types of things to render. Let's define a class that defines this scene.

```haxe
package;

import twinspire.Id;

class MainMenu {

  private var backgroundId:Id;
  private var titleId:Id;
  private var menuButtonId:Id;

  public function new() {
    backgroundId = new Id();
    titleId = new Id();
    menuButtonId = new Id();
  }

}
```

Here, we use the `Id` abstract type to define unique values for each dimension we want to add to the `GraphicsContext`.

At initialisation we will have our `GraphicsContext` exposed to us. This is where we define dimensions and what is drawn in them.

```haxe
function init(gtx:GraphicsContext) {
  var titleSize = getTextDim(ourFont, ourFontSize, "My Game");
  var titleDim = centreScreenY(titleSize.x, titleSize.y, 50.0);
  gtx.addStatic(titleDim, titleId);
}
```

In the above example, we define a title and centre 50 pixels from the top. Using `addStatic` tells us to add the dimension to `GraphicsContext` but that it should not be affected by user input.

Learn more about dimensions [here](https://github.com/twinspire/Core/wiki/Using-the-New-Dimensions-API) for a more detailed rundown of how to use Dimensions and what you can do with them.

The example that uses `addStatic` returns to us the index of the dimension when added into permanent storage. If you are using multiple scenes, or you have a complex setup (even using third party libraries that use Twinspire Core), storing this value is crucial to ensure you don't loop `gtx.dimensions` more times than is required. You may wish to store this value in your own structure following a pattern of rendering suitable for your game.

An example of this could be like the following:

```haxe
class RenderObject {
  
  public var contextIndex:Int;

  public function new() {

  }

}
```

This way, our above code transforms into the following:

```haxe
function init(gtx:GraphicsContext) {
  var titleObject = new RenderObject();

  var titleSize = getTextDim(ourFont, ourFontSize, "My Game");
  var titleDim = centreScreenY(titleSize.x, titleSize.y, 50.0);
  titleObject.contextIndex = gtx.addStatic(titleDim, titleId);

  objects.push(titleObject);
}
```

So, imagining we have an array of `Object` in `objects`, we can iterate this than `gtx.dimensions` when querying and determining what to draw later.