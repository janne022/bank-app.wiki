# PageManager.cs

Handles switching between pages, holding a dictionary of pages and holding the current user.

## Design

### Important Fields

* **Dictionary<> _pageDictionary:** Contains a Dictionary of all page types 
* **bool _isRunning:** Controls if the application loop continues running
* **Page _nextPage:** The page that will be displayed next
* **Page _currentPage:** The page currently being displayed
* **User _currentUser:** The user who is currently logged in
* **PageType _currentPageType:** The type of the current page being displayed

### SwitchPage
Changes the current page to the specified page type in the parameters, and stops the old page from running. 

### GetCurrentPageType
Returns the type of page being displayed 

### SwitchUser
Sets the current logged in user

### GetCurrentUser
Returns the currently logged-in user.

### Stop
Terminates the applications main loop

### Start
Starts the application by loading the initial page and continuously checking for page changes until app i Stopped. 