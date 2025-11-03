# CurrencyExchange.cs

The currency exchange class holds the currenct exchange rates, aswell as performs conversions. It also holds methods to be able to check and update those conversion rates. 

## Design

### Decitionary<> _ratesToSEK

Holds all supported `Currency` types as keys, and their conversion rate against base rate (SEK) as values.

### ExchangeToSek

**Parameters:** `Currency` to exchange from and amount (`decimal`). <br>
Finds current exchange rate against base rate (SEK) in Dictionary `_ratesToSEK` and saves it to a new decimal: `exchangeRate`.
Finally returns the transfer amount, divided by `exchangeRate` which will result in a conversion to the base rate (SEK). 

### ExchangeFromSek

**Parameters:** `Currency` to exchange to and amount (`decimal`). <br>
Finds current exchange rate against base rate (SEK) in Dictionary `_ratesToSEK` and saves it to a new decimal: `exchangeRate`.
Finally returns the transfer amount, multiplied by `exchangeRate` which will result in a conversion to the chosen currency.

### UpdateRate
 
**Paramteres:** Chosen `Currency`, new rate (`decimal`) <br>
Method checks so that the chosen currency is not base rate (SEK) and that the chosen amount for the rate is > 0. If it is, it returns `false`. <br>
If passed the checks, the value for the key (Currency) in the Dictionary `_ratesToSek` will be updated to the new rate, and method returns `true`. 

### GetAllRates

Returns a new Dictionary with a copy of all keys & values in `_ratesToSek` Dictionary.

### GetRate

**Parameters:** `Currency` <br>
Returns the value of the selected `Currency` from `_ratesToSek`.
