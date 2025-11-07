# TransactionManager.cs

The transaction manager hold methods that create, process and store transactions made within the program. When transactions are created, transaction manager saves a `List<>` of all transactions made between all accounts. 

## Design

### CreateNewTransaction

This methods creates a new instance of the _`Transaction.cs`_ class using it's constructor and automatically sets its status to `TransferStatus.Pending`. A pending transaction will not deduct or add any balance to any accounts. Afterwards the pending transaction is added to the transaction `List<>`. 

### ProcessPendingTransactions

The method begins by finding all transaction in the transaction `List<>`, and saving those transactions in a new `List<>` called `transactionsToProcess`. The method will then iterate through the new list containing only transactions with `TransferStatus.Pending`. In the iteration it will check if there is enough funds in the sender account, as well as check for any currency differences. If there is a difference in currency, a conversion will carry out before the funds land in the receivers account. This is done through methods in the _`CurrencyExchange.cs`_ class. 

### GetAllTransactions

Returns a IReadOnlyList of allTransaction sorted by the timestamp they were created. 

### GetAllTransaction (overloaded)

Returns a `IReadOnlyList` of `allTransaction` sorted by the timestamp they were created, but sorted so that only transactions within accounts owned by a specific `User` gets returned to the `List`.