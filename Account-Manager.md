# AccountManager.cs

Holds all methods necessary to work with the Account class.

## Design

### Dictionary<> _accounts

`Private Dictionary<>` that uses `Guid` (AccountId) as key and `Account` (object) as value. Used to store all Account objects that have been created, to be able to access them from the methods within this class. 

### CreateAccount 
**Parameters:** `Guid` (accountId), `Currency`, `balance` (decimal), `AccountType` <br>
Creates a new instance of the Account.cs class, and stores it inside temporary `newAccount` object variable. Enters a switch case depending on AccountType in input paremeter. This either creates a CheckingAccount, SavingsAccount or LoanAccount. The method adds `newAccount` to the Dictionary<> `_accounts`. 