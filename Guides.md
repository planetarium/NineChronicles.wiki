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

### How to configure the Testbed
Use the `CreateTestbed` action. The `CreateTestbed` action references [Testbed Data](https://github.com/planetarium/lib9c/tree/development/Lib9c.DevExtensions/Data). 
[Testbed Data](https://github.com/planetarium/lib9c/tree/development/Lib9c.DevExtensions/Data) can be modified directly, but the value can be changed using the `Testbed Tool` in the unity editor.

- Click `Tool/Testbed Tool`

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Testbed_Tool/Testbed_Tool_1.png)


- [TestbedCreateAvatar.json](https://github.com/planetarium/lib9c/blob/development/Lib9c.DevExtensions/Data/TestbedCreateAvatar.json) is linked with a `ScriptableObject`([TestbedCreateAvatar.asset](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/Editor/Testbed/TestbedCreateAvatar.asset)). You can modify [TestbedCreateAvatar.json](https://github.com/planetarium/lib9c/blob/development/Lib9c.DevExtensions/Data/TestbedCreateAvatar.json) by modifying the `ScriptableObject` value and exporting it.

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Testbed_Tool/Testbed_Tool_2.png)


- [TestbedSell.json](https://github.com/planetarium/lib9c/blob/development/Lib9c.DevExtensions/Data/TestbedSell.json) is linked with a `ScriptableObject`([TestbedSell.asset](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/Editor/Testbed/TestbedSell.asset)). You can modify [TestbedSell.json](https://github.com/planetarium/lib9c/blob/development/Lib9c.DevExtensions/Data/TestbedSell.json) by modifying the `ScriptableObject` value and exporting it.

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Testbed_Tool/Testbed_Tool_3.png)


- [TestbedWeeklyArena.json](https://github.com/planetarium/lib9c/blob/development/Lib9c.DevExtensions/Data/TestbedWeeklyArena.json) is linked with a `ScriptableObject`([TestbedWeeklyArena.asset](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/Editor/Testbed/TestbedWeeklyArena.asset)). You can modify [TestbedWeeklyArena.json](https://github.com/planetarium/lib9c/blob/development/Lib9c.DevExtensions/Data/TestbedWeeklyArena.json) by modifying the `ScriptableObject` value and exporting it.

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Testbed_Tool/Testbed_Tool_4.png)


- In the game, click the 4th gear in the lower left corner. click `Create testbed` button

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/Testbed_Tool/Testbed_Tool_5.png)

## ScriptableObject
In Nine Chronicle, some resources and data are managed using [ScriptableObject](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/Resources/ScriptableObject)

### Data

#### UI_Palette
* **Enums** : Palette [ColorType](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/EnumType/ColorType.cs). To set Enum members, first click `Get Enum to List` button to  get [ColorType](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/EnumType/ColorType.cs) second edit, add or delete keywords as ou like. And then click `Apply List to Enum` button
* **Palette** : A palette is a list of colors used by the NineChronicles. palette elements is configured color type and color value
  * Element
    * [ColorType](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/EnumType/ColorType.cs)
    * Color

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/ScriptableObject/ScriptableObject_Palette.png)


#### EventData
* **Enums** : Enums EventType. To set Enum members, first click `Get Enum to List` button to get EventType second edit, add or delete keywords as ou like. And then click `Apply List to Enum` button
* **Default** Event : Default event is used when there is no event
* **Events** : Event list
  * Element
    * Event Type : The type that describes the event
    * Begin Date Time : DateTimeFormat(UTC):MM/dd/ HH:mm:ss _(e.g : 05/10 10:20:30)_
    * End Date Time : DateTimeFormat(UTC):MM/dd/ HH:mm:ss _(e.g : 05/10 11:22:33)_
    * Intro : The sprite used by UI_IntroScreen.prefab
    * Stage Icon : The sprite used by WorldMapStage.prefab
    * Stage Icon Offset : Value to modify step icon coordinates
    * Main BGM : Main lobby bgm. Reference only name of audio clip. Audio is managed by AudioController

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/ScriptableObject/ScriptableObject_EventData.png)

* **Event Container Component** : Components for event production. TWhen an event that matches the type is activated, Gameobject with this component is activated

![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/ScriptableObject/ScriptableObject_EventContainer.png)




### Resource

| Path | Content |
| --- | --- |
|UI_CharacterTitle|![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/ScriptableObject/ScriptableObject_Title.png)|
|UI_ItemViewData|![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/ScriptableObject/ScriptableObject_ItemView.png)|
|UI_OptionTagData|![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/ScriptableObject/ScriptableObject_OptionTag.png)|
|UI_RecipeViewData|![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/ScriptableObject/ScriptableObject_RecipeView.png)|
|VFX_WeaponAura|![](https://github.com/planetarium/NineChronicles/blob/development/docs/wiki/Guides/ScriptableObject/ScriptableObject_WeaponAura.png)|
