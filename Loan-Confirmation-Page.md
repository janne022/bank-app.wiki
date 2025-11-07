# LoanConfirmPage.cs

Page displayed after a loan has been successfully created or approved

## Design

### LoadPage

Override method. Builds a 3×3 `Grid` layout containing a title (“Loan Confirmed”), loan details (interest rate and monthly payment), and a navigation bar with a Continue button that returns the user to the `ClientDashboard page`.