# Page.cs

Abstract base class that all UI pages inherit from. Provides structure for displaying interactive pages in the console.

## Design

### Properties
* **CurrentUser:** Stores the current User (object) in the page
* **ContinueRunning:** Bool that controls if the page should continue processing user interactions

## LoadPage (abstract)

Responsible for creating the page's UI components. Implemented by all Page classes. 

## DisplayPage

Entry point for showing the page to the user. Hides the console cursor and calls the `LoadPage` method to build the UI and renders it using the `Render` method. Then method enters a loop that continually calls the `Pressed` method to handle user interactions while `ContinueRunning` is `true`. 