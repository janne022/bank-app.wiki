# AccountManager.cs

Holds all methods necessary to work with the Account class and subclasses.

## Design

### Dictionary<> _accounts

`Private Dictionary<>` that uses `Guid` (AccountId) as key and `Account` (object) as value. Used to store all Account objects that have been created, to be able to access them from the methods within this class. 

### CreateAccount 
**Parameters:** `Guid` (accountId), `Currency`, `decimal` (balance), `enum` (AccountType), `string` (label) <br>
Creates a new instance of the Account.cs class, and stores it inside temporary `newAccount` object variable. Enters a switch case depending on AccountType in input paremeter. This either creates a CheckingAccount, SavingsAccount or LoanAccount. The method adds `newAccount` to the Dictionary<> `_accounts`. 

### AddAccount
**Parametrs:** `Account ` (accountTo add) will attempt to add a new account to the user's list of accounts.

### RemoveAccount
**Parameters:** Guid (accountId) <br>
Removes `Account` connected to chosen accountId from `_accounts` Dictionary. 

### GetAllAccounts
**Parameters:** Guid (UserId) <br>
Returns all accounts from `_accounts`, that are connected/owned by the input `User` (UserId).

### GetAccountsCount
Returns the amount of accounts in `_accounts` Dictionary.

### PrintAllAccountTransactions
**Parameters:** Guid (accountId) <br>
Returns a `List<>` of all Transactions made by specified account. 

### GetAccountById
**Parameters:** Guid (accountId) <br>
Tries to find Account connected to the input `Guid` in `_accounts` Dictionary. Returns the Account if found, otherwise throws exception. 

### Deposit
**Parameters:** `Guid` (accountId), `Transaction` (object), `decimal` (amount) <br>
Declares `TransactionType` enum as `DEPOSIT`. Gets Account from the input accountId. Uses the ApplyTransaction method from Account.cs to add funds to the chosen account.

### Withdraw
**Parameters:** `Guid` (accountId), `Transaction` (object), `decimal` (amount) <br>
Declares `TransactionType` enum as `WITHDRAWAL`. Gets Account from the input accountId. Uses the ApplyTransaction method from Account.cs to deduct funds from the chosen account.


### SumOfAmountInSek
**Parameters:** `string` (ownerId)
Calculates the total balance of all user accounts converted to SEK.If an account is in a currency other than SEK, its balance is restored to SEK using the current exchange rate before being summed.
### SumOfAmountInSek
**Parameters:** `string` (ownerId), `enum`(AccountType)
The overloaded method calculates the total balance of the selected account type in SEK. If an account is in a currency other than SEK, its balance is restored to SEK using the current exchange rate before being summed.

