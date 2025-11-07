# Account.cs 
Abstract parent class of SavingAccount.cs, CheckingAccount.cs, and LoanAccount.cs. 
## Design
### Properties
#### **AccoutId**
- Unique identifier of the account, automatically generated upon creation.
#### **Currency**
- Enum Currency in which the account operates.
#### **Balance**
- Current account balance. Initialized as zero if a negative value is provided.
#### **OwnerId**
- Unique identifier of the account owner.
#### **Transactions**
- Read-only list of all transactions applied to the account.
#### **AccountType**
- Enum, which makes it possible to indicate what type of account it is.
#### **Label**
- A string that allows you to give your account a unique name.
###** Constructor**
- Has five parameters:
1. **Currency** - currency of the account.
2. **Balance** - initial account balance.
3. **OwnerId** - identifier of the account owner.
4. **AccountType**- what type of account it is.
5. **Label** - initial account name.

### Methods
### **Apply Transaction(Transaction, amount)**
### Logic:
* A method that adds or subtracts balance in accounts local currency, while also saving all transactions made into a List. 
### **CanApply (Transaction)**
### Logic:
* An abstract method that each subclass must override with its own implementation.


