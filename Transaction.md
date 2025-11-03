# Transaction.cs

The transaction class stores all necessary data that defines that single transaction. When a new transfer happens, a new instance of the transaction class will be created with it's own unique data. 

## Design

### Properties:

* **TransactionId:** Unique `Guid` 
* **TimeStamp:** `DateTime.Now` set to the time the object is created
* **SenderId:** Contains `Guid` for senders account
* **ReceiverId:** Contains `Guid` for receivers account
* **TransferAmount:** Amount to transfer in SenderId's account currency
* **Status:** Guid that can be either `[Pending, Completed, Failed]`
* **TransactionType:** Guid that can be either `[Deposit, Withdrawal]`

### Constructor

The constructor for a transaction object only requires `SenderId`, `ReceiverId` and the `TransferAmount`. All other data will automatically generate. 


