# LoanAccount.cs 
Subclass of Account.cs that represents a loan account. 
## Design
### Properties
#### **CreditLimit**
- Maximum amount that can be borrowed.
###** Constructor**
- Has five parameters:
1. **Currency** - currency of the account.
2. **OwnerId** - identifier of the account owner 
3. **CreditLimit** - maximum allowed borrowed amount (must be ≥ 0).
4. **AccountType** - indicate what type of account it is.
5. **Label** - account name.

### Methods
### **CanApply (Transaction)**
* Determines whether the specified transaction can be applied.
### Logic:
* Returns false if the transaction is null or the amount is not positive.
* Always allows deposits and loan repayments.
* Allows withdrawals, loan disbursements, and loan interest charges only if the resulting balance does not fall below the negative credit limit (-CreditLimit).
* Returns false for unsupported transaction types.
