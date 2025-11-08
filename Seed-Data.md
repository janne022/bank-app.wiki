# SeedData.cs
Class solely existing to make presentation of the application easier, generating data whilst compiling to make sure default users, accounts and transactions are available.

## Design
### Methods
#### CreateSeedData()
- Starts by creating a default admin user, and five client users representing the creators of the app.
- Goes on by giving the above mentioned five clients an extra checkings account with the fictitional e-currency named Slava coin
- Goes on by creating seven fictitious companies as client users, to make the transaction seed data look somewhat more realistic.
- Mass creates transactions, and calls upon ProcessPendingTransactions() to bypass the 15 min wait before completing a valid transaction; this is necessary to showcase "completed" transactions, without having the app-user wait for 15 min.

#### RandomDecimal()
- Helper method to choose random senders and receivers for the mass created tarnsactions in CreateSeedData().

