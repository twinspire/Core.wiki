Polling events can be useful if you would more control over which events you wish to use. However, computers are so fast these days that we shouldn't need to be concerned about which events we would to check for and how to process those events.

Instead, the old event handling API has been deprecated in favour of the new `GlobalEvents` class. This uses the listeners created when using `Application.create` directly, so instead of polling you get results directly without the need to poll.

The `GlobalEvents` class is otherwise very similar in terms of results to the old API.

When using `GlobalEvents` instead of the polling events class, your render loop must call `GlobalEvents.end()` before the next frame (or at the end of your main render function).

## Functions

`isKeyUp(code:KeyCode, modifiers:Int):Bool`

Determine if the following key has been released.

`isKeyDown(code:KeyCode):Bool`

Determines if the following key is held down by the user.

`getKeyCharCodesA():Array<Int>`

Gets the recently pressed character(s) as ASCII character(s). If the code value of the character being passed is not an ASCII character (0-255), the value is ignored.

This function is useful if you need to ensure compatibility with an ASCII character set.

Returns an `Array<Int>` representing the character codes recently pressed.

`getKeyCharA():String`

Gets the recently pressed character(s) as ASCII character(s). If the code value of the character being passed is not an ASCII character (0-255), the value is ignored.

This function is useful if you need to ensure compatibility with an ASCII character set.

Returns a `String` representing the characters recently pressed.

`getKeyChar():String`

Gets the recently pressed character(s) as Unicode.

`getKeyCharCode():Array<Int>`

Gets the recently pressed character(s) as Unicode code-points as an array of integers.

`getMousePosition():Vector2`

Get the current mouse position in the client window.

`isMouseButtonPressed(button:Int):Bool`

Get a value determining if the given mouse button has been pressed.

Pressed checks if no other mouse buttons are currently being pressed down.

`isMouseButtonDown(button:Int):Bool`

Get a value determining if the given mouse button has been pressed down.

`isMouseButtonReleased(button:Int):Bool`

Get a value determining if the given mouse button has been released.

Released is not the same as Pressed. 
	
`getMouseMovement():Vector2`

Get a value determining how far the mouse has moved since the last frame.

`getMouseDelta():Int`

Gets the delta of the mouse wheel to determine if it is either scrolling up or down.

`getTouchFingerStarted():Int`

Get the index of the finger that was first pressed on the screen.

`getTouchFingerEnded():Int`

Get the index of the finger that was released on the screen.

`getTouchFingerPosition(index:Int):Vector2`

Get the position of a finger at a given index.

`isTouchReleasedAll():Bool`

Get a value determining if all fingers have been released from the screen.

`isTouchReleased(index:Int):Bool`

Get a value determining if the finger at the given index has been released from the screen.

`isTouchDown(index:Int):Bool`

Get a value determining if the finger at the given index is currently pressing down on the screen.

`getTotalTouchesDown():Int`

Get a value determining how many fingers are currently pressed down on the screen.

`getAccelerometerPosition():Vector3`

Gets the current position of the accelerometer.

`getGyroscopePosition():Vector3`

Gets the current position of the gyroscope.

`getPenPosition():Vector2`

Gets the position of the pen.

`getPenPressure():Float`

Get a value determining the pressure of the pen on the display.

`isPenDown():Bool`

Get a value determining if the pen is pressing down on the display.

`isPenReleased():Bool`

Get a value determining if the pen has released from the display.

`isPenPressed():Bool`

Get a value determining if the pan has pressed down and released from the display.

`getFilesDropped():Array<String>`

Get all the file paths for recently dragged files into the client.

`isAppActive():Bool`

Get a value determining if the application is currently active.

`isAppRunning():Bool`

Get a value determining if the application is running (i.e. not paused).

`isAppDeactivated():Bool`

Get a value determining if the app is currently deactivated.

`hasAppRequestedShutdown():Bool`

Get a value determining if the application has requested shutdown.

`getPasteData():String`

If a value has been pasted, such as when the user types `CTRL+V` on the keyboard, this value represents the pasted data.

`getConnectedGamepad():Int`

Get the last gamepad that was connected to the computer or device as an index.

`isGamepadConnected(index:Int):Bool`

Get a value determining if the given gamepad index is currently connected.

If the index cannot be found, `false` is returned.

`isGamepadButtonPressed(index:Int, button:Int):Bool`

Gets a value determining if a gamepad button was fully pressed and released.

`isGamepadButtonDown(index:Int, button:Int):Bool`

Gets a value determining if a gamepad button is currently being pressed down.

`getGamepadButtonPressure(index:Int, button:Int):Float`

Get a value of the pressure for a specific button on the gamepad.

`getGamepadAxisValue(index:Int, axis:Int):Vector2`

Get a value determining the axis values as a `Vector2`, for a given analogue stick.

`isMouseOverDim(dim:Dim)`

Determines if the mouse is over the current dimension.