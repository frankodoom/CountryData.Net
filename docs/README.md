# CountryData.Standard documentation

This page describes every method and class in the package. To install the package and see what it contains, start with the [README](../README.md).

## Methods

Select a method to go to its description.

### CountryHelper methods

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

### CountryExtensions methods

| Name | Description |
| --- | --- |
| [GetCountryCode(String)](#getcountrycode) | Gets the short code of the country with the specified name, or `null` if there is no match. |

## CountryHelper

Provides methods to get country data, regions, flags, phone codes and currencies. It loads all the data when it is created, so create one and reuse it. The examples on this page use this `helper`:

```csharp
using CountryData.Standard;

var helper = new CountryHelper();
```

> [!IMPORTANT]
> Country and currency codes are case-sensitive: use `GH`, not `gh`. Phone codes need the plus sign: `+233`, not `233`.

### GetCountries

Gets the names of all countries. Use it to fill a drop-down list.

```csharp
public IEnumerable<string> GetCountries();
```

**Returns**

The names of all countries.

**Example**

```csharp
foreach (var name in helper.GetCountries())
{
    Console.WriteLine(name);
}
```

### GetCountryByCode

Gets the country with the specified short code, or `null` if there is no match. Returns one `Country`, with its name, phone code, flag, currencies and regions.

```csharp
public Country GetCountryByCode(string shortCode);
```

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code, in capitals. |

**Returns**

The country, or `null` if there is no match.

**Example**

```csharp
var ghana = helper.GetCountryByCode("GH");

Console.WriteLine(ghana.CountryName); // Ghana
Console.WriteLine(ghana.PhoneCode);   // +233
```

### GetCountryByCurrencyCode

Gets the countries that use the specified currency code. The result is empty if no country uses the currency.

```csharp
public IEnumerable<Country> GetCountryByCurrencyCode(string currencyCode);
```

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| `currencyCode` | String | The ISO 4217 currency code, in capitals. |

**Returns**

The countries that use the currency. Empty if there is no match.

**Example**

```csharp
foreach (var country in helper.GetCountryByCurrencyCode("EUR"))
{
    Console.WriteLine(country.CountryName);
}
```

### GetCountryByPhoneCode

Gets the countries that use the specified phone code. Some countries share a phone code, so this can return more than one. The result is empty if there is no match.

```csharp
public IEnumerable<Country> GetCountryByPhoneCode(string phoneCode);
```

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| `phoneCode` | String | The phone code, including the plus sign. |

**Returns**

The countries that use the phone code. Empty if there is no match.

**Example**

```csharp
foreach (var country in helper.GetCountryByPhoneCode("+233"))
{
    Console.WriteLine(country.CountryName); // Ghana
}
```

### GetCountryData

Gets all data for every country. Query it with LINQ when no other method fits.

```csharp
public IEnumerable<Country> GetCountryData();
```

**Returns**

Every country with all its data.

**Example**

```csharp
var mostRegions = helper.GetCountryData()
    .OrderByDescending(country => country.Regions.Count)
    .Take(5)
    .Select(country => country.CountryName);
```

### GetCountryEmojiFlag

Gets the flag, as an emoji, for the specified short code. Windows shows the two letters of the code, because its fonts have no flag emoji.

```csharp
public string GetCountryEmojiFlag(string shortCode);
```

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code. |

**Returns**

The flag, as an emoji.

**Example**

```csharp
Console.WriteLine(helper.GetCountryEmojiFlag("GH")); // 🇬🇭
```

### GetCurrencyCodesByCountryCode

Gets the currencies of the country with the specified short code. Each `Currency` has a `Code` and a `Name`.

```csharp
public IEnumerable<Currency> GetCurrencyCodesByCountryCode(string shortCode);
```

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code, in capitals. |

**Returns**

The currencies of the country. Empty if there is no match.

**Example**

```csharp
foreach (var currency in helper.GetCurrencyCodesByCountryCode("GH"))
{
    Console.WriteLine($"{currency.Code} {currency.Name}"); // GHS Ghanaian cedi
}
```

### GetPhoneCodeByCountryShortCode

Gets the phone code of the country with the specified short code, or `null` if there is no match.

```csharp
public string GetPhoneCodeByCountryShortCode(string shortCode);
```

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code, in capitals. |

**Returns**

The phone code, or `null` if there is no match.

**Example**

```csharp
Console.WriteLine(helper.GetPhoneCodeByCountryShortCode("GH")); // +233
```

### GetRegionByCountryCode

Gets the regions of the country with the specified short code. Throws `ArgumentNullException` if there is no country with that code.

```csharp
public List<Regions> GetRegionByCountryCode(string shortCode);
```

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code, in capitals. |

**Returns**

The regions of the country.

**Exceptions**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | There is no country with the specified short code. |

**Example**

```csharp
foreach (var region in helper.GetRegionByCountryCode("GH"))
{
    Console.WriteLine(region.Name);
}
```

## CountryExtensions

Provides a method to find a country's code from its name.

### GetCountryCode

Gets the short code of the country with the specified name, or `null` if there is no match. This method is on the `CountryExtensions` class. Upper and lower case are treated the same.

```csharp
public string GetCountryCode(string countryName);
```

**Parameters**

| Name | Type | Description |
| --- | --- | --- |
| `countryName` | String | The name of the country, in upper or lower case. |

**Returns**

The ISO 3166-1 two-letter code, or `null` if there is no match.

**Exceptions**

| Exception | When |
| --- | --- |
| `ArgumentNullException` | `countryName` is `null`. |

**Example**

```csharp
using var extensions = new CountryExtensions();

Console.WriteLine(extensions.GetCountryCode("Ghana")); // GH
```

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
