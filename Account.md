# Account.cs 
Abstract parent class of SavingAccount.cs, CheckingAccount.cs, and LoanAccount.cs. 
## Design
### Properties
#### **AccoutId**
- Unique identifier of the account, automatically generated upon creation.
#### **Currency**
- enum Currency in which the account operates.
#### **Balance**
- Current account balance. Initialized as zero if a negative value is provided.
#### **OwnerId**
- Unique identifier of the account owner.
#### **Transactions**
- Read-only list of all transactions applied to the account.
###** Constructor**
- Has three parameters:
1. **Currency** - currency of the account.
2.** Balance** - initial account balance.
3. **OwnerId** - identifier of the account owner 


