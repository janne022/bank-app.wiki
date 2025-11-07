# Loan.cs

Includes properties and constructor to create a new loan, as well as methods to calculate, apply and pay interest.

## Design

### Properties
* **`Guid` LoanId:** Unique Id for the loan object
* **`string` UserId:** Unique Id for the user that owns the loan
* **`decimal` Principal:** The original borrowed amount 
* **`decimal` OutstandingPrincipal:** Amount left to be paid 
* **`decimal` AccruedInterest:** Total amount of interest paid 
* **`decimal` AnnualRate:** The annual interest rate 
* **`DateTime` LastAccrualDate:** Last time interest was applied

### Constructor
Creates a Loan object using `string` userId, `decimal` principal, `decimal` annualRate and `DateTime` startdate. Other properties data will be automatically set. 

### CalculateInterest
Calculates how much interest has accumulated over a given number of days. 

### ApplyInterest
Updates the loan by calculating and adding any interest that has accumulated since the last time interest was applied. Resets `LastAccrualDate` to current date. 

### ApplyPayment
Takes in an amount in decimal as parameter, and uses this amount to pay off the loan. First pays of interest before paying the principal. 
