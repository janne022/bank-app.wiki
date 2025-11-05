# ColourManager.cs
Internal static utility class that manages ANSI color-coded console output.
Provides methods to set and reset foreground/background colors and print colored text directly.
## Design
### Purpose
ColourManager centralizes all color handling for console output using ANSI escape sequences.
It supports both foreground (ColourFG) and background (ColourBG) color enumerations.
## Methods

* Set(ColourFG choice)
Sets the console’s foreground color directly.

* Set(ColourBG choice)
Sets the console’s background color directly.

* Return(ColourFG choice)
Returns the ANSI escape code string for a given foreground color.

* Return(ColourBG choice)
Returns the ANSI escape code string for a given background color.

* Write(string text, ColourFG foreground = ColourFG.None, ColourBG background = ColourBG.None)
Prints the specified text in the chosen foreground and background colors, then resets colors afterward.


## Related Enums

* ColourFG — defines all supported foreground ANSI colors.

* ColourBG — defines all supported background ANSI colors.
