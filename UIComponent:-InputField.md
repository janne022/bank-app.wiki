# InputField
The InputField class is a [[UIComponent]] which displays a descriptor and a textbox where the user can input data. This data is then stored within the object.

## Design

### Constructor
The InputField is created using `string descriptor` which will be used to form the prompt for the user, `bool isPassword` to signify whether the InputField should handle the user's input as a password, and `int maxLength` which sets the maximum length of the amount of data the user is allowed to input into the textbox. Supplying `maxLength = 0` allows for limitless input.

### Render
Upon displaying the InputField onto the screen, the field prints its Descriptor, a colon, and a textbox surrounded by brackets (eg `Username: [_____]`). If a user has previously inputted a value into the field, this value is displayed, with truncation if the value is longer than the textbox itself. If the InputField is considered to be a password box, a previously filled textbox is filled with asterisks instead.

### Writing
Using a looped `Console.ReadKey` statement, the inputs of users are interpreted and handled. Enter finalises input, Escape empties the contents of the textbox while returning control to the user, Backspace allows for deletion of the user's previous inputs (graphically and functionally).

Pressing any other key will send the inputted character through a regular expression character whitelist which only allows certain characters to be inputted into the textbox. The whitelist contains characters which can be written using a single keypress on Nordic-QWERTY.

Allows user to input text longer than the width of the box, scrolling the user's input properly.