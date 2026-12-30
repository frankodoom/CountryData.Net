# CountryExtensions.GetCountryCode(String) method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the short code of the country with the specified name, or `null` if there is no match. This method is on the `CountryExtensions` class. Upper and lower case are treated the same.

```csharp
public string GetCountryCode(string countryName);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `countryName` | String | The name of the country, in upper or lower case. |

## Returns

The ISO 3166-1 two-letter code, or `null` if there is no match.

## Exceptions

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `countryName` is `null`. |

## Example

```csharp
using CountryData.Standard;

using var extensions = new CountryExtensions();

Console.WriteLine(extensions.GetCountryCode("Ghana")); // GH
```

## See also

- [All methods](../README.md)
