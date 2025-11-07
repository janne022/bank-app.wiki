# Login.cs

The login page displays the bank logo in ASCII art, and includes a form where user can input name & password to login. 

## Design

### LoadPage

Creates a new form inside a cell in a 3x3 grid. The form contains two input fields (Username & Password). A `button` in the bottom of the field saves the information in the input fields and sends it to the method `LoginHandler`.

### LoginHandler

Creates a new user object using the userId (username) and password. This is done via the Login method in `UserManager.cs`. Using `PageManager.cs`, the user gets switched and set as current user using the `SwitchUser` method. The method then checks whether the User is a `Client` or `Admin` type, and opens up either the `Client Dashboard` or `Admin Dashboard` using the `SwitchPage` method in `PageManager.cs`.

<img width="1080" height="551" alt="image" src="https://github.com/user-attachments/assets/b264fdef-ee79-4a07-97f9-5d0d9fe55b65" />