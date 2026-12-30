# CountryData.Standard documentation

Every method and class in the package has its own page. To install the package and see what it contains, start with the [README](../README.md).

## Methods

Select a method to open its page.

### CountryHelper

| Name | Description |
| --- | --- |
| [GetCountries()](countryhelper/getcountries.md) | Gets the names of all countries. |
| [GetCountryByCode(String)](countryhelper/getcountrybycode.md) | Gets the country with the specified short code, or `null` if there is no match. |
| [GetCountryByCurrencyCode(String)](countryhelper/getcountrybycurrencycode.md) | Gets the countries that use the specified currency code. |
| [GetCountryByPhoneCode(String)](countryhelper/getcountrybyphonecode.md) | Gets the countries that use the specified phone code. |
| [GetCountryData()](countryhelper/getcountrydata.md) | Gets all data for every country. |
| [GetCountryEmojiFlag(String)](countryhelper/getcountryemojiflag.md) | Gets the flag, as an emoji, for the specified short code. |
| [GetCurrencyCodesByCountryCode(String)](countryhelper/getcurrencycodesbycountrycode.md) | Gets the currencies of the country with the specified short code. |
| [GetPhoneCodeByCountryShortCode(String)](countryhelper/getphonecodebycountryshortcode.md) | Gets the phone code of the country with the specified short code, or `null` if there is no match. |
| [GetRegionByCountryCode(String)](countryhelper/getregionbycountrycode.md) | Gets the regions of the country with the specified short code. |

### CountryExtensions

| Name | Description |
| --- | --- |
| [GetCountryCode(String)](countryextensions/getcountrycode.md) | Gets the short code of the country with the specified name, or `null` if there is no match. |

## Classes

| Name | Description |
| --- | --- |
| [Country](classes/country.md) | Represents a country. |
| [Currency](classes/currency.md) | Represents a currency. |
| [Regions](classes/regions.md) | Represents a region of a country. |

> [!IMPORTANT]
> Country and currency codes are case-sensitive: use `GH`, not `gh`. Phone codes need the plus sign: `+233`, not `233`.
