# FeedColumn
The FeedColumn class is a [[UIComponent]] which displays a one-dimensional field of data. The FeedColumn is to be stored and handled within a [[Feed|UIComponent: Feed]].

## Design

### Constructor
The FeedColumn is formed by being sent a `string[] entries` which contains all the info to be displayed within the FeedColumn. It also takes a `string` for its header along with boolean values to instruct it in whether it should display Headers and Footers or not (see [[Feed|UIComponent: Feed]] for more information).

### Measure
It finds its own measurements by calculating its components, ensuring to set its width to the largest possible value between the largest entry in the FeedColumn or its Header.

### Render
Given information it receives from its parent [[Feed|UIComponent: Feed]], it will scroll and move its focus box accordingly.