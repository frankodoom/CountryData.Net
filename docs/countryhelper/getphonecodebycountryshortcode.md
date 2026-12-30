# CountryHelper.GetPhoneCodeByCountryShortCode(String) method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the phone code of the country with the specified short code, or `null` if there is no match.

```csharp
public string GetPhoneCodeByCountryShortCode(string shortCode);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code, in capitals. |

## Returns

The phone code, or `null` if there is no match.

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

Console.WriteLine(helper.GetPhoneCodeByCountryShortCode("GH")); // +233
```

## See also

- [All methods](../README.md)
