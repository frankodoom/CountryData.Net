# CountryHelper.GetCountryByCurrencyCode(String) method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the countries that use the specified currency code. The result is empty if no country uses the currency.

```csharp
public IEnumerable<Country> GetCountryByCurrencyCode(string currencyCode);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `currencyCode` | String | The ISO 4217 currency code, in capitals. |

## Returns

The countries that use the currency. Empty if there is no match.

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

foreach (var country in helper.GetCountryByCurrencyCode("EUR"))
{
    Console.WriteLine(country.CountryName);
}
```

## See also

- [Country class](../classes/country.md)
- [All methods](../README.md)
