# AccountDefaults.cs 

## Design
### Purpose
The AccountDefaults class centralizes system-wide default settings for:
* Checking accounts
* Savings accounts
* Loan accounts

## Constants 
### Checking Accounts
* CheckingMonthlyFee (decimal) 
- Default monthly maintenance fee.
* CheckingOverdraftLimit (decimal)
- Default overdraft limit.

## Savings Accounts 
* SavingsInterestRate (decimal)
- Default annual interest rate in %.
* SavingsMinimumBalance (decimal)
- Minimum balance required to avoid penalties.
* SavingsAllowWithdrawals (bool)
- Indicates if withdrawals are allowed by default.

## Loan Account 
* LoanInterestRate(decimal)
- Default annual interest rate for loans.
* LoanCreditLimit (decimal)
- Maximum default credit limit.
