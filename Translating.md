# Translating

Thank you for making translation contributions to ReplayBook! Any help - including partial translations - is appreciated!

| **Language**           | **Missing lines** | **Contributor(s)** |
|--------------------|--------------------|-------------|
| Chinese Simplified - 简体中文 | <fx-zh-Hans>29</fx-zh-Hans> | "ASTWY", "awter", "JerryLiew", "RichardNewb1e", "magcicada"  |
| Chinese Traditional - 繁體中文 | <fx-zh-Hant>29</fx-zh-Hant> | "N/A", "RichardNewb1e" |
| French - Français | <fx-fr>2</fx-fr> | "grog12", "Nokatir", "gzordrai" |
| German - Deutsch | <fx-de>66</fx-de> | "FlorianHugCH", "xXLaokoonXx" |
| Portuguese - Português | <fx-pt>32</fx-pt> | "feikname", "TroniPM" |
| Russian - русский | <fx-ru>7</fx-ru> | "xnorxnorxnorxnor" |
| Spanish - Español | <fx-es>107</fx-es> | "Catinaxo" |
| Turkish - Türkçe | <fx-tr>29</fx-tr> | "electrogu" |

Table lasted updated: <updated>2025-01-11T05:42:35.860740Z</updated>

See the status of translations on the [Translation Status](https://github.com/fraxiinus/ReplayBook/wiki/Translation-Status) page.

## Getting started

Create your fork of this repository by pressing the Fork button on the top of the repository page. This will create a copy of everything for you to edit.

All the text displayed by ReplayBook is contained in one strings file: `ReplayBook/src/Rofl.UI.Main/Resources/Strings/en.xaml`. The file is in XML format, so the text that would need to be translated is between the two tags.

For example, here is how it would look translating a single value:

```xml
<string:String x:Key="KeyValue">Hello World!</string:String>
```

```xml
<string:String x:Key="KeyValue">你好世界</string:String>
```

It is important to keep the `x:Key` value untouched as ReplayBook uses that to find the text value. 
There also might be special characters in the strings, if you come across one, just translate around that character. Special characters in strings are usually used for string replacement in the program.

I recommend you create a copy of the strings file and add the language you are translating to the filename. e.g: `en.xml` -> `zh_Hans.xml`. Take a look at these [language codes](https://www.w3schools.com/tags/ref_language_codes.asp) to use in the filename.

### Using the compare-strings tool

The compare-strings tool makes it easy to see which strings are missing in a language. It works on the principle that if a string is not translated in a language, it will exist in `en.xml` but not `language-you-are-translating.xml`.

To run the tool, you need Python installed on the system.

Open a new CMD or PowerShell window and change directory to the '**scripts**' folder:

```powershell
python "compare-strings.py" `
    ..\Rofl.UI.Main\Resources\Strings `
    ..\Rofl.UI.Main\Resources\Strings\en.xaml
```

By default the tool returns a summary which contains the each translation status as a fraction. You can request different formats using the `-format` argument. To get a JSON object of all missing values, use `-format json` like this:

```powershell
python "compare-strings.py" `
    -format json
    ..\Rofl.UI.Main\Resources\Strings `
    ..\Rofl.UI.Main\Resources\Strings\en.xaml
```

To get a complete table of all values, use the `-format csv` option:

```powershell
python "compare-strings.py" `
    -format csv
    ..\Rofl.UI.Main\Resources\Strings `
    ..\Rofl.UI.Main\Resources\Strings\en.xaml
```

## Pushing your contribution

Once you are finished with your contribution and have committed it into your fork on GitHub. Be sure to delete any keys that were not translated, as that makes future translating easier. Create a new [Pull Request](https://github.com/fraxiinus/ReplayBook/pulls) to request to have your contribution added to ReplayBook.
