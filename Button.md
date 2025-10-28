# Button
The Button class is a [[UIComponent]] which can handle logic according to the state of other [[UIComponent]]s as well as arbitrary method calls from other classes and instanced objects.

It prints a pressable button in the user interface which can be pressed like buttons on a website.

***

## Design

### Constructor
The Button is created using `string text` which will be displayed on the button itself, a `Delegate` to be used in one of its two overloaded `Pressed()` methods along with an optional `Justify` attribute which defaults to `Center` if nothing is supplied.