## Sorting Layer
NineChronicles GameObjects are sorted based on the [Sorting Layer](https://docs.unity3d.com/2021.1/Documentation/Manual/class-TagManager.html).

### NineChronicles sorting layer list
- InGameBackground
- InGameBackgroundVFX
- Character
- CharacterVFX
- InGameForeground
- InGameForegroundVFX
- [UI](#Sorting-Layer---UI)
- VFX
- [SystemUI](#Sorting-Layer---SystemUI)

## UI
UI is managed by `Canvas` in [Game.unity](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scenes/Game.unity) scene. UI uses two sorting layers, and there are detailed layers below them.

#### Sorting Layer - UI
| Name | Order |
| --- | --- |
| Hud | 0 |
| Widget | 10 |
| StaticLayer | 20 |
| Popup | 30 |
| Animation | 40 |
| Tooltip | 50 |
| TutorialMask | 60 |
| Screen | 70 |

#### Sorting Layer - SystemUI
| Name | Order |
| --- | --- |
| System | 0 |
| Development	| 10 |

### Widget
UI is managed with [widget](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/UI/Widget/Base/Widget.cs).
A [widget](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/UI/Widget/Base/Widget.cs) belongs to a layer with the same name as the [WidgetType](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/EnumType/WidgetType.cs).

| WidgetType | Layer Name | Sorting Layer |
| --- | --- | --- |
| Hud |  Hud | [UI](#Sorting-Layer---UI) |
| Widget | Widget | [UI](#Sorting-Layer---UI) |
| StaticLayer | StaticLayer | [UI](#Sorting-Layer---UI) |
| Popup | Popup | [UI](#Sorting-Layer---UI) |
| Animation | Animation | [UI](#Sorting-Layer---UI) |
| Tooltip | Tooltip | [UI](#Sorting-Layer---UI) |
| TutorialMask | TutorialMask | [UI](#Sorting-Layer---UI) |
| Screen | Screen | [UI](#Sorting-Layer---UI) |
| System | System | [SystemUI](#Sorting-Layer---SystemUI) |
| Development | Development | [SystemUI](#Sorting-Layer---SystemUI)|

### UI Prefab
UI prefabs have `UI_` prefixed. Add 'type' to the suffix to the object that inherited Widget. _(e.g : WidgetType - Popup -> UI_HelpPopup)_
- [UI Prefab Location](https://github.com/planetarium/NineChronicles/tree/development/nekoyume/Assets/Resources/UI/Prefabs)


## Damage formula
How to calculate damage in battle

**`Damage` = (playerATK + equipmentATK + SkillPower - targetDef) * comboRatio * elementalRatio * CriticalRatio**
```
+---------------------------------------------------------+
| Total Damage = Player ATK + Equipment ATK + Skill Power |
+----------------------------+----------------------------+
                             |
                             v
+---------------------------------------------------------+
|             Damage = Total Damage - Target DEF          |
+----------------------------+----------------------------+
                             |
                             v
+----------------------------------------------------------+
|         Damage *= Combo Ratio (ComboCount * 100%)        |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------------------------------------+
|             Damage *= Elemental Ratio (120%)             |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------------------------------------+
|             Damage *= Critical Ratio (150%)              |
+----------------------------+-----------------------------+
                             |
                             v
+----------------------------------------------------------+
|                       D a m a g e                        |
+----------------------------------------------------------+	
```

**Related links**
- [Damage Process](https://github.com/planetarium/lib9c/blob/development/Lib9c/Model/Skill/AttackSkill.cs#L24)
- [Combo](https://github.com/planetarium/lib9c/blob/development/Lib9c/Battle/AttackCountHelper.cs#L21) 
- [AttackCount](https://github.com/planetarium/lib9c/blob/development/Lib9c/Battle/AttackCountHelper.cs#L66)
- [Elemental](https://github.com/planetarium/lib9c/blob/development/Lib9c/Model/Elemental/ElementalType.cs#L123)	
- [Critical](https://github.com/planetarium/lib9c/blob/development/Lib9c/Model/Character/CharacterBase.cs#L20)


## Skill
How the skills actually selected in Nine Chronicles
```
+---------------------+
|      Get skills     |
|   with 0 cooldown   |  ** default attack skill cooldown is always 0
|                     |  
+---------------------+
          |
          |
          V
/---------------------\       +---------------------+
|      Have only      |  Yes  |         Use         |
|   default attack    | ----> |   default attack    |
|        skill?       |       |        skill        |
\---------------------/       +---------------------+
          |
          | No
          V
+---------------------+
|    Sum chance of    |  e.g., Skill A - chance 50%
|      all skills     |        Skill B - chance 30%
| call it 'sumChance' |        Sum : 80 = 50%(Skill A) + 30%(Skill B)
+---------------------+
          |
          |
          V
/---------------------\       +---------------------+
| random <= sumChance |  No   |         Use         |
| random range: 1~100 | ----> |   default attack    |
|                     |       |        skill        |
\---------------------/       +---------------------+
          |
          | Yes
          V
+---------------------+
|       Select        |  ** Use WeightedSelector to select skills.
|    skill based on   |     WeightedSelector decisions based on
|    weight(chance)   |     each choice's proportion of the total weight.
+---------------------+
          |
          | Yes
          V
+---------------------+
|         Use         |
|    selected skill   |
|        skill        |
+---------------------+
```

- `Cooldown` gets value from [SkillSheet](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/AddressableAssets/TableCSV/Skill/SkillSheet.csv)
- `Power` and `Chance` gets value from [item](https://github.com/planetarium/lib9c/blob/development/Lib9c/Model/Item/ItemUsable.cs#L21)
- How to access buff data.
    1. Take the `skill id` and find the matching `buffer id` on the [SkillBuffSheet](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/AddressableAssets/TableCSV/Skill/SkillBuffSheet.csv)
    2. Find the data in the [BuffSheet](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/AddressableAssets/TableCSV/Skill/BuffSheet.csv) with the buff id
- `Duration` gets `modify_type` from [BuffSheet](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/AddressableAssets/TableCSV/Skill/BuffSheet.csv)

**Related links**
- [Skills](https://github.com/planetarium/lib9c/blob/development/Lib9c/Model/Character/Skills.cs#L120)

## Tutorial
In the tutorial, [the scenario](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/UI/Tutorial/Base/TutorialScenario.cs#L14) is called recursively, and when the play `id` does not exist, stop is called.
Tutorial trigger conditions are managed by [TutorialController](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/UI/Tutorial/TutorialController.cs). Tutorial execution is managed in [Tutorial](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/UI/Widget/Tutorial.cs).

### Flow
```
 ┌────────┐
 │play()  │
 │id:1    │
 │nextId:2│
 └───┬────┘
 ┌───▼────┐
 │play()  │
 │id:2    │
 │nextId:3│
 └───┬────┘
 ┌───▼────┐
 │play()  │
 │id:4    │
 │nextId:?│
 └───┬────┘
 ┌───▼────┐
 │Stop()  │
 └────────┘
```

### Data
* [TutorialScenario.json](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/Resources/Tutorial/Data/TutorialScenario.json) - Tutorial scenario flow data
* [TutorialPreset.json](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/_Scripts/UI/Tutorial/Base/TutorialPreset.cs) - Tutorial directing data
* [tutorial.csv](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/StreamingAssets/Localization/tutorial.csv) - Tutorial text

### Prefabs
* [UI_Tutorial.prefab](https://github.com/planetarium/NineChronicles/blob/development/nekoyume/Assets/Resources/UI/Prefabs/UI_Tutorial.prefab)