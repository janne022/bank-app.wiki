# Text
The Text class is a [UIComponent] which displays text, complete with word-wrapping and horizontal alignment options.

## Design

### Constructor
A Text object is created by passing a `string textContents` with the text which should be displayed and a `TextAlign textAlign` to describe how the Text field show display its text - aligned leftward, rightward or centered.

### WrapIntoLines
Utilises two Lists to break down the supplied `string textContents` into words and full lines, based on the [[UIComponent]]'s width.