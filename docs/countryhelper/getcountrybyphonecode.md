# CountryHelper.GetCountryByPhoneCode(String) method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the countries that use the specified phone code. Some countries share a phone code, so this can return more than one. The result is empty if there is no match.

```csharp
public IEnumerable<Country> GetCountryByPhoneCode(string phoneCode);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `phoneCode` | String | The phone code, including the plus sign. |

## Returns

The countries that use the phone code. Empty if there is no match.

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

foreach (var country in helper.GetCountryByPhoneCode("+233"))
{
    Console.WriteLine(country.CountryName); // Ghana
}
```

## See also

- [Country class](../classes/country.md)
- [All methods](../README.md)
