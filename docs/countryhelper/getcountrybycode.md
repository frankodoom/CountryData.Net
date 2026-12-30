# CountryHelper.GetCountryByCode(String) method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the country with the specified short code, or `null` if there is no match. Returns one `Country`, with its name, phone code, flag, currencies and regions.

```csharp
public Country GetCountryByCode(string shortCode);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code, in capitals. |

## Returns

The country, or `null` if there is no match.

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

var ghana = helper.GetCountryByCode("GH");

Console.WriteLine(ghana.CountryName); // Ghana
Console.WriteLine(ghana.PhoneCode);   // +233
```

## See also

- [Country class](../classes/country.md)
- [All methods](../README.md)
