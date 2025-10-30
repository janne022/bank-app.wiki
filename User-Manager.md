# UserManager.cs
Class holding logic for the user classes Client.cs, Admin.cs and their objects

## Design

### Properties
#### A List named Users
- Meant to hold every created user object in the application

### Methods
#### CreateUser()
- Creates either a client object or an admin object, and adds it to the Users list

#### RemoveUser()
- Removes the user from the Users list, and nullifies the object.

#### Authorization()
- Attempts to authorize a login attempt.
- Returns true if username and password is correct AND the user has not failed 3 times earlier.
- returns false if wrong password OR user has failed 3 times OR account already is locked

#### Login()
- Attempts to log in the user
- if the user exists in the User list AND gets authorized by Authorization(), the user object will be returned.
- if any of the above mentioned fails, returns null

#### Logout()
- Upon invoke, logs out the user and returns them to the home page
- Needs to be connected to PageManager

#### ChangeUserInfo()
- Changes specific properties of a user object, such as Email or password
- Needs more work (overloads?)