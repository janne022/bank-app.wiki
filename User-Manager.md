# UserManager.cs
Class holding logic for the user classes Client.cs, Admin.cs and their objects.

## Design

### Properties
#### A List named Users
- Meant to hold every created user object in the application.

#### A list named UserIds
- A list to store user IDs, to be used for uniqueness validation with logic in methods.

### Methods
#### CreateUser()
- Creates either a client object or an admin object, and adds it to the Users list.

#### RemoveUser()
- Removes the user from the Users list, and nullifies the object.

#### GetUser()
- Fetches and returns user objects.

#### Authorization()
- Attempts to authorize a login attempt.
- Returns true if username and password is correct AND the user has not failed 3 times earlier.
- Returns false if wrong password OR user has failed 3 times OR account already is locked.
- Locks the account if user has failed 3 times.

#### Login()
- Attempts to log in the user.
- if the user exists in the User list AND gets authorized by Authorization(), the user object will be returned.
- if any of the above mentioned fails, returns null.

#### TwoFactorAuth()
- if the code provided as argument matches the correct twofactorcode, method returns true.
- if not, returns false.

#### GenerateAuthCode()
- Generates a random int.
- Sends this code to the clients email provided through the email property.
- returns the generated code in string format.

#### UnlockAccount()
- Let's an admin unlock a locked user account.

#### Logout()
- Obsolete method that is not used in the final product.

#### ChangeUserInfo()
- Changes specific property of a user object, such as email, legal name, password etc...