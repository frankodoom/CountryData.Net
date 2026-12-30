# CountryHelper.GetCountries() method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the names of all countries. Use it to fill a drop-down list.

```csharp
public IEnumerable<string> GetCountries();
```

## Returns

The names of all countries.

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

foreach (var name in helper.GetCountries())
{
    Console.WriteLine(name);
}
```

## See also

- [All methods](../README.md)
