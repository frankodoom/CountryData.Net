# CountryHelper.GetCountryEmojiFlag(String) method

**Namespace:** CountryData.Standard<br>
**Package:** [CountryData.Standard](https://www.nuget.org/packages/CountryData.Standard)

Gets the flag, as an emoji, for the specified short code. Windows shows the two letters of the code, because its fonts have no flag emoji.

```csharp
public string GetCountryEmojiFlag(string shortCode);
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `shortCode` | String | The ISO 3166-1 two-letter code. |

## Returns

The flag, as an emoji.

## Example

```csharp
using CountryData.Standard;

var helper = new CountryHelper();

Console.WriteLine(helper.GetCountryEmojiFlag("GH")); // 🇬🇭
```

## See also

- [All methods](../README.md)
