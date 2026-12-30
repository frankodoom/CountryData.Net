<p align="center">
  <img src="Assets/banner.png" width="100%" alt="CountryData.Net: offline country and region data for .NET">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-you-get">What you get</a> ·
  <a href="#methods">Methods</a> ·
  <a href="#classes">Classes</a> ·
  <a href="#how-to-use-each-method">Examples</a> ·
  <a href="#aspnet-core">ASP.NET Core</a> ·
  <a href="#samples">Samples</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

**CountryData.Net** is an open-source .NET library that puts the world's country data inside your application: names, regions, ISO codes, phone codes, currencies and flags. Use it for sign-up forms, address pages, phone number fields and reports.

| Package | Version | Downloads | Code coverage | License |
| --- | --- | --- | --- | --- |
| [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard) | [![NuGet version](https://img.shields.io/nuget/v/CountryData.Standard?label=nuget&labelColor=0D162B&color=0066FF)](https://www.nuget.org/packages/CountryData.Standard) | [![NuGet downloads](https://img.shields.io/nuget/dt/CountryData.Standard?labelColor=0D162B&color=0066FF)](https://www.nuget.org/packages/CountryData.Standard) | [![Code coverage](https://img.shields.io/codecov/c/github/frankodoom/CountryData.Net/development?labelColor=0D162B)](https://codecov.io/github/frankodoom/CountryData.Net) | [MIT](LICENSE) |

- **Works offline.** The data ships inside the package. No HTTP calls, no API keys, no rate limits.
- **Simple to use.** Create a `CountryHelper` and ask it for what you need.
- **Runs almost anywhere.** Use it in web, console, desktop and mobile apps, on modern .NET and .NET Framework.
- **Ready for LINQ.** Get every country as a collection and filter it your own way.

```csharp
using CountryData.Standard;

var helper = new CountryHelper();
var ghana = helper.GetCountryByCode("GH");

Console.WriteLine($"{ghana.CountryFlag} {ghana.CountryName} {ghana.PhoneCode}");
// 🇬🇭 Ghana +233
```

## Quick start

**1. Install the package.**

```sh
dotnet add package CountryData.Standard
```

**2. Create the helper.** It loads all the data once, so create one and reuse it.

```csharp
using CountryData.Standard;

var helper = new CountryHelper();
```

**3. Ask for what you need.** Every method is in the [table below](#methods).

```csharp
var phoneCode = helper.GetPhoneCodeByCountryShortCode("GH"); // +233
```

### Supported platforms

| Platform | Version |
| --- | --- |
| .NET | 5 or later, including 9, 10 and 11 |
| .NET Core | 2.0 or later |
| .NET Framework | 4.6.1 or later |

## What you get

| Data | Coverage | Example |
| --- | --- | --- |
| Countries and territories | 248 | Ghana |
| Regions | 4,446 | Ashanti |
| Country codes | ISO 3166-1 alpha-2 | `GH` |
| Phone codes | Every country | `+233` |
| Currencies | 155 ISO 4217 codes | `GHS`, Ghanaian cedi |
| Flags | Every country, as emoji | 🇬🇭 |

See the [full list of countries](CountryData/CountryDetails.md).

## Methods

Select a method to see how to use it.

### CountryHelper

| Name | Description |
| --- | --- |
| [GetCountries()](#getcountries) | Gets the names of all countries. |
| [GetCountryByCode(String)](#getcountrybycode) | Gets the country with the specified short code, or `null` if there is no match. |
| [GetCountryByCurrencyCode(String)](#getcountrybycurrencycode) | Gets the countries that use the specified currency code. |
| [GetCountryByPhoneCode(String)](#getcountrybyphonecode) | Gets the countries that use the specified phone code. |
| [GetCountryData()](#getcountrydata) | Gets all data for every country. |
| [GetCountryEmojiFlag(String)](#getcountryemojiflag) | Gets the flag, as an emoji, for the specified short code. |
| [GetCurrencyCodesByCountryCode(String)](#getcurrencycodesbycountrycode) | Gets the currencies of the country with the specified short code. |
| [GetPhoneCodeByCountryShortCode(String)](#getphonecodebycountryshortcode) | Gets the phone code of the country with the specified short code, or `null` if there is no match. |
| [GetRegionByCountryCode(String)](#getregionbycountrycode) | Gets the regions of the country with the specified short code. |

### CountryExtensions

| Name | Description |
| --- | --- |
| [GetCountryCode(String)](#getcountrycode) | Gets the short code of the country with the specified name, or `null` if there is no match. |

## Classes

These are the objects the methods return.

### Country

Represents a country.

| Property | Type | Description |
| --- | --- | --- |
| CountryFlag | String | The flag, as an emoji. |
| CountryName | String | The name of the country. |
| CountryShortCode | String | The ISO 3166-1 two-letter code. |
| Currency | List&lt;Currency&gt; | The currencies the country uses. |
| PhoneCode | String | The phone code, including the plus sign. |
| Regions | List&lt;Regions&gt; | The regions of the country. |

### Currency

Represents a currency.

| Property | Type | Description |
| --- | --- | --- |
| Code | String | The ISO 4217 currency code. |
| Name | String | The name of the currency. |

### Regions

Represents a region of a country.

| Property | Type | Description |
| --- | --- | --- |
| Name | String | The name of the region. |
| ShortCode | String | The code of the region. It is `null` or empty if the region has none. |

## How to use each method

The examples use the `helper` from the [quick start](#quick-start).

> [!IMPORTANT]
> Country and currency codes are case-sensitive: use `GH`, not `gh`. Phone codes need the plus sign: `+233`, not `233`.

### GetCountries

Gets the names of all countries. Use it to fill a drop-down list.

```csharp
foreach (var name in helper.GetCountries())
{
    Console.WriteLine(name);
}
```

### GetCountryByCode

Gets the country with the specified short code, or `null` if there is no match. Returns one `Country`, with its name, phone code, flag, currencies and regions.

```csharp
var ghana = helper.GetCountryByCode("GH");

Console.WriteLine(ghana.CountryName); // Ghana
Console.WriteLine(ghana.PhoneCode);   // +233
```

### GetCountryByCurrencyCode

Gets the countries that use the specified currency code. The result is empty if no country uses the currency.

```csharp
foreach (var country in helper.GetCountryByCurrencyCode("EUR"))
{
    Console.WriteLine(country.CountryName);
}
```

### GetCountryByPhoneCode

Gets the countries that use the specified phone code. Some countries share a phone code, so this can return more than one. The result is empty if there is no match.

```csharp
foreach (var country in helper.GetCountryByPhoneCode("+233"))
{
    Console.WriteLine(country.CountryName); // Ghana
}
```

### GetCountryData

Gets all data for every country. Query it with LINQ when no other method fits.

```csharp
var mostRegions = helper.GetCountryData()
    .OrderByDescending(country => country.Regions.Count)
    .Take(5)
    .Select(country => country.CountryName);
```

### GetCountryEmojiFlag

Gets the flag, as an emoji, for the specified short code. Windows shows the two letters of the code, because its fonts have no flag emoji.

```csharp
Console.WriteLine(helper.GetCountryEmojiFlag("GH")); // 🇬🇭
```

### GetCurrencyCodesByCountryCode

Gets the currencies of the country with the specified short code. Each `Currency` has a `Code` and a `Name`.

```csharp
foreach (var currency in helper.GetCurrencyCodesByCountryCode("GH"))
{
    Console.WriteLine($"{currency.Code} {currency.Name}"); // GHS Ghanaian cedi
}
```

### GetPhoneCodeByCountryShortCode

Gets the phone code of the country with the specified short code, or `null` if there is no match.

```csharp
Console.WriteLine(helper.GetPhoneCodeByCountryShortCode("GH")); // +233
```

### GetRegionByCountryCode

Gets the regions of the country with the specified short code. Throws `ArgumentNullException` if there is no country with that code.

```csharp
foreach (var region in helper.GetRegionByCountryCode("GH"))
{
    Console.WriteLine(region.Name);
}
```

### GetCountryCode

Gets the short code of the country with the specified name, or `null` if there is no match. This method is on the `CountryExtensions` class. Upper and lower case are treated the same.

```csharp
using var extensions = new CountryExtensions();

Console.WriteLine(extensions.GetCountryCode("Ghana")); // GH
```

## ASP.NET Core

Register the helper once as a singleton, then use it in your endpoints:

```csharp
using CountryData.Standard;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<CountryHelper>();

var app = builder.Build();

app.MapGet("/countries/{code}", (string code, CountryHelper helper) =>
    helper.GetCountryByCode(code.ToUpperInvariant()) is { } country
        ? Results.Ok(country)
        : Results.NotFound());

app.Run();
```

## Samples

| Sample | What it shows |
| --- | --- |
| [Console](sample/CountryData.Sample.Console) | Read and print country data |
| [Web API](sample/CountryData.Sample.Web.API) | Return country data from an ASP.NET Core API |
| [Blazor](sample/CountryData.Sample.Blazor) | Use country data in a Blazor app |
| [.NET MAUI](sample/CountryData.Sample.MAUI) | Show country data in a mobile and desktop app |

## Troubleshooting

| Problem | What to do |
| --- | --- |
| A country lookup returns `null` | Use the two-letter code in capitals: `GH`, not `gh` or `Ghana` |
| `GetCountryByPhoneCode` returns nothing | Include the plus sign: `+233`, not `233` |
| `GetRegionByCountryCode` throws `ArgumentNullException` | Check the code first with `GetCountryByCode` |
| A flag shows as two letters | Windows fonts have no flag emoji. Use an image, or a font that has them |

## Contributing

Bug reports, fixes and data corrections are welcome. Read the [contributing guide](CONTRIBUTING.md) before you open a pull request, and follow the [code of conduct](CODE_OF_CONDUCT.md).

## License

CountryData.Net is released under the [MIT license](LICENSE).
