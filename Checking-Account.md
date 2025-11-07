# CheckingAccount.cs 
Subclass of Account.cs that represents a checking account. 
## Design
### Properties
#### **MonthlyFee**
- The fee charged every month for maintaining the account.
#### **OverdraftLimit**
- The maximum allowed negative balance (how far the account can go below zero)..
###** Constructor**
- Has seven parameters:

1. **Currency** - currency of the account.
2. **Balance** - initial account balance.
3. **OwnerId** - identifier of the account owner 
4. **MontlyFee** - monthly maintenance fee.
5. **OverdragtLimit** - maximum negative balance allowed.
6. **AccountType** - indicate what type of account it is.
7. **Label** - account name.


### Methods
### **CanApply (Transaction)**
- Determines if a given transaction can be applied to the account.
### Logic:
* Returns false if the transaction is null or the amount is not positive.
* Always allows deposits.
* Allows withdrawals only if the resulting balance does not exceed the overdraft limit.
