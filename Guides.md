## Font assets
Preparing font assets for translation

### Directory related to Font assets
| Path | Content |
| --- | --- |
| nekoyume/Assets/Font/TTF | Contains TTF or OTF files |
| nekoyume/Assets/Font/CharacterFiles | Contains a file containing the hex range of characters extracted from the translation csv file |
| nekoyume/Assets/Resources/Font/SDF | Contains SDF assets for use in the game. |
| nekoyume/Assets/Resources/Font/Materials | Contains material assets expanded from each SDF asset. |
| nekoyume/Assets/Resources/L10nSettings | Contains the configuration ScriptableObject for switching SDF assets and materials. |

### Font assets update guide

#### Prepare a font file
- Font files use TTF or OTF files.

#### Prepare a text file.
- When you click `Generate Unicode Hex Range Files` menu, A character file is created in the folder referring to [LanguageType](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/L10n/LanguageType.cs)

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Font_Asset/Font_Asset_1.png)


![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Font_Asset/Font_Asset_2.png)

#### Build SDF assets

- Click `Font Asset Creator`

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Font_Asset/Font_Asset_3.png)


- Set options by referring to [LanguageType]
(https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/L10n/LanguageType.cs) 
```
E.g
/// font file: Assets/Font/TTF/PoorStory-Regular.ttf
/// font asset file: Assets/Resources/Font/SDF/English SDF.asset
///     - Sampling Font Size: 80
///     - Padding: 9
///     - Packing Method: Fast
///     - Atlas Resolution: 1024x1024
///     - Character Set: Unicode Range (Hex)
///     - Character File: Assets/Font/CharacterFiles/English-unicode-hex-range-01.txt
///     - Render Mode: SDFAA
///     - Get Kerning Pairs: true
```
- The important thing is to set the `Character Set` to `Unicode Range (Hex)`, open the character file suitable for the language, copy the whole, and paste it into the `Character Sequence (Hex)` area.


- Fill in the values as follows

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Font_Asset/Font_Asset_4.png)


- Then click `Generate Font Atlas` button.

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Font_Asset/Font_Asset_5.png)


- Click the `Save as...` button.
- Select the SDF asset to overwrite _(e.g : nekoyume/Assets/Resources/Font/SDF/English SDF)_
- That's all

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Font_Asset/Font_Asset_6.png)

## Testbed Tool
Testbed configuration tool. Currently, it only has the `Stuff The Shop` function. 

### Stuff The Shop
Use the `CreateTestbed` action. The `CreateTestbed` action references `TestbedSell.json`. `TestbedSell.json` can be modified directly, but the value can be changed using the `Testbed Tool` in the unity editor.

```
`TestbedSell.json` path : C:\Users\{username}\AppData\Roaming\planetarium\testbed\
```

- Click `Tool/Testbed Tool`

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Testbed_Tool/Testbed_Tool_1.png)


- `TestbedSell.json` is linked with a `ScriptableObject`(TestbedSell.asset). You can modify `TestbedSell.json` by modifying the `ScriptableObject` value and exporting it.

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Testbed_Tool/Testbed_Tool_2.png)