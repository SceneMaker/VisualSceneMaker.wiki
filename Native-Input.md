VSM has the possibility to read input from a raw device interface. This is useful to intercept keyboard and mouse events without the need of a user interface (not even an opened window).

To insert this feature, add to your project an instance of `KeyRunTimePlugin`.

By default, when a key is pressed, its value will be set in a variable called `PressedKey`. If you want to change this variable name, use the `PressedKeySceneflowVar` string property.

To wait for key presses, keep a node alive with a loop, and add a conditional node testing whether `PressedKey == ...`. For example, for key `a` you will test `PressedKey == "A"`. This is a low-level interface. No distinction is made between `A` and `a`: pressing the _shift_ key will trigger itself an event.

Limitations:
* The reference layout is for American keyboards. On German keyboards, for example, `y` and `z` will be inverted.
* Can not manage multiple key presses.
