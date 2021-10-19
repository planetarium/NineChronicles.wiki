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