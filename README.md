<p align="center">
  <img src="Assets/banner.png" width="100%" alt="CountryData.Net: offline country and region data for .NET">
</p>

# CountryData.Net library for .NET

**CountryData.Net** is an open-source .NET library that puts the world's country data inside your application: names, regions, ISO codes, phone codes, currencies and flags. Use it for sign-up forms, address pages, phone number fields and reports.

[Source code](src/CountryData.Standard) | [Package (NuGet)](https://www.nuget.org/packages/CountryData.Standard) | [Documentation](docs/README.md) | [Samples](sample)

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

## Getting started

### Install the package

Install the library with [NuGet](https://www.nuget.org/packages/CountryData.Standard):

```dotnetcli
dotnet add package CountryData.Standard
```

### Prerequisites

Any project that runs on one of these platforms:

| Platform | Version |
| --- | --- |
| .NET | 5 or later, including 9, 10 and 11 |
| .NET Core | 2.0 or later |
| .NET Framework | 4.6.1 or later |

### Create the helper

`CountryHelper` loads all the data once, so create one and reuse it.

```csharp
using CountryData.Standard;

var helper = new CountryHelper();
```

## Key concepts

The package contains this data:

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

Select a method to open its documentation.

### CountryHelper

| Name | Description |
| --- | --- |
| [GetCountries()](docs/countryhelper/getcountries.md) | Gets the names of all countries. |
| [GetCountryByCode(String)](docs/countryhelper/getcountrybycode.md) | Gets the country with the specified short code, or `null` if there is no match. |
| [GetCountryByCurrencyCode(String)](docs/countryhelper/getcountrybycurrencycode.md) | Gets the countries that use the specified currency code. |
| [GetCountryByPhoneCode(String)](docs/countryhelper/getcountrybyphonecode.md) | Gets the countries that use the specified phone code. |
| [GetCountryData()](docs/countryhelper/getcountrydata.md) | Gets all data for every country. |
| [GetCountryEmojiFlag(String)](docs/countryhelper/getcountryemojiflag.md) | Gets the flag, as an emoji, for the specified short code. |
| [GetCurrencyCodesByCountryCode(String)](docs/countryhelper/getcurrencycodesbycountrycode.md) | Gets the currencies of the country with the specified short code. |
| [GetPhoneCodeByCountryShortCode(String)](docs/countryhelper/getphonecodebycountryshortcode.md) | Gets the phone code of the country with the specified short code, or `null` if there is no match. |
| [GetRegionByCountryCode(String)](docs/countryhelper/getregionbycountrycode.md) | Gets the regions of the country with the specified short code. |

### CountryExtensions

| Name | Description |
| --- | --- |
| [GetCountryCode(String)](docs/countryextensions/getcountrycode.md) | Gets the short code of the country with the specified name, or `null` if there is no match. |

The [documentation](docs/README.md) also describes the [`Country`](docs/classes/country.md), [`Currency`](docs/classes/currency.md) and [`Regions`](docs/classes/regions.md) classes that these methods return.

## Examples

The examples use the `helper` from [Create the helper](#create-the-helper).

> [!IMPORTANT]
> Country and currency codes are case-sensitive: use `GH`, not `gh`. Phone codes need the plus sign: `+233`, not `233`.

### List the regions of a country

```csharp
foreach (var region in helper.GetRegionByCountryCode("GH"))
{
    Console.WriteLine(region.Name);
}
```

### Find a country's currency

```csharp
foreach (var currency in helper.GetCurrencyCodesByCountryCode("GH"))
{
    Console.WriteLine($"{currency.Code} {currency.Name}"); // GHS Ghanaian cedi
}
```

### Query the data with LINQ

```csharp
var mostRegions = helper.GetCountryData()
    .OrderByDescending(country => country.Regions.Count)
    .Take(5)
    .Select(country => country.CountryName);
```

### Use it in ASP.NET Core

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
