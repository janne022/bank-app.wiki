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
- Has seven  parameters:
1. **Currency** - currency of the account.
2.** Balance** - initial account balance.
3. **OwnerId** - identifier of the account owner 
4. **Interest rate**
5. **Minimum balance** 
6. **LastInterestDate**
7. **AllowWithDrawals**
### Methods

### **CanApply (Transaction)**
-Determines if a given transaction can be applied to the account.
### Logic:
* Returns false if the transaction is null or the amount is not positive.
* Always allows deposits.
* Allows withdrawals only if AllowWithdrawals == true and resulting balance stays ≥ MinimumBalance.

### **CalculateInterest (int days)**
* Computes simple interest for days on the current balance using rate/100 * days/365.

### **ApplyInterest (int days)**
* Calculates interest, rounds to 2 decimals (away from zero), books it as a Deposit transaction to the same account, and advances LastInterestDate by days.

