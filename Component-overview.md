| Component                                                          | Status | Class(es)                                               |
| :----------------------------------------------------------------- | :----: | :------------------------------------------------------ |
| [App bars: bottom](#app-bars-bottom)                               |   🔴    |                                                         |
| [App bars: top](#app-bars-top)                                     |   🟠    | `MDAppBar`                                              |
| [Backdrop](#backdrop)                                              |   🔴    |                                                         |
| [Banners](#banners)                                                |   🔴    |                                                         |
| [Bottom navigation](#bottom-navigation)                            |   🔴    |                                                         |
| [Buttons](#buttons)                                                |   🟡    | `MDContainedButton`, `MDOutlinedButton`, `MDTextButton` |
| [Buttons: floating action button](#buttons-floating-action-button) |   🟠    | `MDFloatingActionButton`                                |
| [Cards](#cards)                                                    |   🔴    |                                                         |
| [Chips](#chips)                                                    |   🔴    |                                                         |
| [Data tables](#data-tables)                                        |   🔴    |                                                         |
| [Dialogs](#dialogs)                                                |   🟡    | `MDDialog`                                              |
| [Dividers](#dividers)                                              |   🟡    | `MDDivider`                                             |
| [Image lists](#image-lists)                                        |   🔴    |                                                         |
| [Lists](#lists)                                                    |   🟠    | `MDList`, `MDListItem`                                  |
| [Menus](#menus)                                                    |   🟠    | `MDMenu`, `MDMenuItem`                                  |
| [Navigation drawer](#navigation-drawer)                            |   🔴    |                                                         |
| [Navigation rail](#navigation-rail)                                |   🔴    |                                                         |
| [Pickers](#pickers)                                                |   🔴    |                                                         |
| [Progress indicators](#progress-indicators)                        |   🔴    |                                                         |
| [Selection controls](#selection-controls)                          |   🟠    | `MDCheckbox`                                            |
| [Sheets: bottom](#sheets-bottom)                                   |   🔴    |                                                         |
| [Sheets: side](#sheets-side)                                       |   🔴    |                                                         |
| [Sliders](#sliders)                                                |   🔴    |                                                         |
| [Snackbars](#snackbars)                                            |   🔴    |                                                         |
| [Tabs](#tabs)                                                      |   🔴    |                                                         |
| [Text fields](#text-fields)                                        |   🟡    | `MDTextField`, `MDMultiLineField`, `MDTextArea`         |
| [Tooltips](#tooltips)                                              |   🔴    |                                                         |


> | Icon  | Meaning      |
> | :---: | :----------- |
> |   🟢   | Completed    |
> |   🟡   | Almost done  |
> |   🟠   | Lots missing |
> |   🔴   | Missing      |

<!--
🟢🟡🟠🔴
| Feature | Status | Comments |
| :------ | :----: | :------- |
|         |        |          |
|         |        |          |
|         |        |          |
|         |        |          |
|         |        |          |

- 
-->


## App bars: bottom

[Spec](https://material.io/components/app-bars-bottom)


## App bars: top

[Spec](https://material.io/components/app-bars-top)

| Feature                        | Status | Comments                                                                               |
| :----------------------------- | :----: | :------------------------------------------------------------------------------------- |
| Prominent (expanding)          |   🔴    |                                                                                        |
| Dense                          |   🔴    |                                                                                        |
| Prominent dense                |   🔴    |                                                                                        |
| Images                         |   🔴    |                                                                                        |
| Navigation icon                |   🟡    | · called `addMenuControl:` <br> · wrong size                                           |
| Title                          |   🟡    | · called `addLabel:`? <br> · no enforced position — layout managed by `MDSystemWindow` |
| Action items and overflow menu |   🔴    |                                                                                        |
| Behavior                       |   🔴    |                                                                                        |
| Contextual action bar          |   🔴    |                                                                                        |

- use TableLayout with fixed positions?


## Backdrop

[Spec](https://material.io/components/backdrop)


## Banners

[Spec](https://material.io/components/banners)


## Bottom navigation

[Spec](https://material.io/components/bottom-navigation)


## Buttons

[Spec](https://material.io/components/buttons)

| Feature                    | Status | Comments |
| :------------------------- | :----: | :------- |
| Contained button           |   🟢    |          |
| Contained button with icon |   🟢    |          |
| Outlined button            |   🟢    |          |
| Outlined button with icon  |   🟢    |          |
| Text button                |   🟢    |          |
| Text button with icon      |   🟢    |          |
| Toggle buttons             |   🔴    |          |

- `MDIconButton` is also available
- `MDButton`:
  - should use primary color by default
  - `textDisabledAlpha` wrong
  - `calculateWidthByText`: use `hasIcon`, `hasIconRight`
  - `defaultPadding`: only applies horizontally -> better name?


## Buttons: floating action button

[Spec](https://material.io/components/buttons-floating-action-button)

| Feature            | Status | Comments |
| :----------------- | :----: | :------- |
| Default            |   🟢    |          |
| Mini               |   🔴    |          |
| Extended           |   🔴    |          |
| Extended with icon |   🔴    |          |
| Speed dial         |   🔴    |          |
| Menu               |   🔴    |          |


## Cards

[Spec](https://material.io/components/cards)


## Chips

[Spec](https://material.io/components/chips)


## Data tables

[Spec](https://material.io/components/data-tables)


## Dialogs

[Spec](https://material.io/components/dialogs)

| Feature             | Status | Comments                                     |
| :------------------ | :----: | :------------------------------------------- |
| Alert Dialog        |   🟢    | Customize buttons and content to your liking |
| Simple Dialog       |   🟡    | Customize buttons and content to your liking |
| Confirmation Dialog |   🟢    | Customize buttons and content to your liking |
| Full-screen dialog  |   🔴    |                                              |


## Dividers

[Spec](https://material.io/components/dividers)

| Feature                  | Status | Comments       |
| :----------------------- | :----: | :------------- |
| Full-bleed               |   🟢    |                |
| Inset                    |   🟢    | via `padding:` |
| Middle                   |   🟠    |                |
| Dividers with subheaders |   🔴    |                |

- Why manually request size from widget i/o `hResizing: #spaceFill`?


## Image lists

[Spec](https://material.io/components/image-lists)


## Lists

[Spec](https://material.io/components/lists)

| Feature           | Status | Comments                              |
| :---------------- | :----: | :------------------------------------ |
| Default           |   🟢    |                                       |
| Two-line          |   🔴    |                                       |
| Three-line        |   🔴    |                                       |
| Avatar            |   🔴    |                                       |
| Leading icon      |   🟡    | wrong size — actual: 18, expected: 24 |
| Trailing icon     |   🟡    | wrong size — actual: 18, expected: 24 |
| Trailing text     |   🔴    |                                       |
| Expand & collapse |   🔴    |                                       |
| Subheader         |   🔴    |                                       |
| Subheader inset   |   🔴    |                                       |
| Swipe actions     |   🔴    |                                       |
| Drag to reorder   |   🔴    |                                       |
| Scrim(?)          |   🔴    |                                       |

- `MDListItem`:
  - `alwaysUppercase` should be `false`
- Divider padding missing
- dense no longer in spec
- cannot disable selectable


- `MDDivider`:
  - Why use form i/o adding Morph?
  - Why paint `backgroundColor`?


## Menus

[Spec](https://material.io/components/menus)

| Feature                 | Status | Comments            |
| :---------------------- | :----: | :------------------ |
| Default                 |   🔴    | only dense          |
| Dense                   |   🟢    |                     |
| Item: Icon              |   🟢    |                     |
| Item: Text              |   🟢    |                     |
| Item: Keyboard command  |   🔴    |                     |
| Item: Selection state   |   🔴    |                     |
| Entrance animation      |   🔴    | Optional on desktop |
| Cascading menu          |   🟢    |                     |
| Contextual menu         |   🔴    | (At least not used) |
| Dropdown menu           |   🔴    |                     |
| Dropdown menu: editable |   🔴    |                     |

- `MDMenuItem`: typo in class comment
- `MDMenu`:
  - `addLine`: should be called `addDivider` & not working
  - `activeSubmenu:` calls `activeSubMenu:`
  - `deleteAllRipples` call `removeRipples` (on items)


## Navigation drawer

[Spec](https://material.io/components/navigation-drawer)


## Navigation rail

[Spec](https://material.io/components/navigation-rail)


## Pickers

[Spec](https://material.io/components/pickers)

| Feature           | Status | Comments |
| :---------------- | :----: | :------- |
| Date picker       |   🔴    |          |
| Date range picker |   🔴    |          |


## Progress indicators

[Spec](https://material.io/components/progress-indicators)


## Selection controls

[Spec](https://material.io/components/selection-controls)

| Feature       | Status | Comments               |
| :------------ | :----: | :--------------------- |
| Checkboxes    |   🟡    | No indeterminate state |
| Radio buttons |   🔴    |                        |
| Switches      |   🔴    |                        |


## Sheets: bottom

[Spec](https://material.io/components/sheets-bottom)


## Sheets: side

[Spec](https://material.io/components/sheets-side)


## Sliders

[Spec](https://material.io/components/sliders)


## Snackbars

[Spec](https://material.io/components/snackbars)


## Tabs

[Spec](https://material.io/components/tabs)


## Text fields

[Spec](https://material.io/components/text-fields)

| Feature                            | Status | Comments                     |
| :--------------------------------- | :----: | :--------------------------- |
| Filled text field                  |   🟢    |                              |
| Outlined text field                |   🔴    |                              |
| Input type: Single line text field |   🟢    | `MDTextField`                |
| Input type: Multi-line text field  |   🟢    | `MDMultiLineField`           |
| Input type: Text area              |   🟢    | `MDTextArea`                 |
| Input type: Read-only fields       |   🔴    | state disabled isn't handled |


## Tooltips

[Spec](https://material.io/components/tooltips)
