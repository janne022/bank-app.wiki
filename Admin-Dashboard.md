# AdminDashboard.cs

The main menu seen when logged in as an admin. Contains a welcome message and a navigation bar. 

## Design

### LoadPage

Override method. Creates navbar containing "`Home`", "`Create User`", "`Transactions`" and "`Rates`". These navigates to seperate pages where the admin can make necessary changes. Also displays a welcome message to the admin user. 