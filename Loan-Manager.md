# LoanManager.cs

Handles all methods for the loan account, and includes a `List<>` of all loans. 

## Design

### DisburseLoan
First validates if loan is possible, and then checks if user has an existing loan account. If it has, creates a new loan for that account. Otherwise creates a new loan account and applies the loan on that new account. Finally creates a loan transaction and applies to the loan account. Method returns the `loan` object. 

### GetOrCreateLoanAccount
When user asks to take a loan, this method checks if it has any loan accounts to connect the loan to. If it has, it returns that loan account. If no loan account exists, creates a new one and adds it to the users account list. 

### ValidateLoanLimit
Checks total balance and existing debt of all accounts connected to a `User`. If User is trying to take a loan that is > 5 times the total current balance, method returns `false` (User is not permitted to loan that amount). Otherwise returns `true`. 

### CreateLoanTransaction
With a chosen `decimal` amount, create a new transaction and withdraw from the loan account, thus reducing the loan amount. 


### CalcculateMonthlyPayment userId `string`, months `int`: return decimal
Calculates a loan’s fixed monthly payment using the amortization formula.