# CountryHelper.GetCurrencyCodesByCountryCode(String) method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the currencies of the country with the specified short code. Each `Currency` has a `Code` and a `Name`.

```csharp
public IEnumerable<Currency> GetCurrencyCodesByCountryCode(string shortCode);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code, in capitals. |

## Returns

The currencies of the country. Empty if there is no match.

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

foreach (var currency in helper.GetCurrencyCodesByCountryCode("GH"))
{
    Console.WriteLine($"{currency.Code} {currency.Name}"); // GHS Ghanaian cedi
}
```

## See also

- [Currency class](../classes/currency.md)
- [All methods](../README.md)
