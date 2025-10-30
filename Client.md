# Client.cs
Child class of User.cs. Represents the client user accounts of the application.

## Design

### Properties
#### Email, PhoneNumber
- Two string properties to hold client's contact information
#### MyAccounts
- List of Account objects to hold the client's different bank accounts.

### Constructor
- Differs from sibling class Admin.cs and parent class User.cs only with the assigning of email and phone numbers values.
