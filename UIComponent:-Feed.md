# Feed
The Field class is a [[UIComponent]] which displays a two-dimensional field of data in the form of multiple [[FeedColumn|UIComponent: FeedColumn]]s. The list of [[FeedColumn|UIComponent: FeedColumn]]s is saved within the object.

## Design

### Constructor
The Feed is created by sending it an `int` which describes how many horizontal lines should be displayed at once. This is separate from how many lines the Columns can include, which is limitless. You can also set whether the Feed should display Header elements at the top of the Columns and whether it should display a Footer which keeps track of which and how many entries are currently being shown.

### FindLowestLineAmount
In case the page creator has said the Feed should show more lines than the [[FeedColumn|UIComponent: FeedColumn]]s contain in data, it will shorten itself to retain application stability.

### Measure
The Feed goes through all of its [[FeedColumn|UIComponent: FeedColumn]]s' height and width to measure how large it should be.

### Pressed
When first given focus within the UI, it places its Focus or Selection bar on the first line and renders the Feed once more. Using the arrow keys the user can scroll the Feed up and down, complete with lazy scroll.

### AddColumn
Measures a new [[FeedColumn|UIComponent: FeedColumn]] and adds it into itself to be rendered accordingly.

### Render
Calls upon all of its [[FeedColumn|UIComponent: FeedColumn]]s to render themselves, keeping track of where they are in their scrolling window and where the focus bar should be.