# CreateUser.cs

Contains a form that lets the admin user create new `User` objects.

## Design

### LoadPage

Conatains the same navigation bar as Admin Dashboard. 
Includes a form that asks for the following information about the user: <br>
* User Type
* Username
* Legal name
* Password
* E-mail
* Phone number

Adds a `button`, that runs the `CreateUserHandler` method when pressed.

### CreateUserHandler

Takes all information from the form in `LoadPage` and calls the `CreateUser` method from `UserManager.cs`, to create a new `User` object and saves it into the Users `List<>`. When done switches back to Admin Dashboard. 

<img width="1080" height="548" alt="image" src="https://github.com/user-attachments/assets/b5ba7a5b-0446-485a-a3ec-e70e6f4cee90" />

