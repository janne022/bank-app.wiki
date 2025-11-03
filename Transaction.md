# Transaction.cs

The transaction class stores all necessary data that defines that single transaction. When a new transfer happens, a new instance of the transaction class will be created with it's own unique data. This includes id of both sender and receiver, amount, status, timestamp and a unique transaction id. 

## Design

### Transaction constructor

The constructor for a transaction object only requires sender id, receiver id and the transfer amount. All other data will automatically generate. 


