# CheckingAccountConfirmPage.cs

Page displayed after successfully creating a checking account.

## Design

### LoadPage

Override method. Builds a 3×3 `Grid` layout displaying a title (“Checking Account”), a confirmation message, and the user’s balance. Adds a centered Continue button that triggers a page switch to the `ClientDashboard`.