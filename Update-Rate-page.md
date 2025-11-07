# UpdateRatePage.cs

Contains a form that lets the admin user update the current conversion rate for a chosen currency. 

## Design

### LoadPage

Contains same navigation bar as in Admin Dashboard. Contains a form where admin user can input chosen currency and what the new exchange rate towards the base rate (SEK) should be. A button is created that sends the information into the method: `UpdateRateHandler`.

### UpdateRateHandler

Converts the currency and rate strings from the form into an `Enum` and `decimal`. Sends the data into the `UpdateRate` method from _`CurrencyExchange.cs`_, which updates the `Dictionary<>` containing all currency codes and their current rates. When done, returns to Admin Dashboard. 

<img width="1079" height="545" alt="image" src="https://github.com/user-attachments/assets/1eb73bbb-07f7-4c28-9fa7-9c05e038952b" />
