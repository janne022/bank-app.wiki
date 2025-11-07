# SavingsAccount.cs 
Subclass of Account.cs that represents a savings account. 
## Design
### Properties
#### **InterestRate**
- Annual interest rate in percent.
#### **MinimumBalance**
- Minimum required balance.
#### **LastInterestDate**
- Date when interest was last applied.
#### **AllowWithdrawals**
- Whether withdrawals are permitted. 
###** Constructor**
- Has nine parameters:
1. **Currency** - currency of the account.
2. **Balance** - initial account balance.
3. **OwnerId** - identifier of the account owner 
4. **Interest rate** -  the interest rate applied to the savings account.
5. **Minimum balance** - the minimum balance required.
6. **LastInterestDate** - last date when interest was applied.
7. **AllowWithdrawals** -  value indicating whether withdrawals are allowed for this account.
8. **AccountType** - indicate what type of account it is.
9. **Label** - account name.
### Methods

### **CanApply (Transaction)**
* Determines if a given transaction can be applied to the account.
### Logic:
* Returns false if the transaction is null or the amount is not positive.
* Always allows deposits.
* Allows withdrawals only if AllowWithdrawals == true and resulting balance stays ≥ MinimumBalance.

### **CalculateInterest (int days)**
### Logic:
* Computes simple interest for days on the current balance using rate/100 * days/365.
* Returns 0 if Balance <= 0 or InterestRate <= 0.

### **ApplyInterest (int days)**
### Logic:
* If days <= 0, does nothing.
* Calculates interest, rounds to 2 decimals (away from zero), books it as a Deposit transaction to the same account, and advances LastInterestDate by days.
* If calculated interest <= 0, does nothing.

