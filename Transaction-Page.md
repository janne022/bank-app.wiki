# TransactionPage.cs

This [[page]] contains a [[Feed|UIComponent: Feed]] which displays all the transactions relevant to the currently logged in client.

## Design

### LoadPage

Contains the same navigation bar as Client Dashboard. 

Gathers all transactions and adds them into [[FeedColumns|UIComponent: FeedColumn]], which are loaded into a [[Feed|UIComponent: Feed]]. This page displays the names of the account holders.

If there are no transactions, the [[Feed|UIComponent: Feed]] component is not loaded, instead it loads a [[Text|UIComponent: Text]] component to display an error message.


<img width="1071" height="546" alt="image" src="https://github.com/user-attachments/assets/4965cd14-d350-4c08-b869-67b6539b9ac0" />

Its [[admin|Admin Dashboard]] equivalent is the [[Transaction Log Page|Transaction Log Page]].