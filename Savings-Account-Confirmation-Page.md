# SavingsAccountConfirmPage.cs
Page displayed after successfully creating a savings account.

# Design

### LoadPage

Override method. Builds a 3×3 `Grid` layout displaying a confirmation message, interest rate, and minimum balance. Adds a centered “Continue” button that triggers the page switch to the `ClientDashboard`.