# CountryHelper.GetRegionByCountryCode(String) method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the regions of the country with the specified short code. Throws `ArgumentNullException` if there is no country with that code.

```csharp
public List<Regions> GetRegionByCountryCode(string shortCode);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code, in capitals. |

## Returns

The regions of the country.

## Exceptions

| Exception | When |
| --- | --- |
| `ArgumentNullException` | There is no country with the specified short code. |

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

foreach (var region in helper.GetRegionByCountryCode("GH"))
{
    Console.WriteLine(region.Name);
}
```

## See also

- [Regions class](../classes/regions.md)
- [All methods](../README.md)
