The `ResourceManager` class contains all of the necessary requirements to fully manage your resources based on Kha, with many more features to come.

The purpose of the `ResourceManager` is to load resources when you need them, and unload resources when it is no longer required. It is designed to perform asynchronously, using Kha's Asset pipeline by default. In future, there will be the option to use native system calls as well to perform management of other types of resources, such as save files for the player or files when making in-game edits of scenes or maps.

## Simple Management
An instance of the `ResourceManager` class is immediately available to use when using `Application.create`.

This is accessed using `Application.resources`.

When loading a game, there may be some crucial assets that are needed immediately. Typically, one would do the following:

```haxe
Application.noAssetLoading = true;
Application.create({ title: "Shadowlight", width: 1280, height: 720 }, () -> {
	Application.resources.loadFonts(["Font_*"]);
	Application.resources.loadImages(["TS_*"]);

	Application.resources.submitLoadRequest(() -> {
		Game.init();

		System.notifyOnFrames(render);
	});
});
```

Firstly, we must set `Application.noAssetLoading` as, by default, Twinspire will call `kha.Assets.LoadEverything`. Unless our game only loads minimal resources, setting this variable to `true` is essential for efficient resource management.

In our callback when creating our Application, we can use `load*` functions to load the resources we need.

For instance, `loadFonts` is used to load and store into memory any fonts we may require to use.

Each one of these `load` functions takes an array, requiring a specific name for an Asset or a name that can be matched to. In the above example, we use the wildcard symbol `*`, which means to match anything beginning with `Font_` when loading in fonts. The same is true for images. This can be used to perform load requests on a large amount of resources without requiring excessive boilerplate.

Once done, we use the function `Application.resources.submitLoadRequest` to actually load in the requested resources into memory.

`submitLoadRequest` takes two parameters. One callback for completion and another callback for progress. Completion comes first and is a mandatory field, but progress is optional. In the case of progress, you are given two parameters for the function signature, that being two `Int` variables. The first is the number of resources currently loaded, and the second is the total number of resources requested.

Like so:

```haxe
Application.resources.submitLoadRequest(() -> {
 // complete, do stuff
}, (progress:Int, max:Int) -> {
 // do something with progress/max.
 var percentage:Float = progress / max;
});
```

## Managing Resources in Groups
When dealing with groups of resources, like on a per level basis or for user interface graphics, the function `loadGroup` becomes useful to manage these resources.

```haxe
Application.resources.loadGroup({
    fonts: ["Font_*"],
    images: ["TS_*"]
});
```

You may have a class that contains all the relevant resources you need for any part of your game, but the general idea is that you can use these `ResourceGroup` items to manage the resources you need loading and when.

Like with any other loading, you need to call `submitLoadRequest` to actually load the requested resources into memory.

## Removing Resources
In order to remove resources no longer needed, you can use any function beginning with `clear`.

To unload an individual resource, using the function `clearVideo` will clear a video with the given Kha-generated name.

You can unload/clear all the resources of a specific type, such as `clearAllBlobs`.

You can also unload/clear groups of resources just as you can load them, with the function `clearGroup`.