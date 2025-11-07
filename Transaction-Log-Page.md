# TransactionLogPage.cs

This [[page]] contains a [[Feed|UIComponent: Feed]] which displays all the transactions which have been started in the bank.

## Design

### LoadPage

Contains the same navigation bar as Admin Dashboard. 

Gathers all transactions and adds them into [[FeedColumns|UIComponent: FeedColumn]], which are loaded into a [[Feed|UIComponent: Feed]]. This page displays the actual IDs (`guid`) of the transactions along with the sending and receiving accounts.

If there are no transactions, the [[Feed|UIComponent: Feed]] component is not loaded, instead it loads a [[Text|UIComponent: Text]] component to display an error message.

<img width="1080" height="549" alt="image" src="https://github.com/user-attachments/assets/a7bb92ba-cba1-4df3-aa6c-1a46061e53ce" />

Its [[client|Client Dashboard]] equivalent is the [[Transaction Page|Transaction Page]].