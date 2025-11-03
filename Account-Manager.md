# AccountManager.cs

Holds all methods necessary to work with the Account class.

## Design

### Dictionary<> _accounts

`Private Dictionary<>` that uses `Guid` (AccountId) as key and `Account` (object) as value. Used to store all Account objects that have been created, to be able to access them from the methods within this class. 

### CreateAccount 