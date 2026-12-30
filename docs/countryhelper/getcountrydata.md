# CountryHelper.GetCountryData() method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets all data for every country. Query it with LINQ when no other method fits.

```csharp
public IEnumerable<Country> GetCountryData();
```

## Returns

Every country with all its data.

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

var mostRegions = helper.GetCountryData()
    .OrderByDescending(country => country.Regions.Count)
    .Take(5)
    .Select(country => country.CountryName);
```

## See also

- [Country class](../classes/country.md)
- [All methods](../README.md)
