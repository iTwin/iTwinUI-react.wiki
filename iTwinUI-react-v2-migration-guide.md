--------------------- EDITING - DO NOT EDIT ----------------------

This wiki page is to document all of the changes occurring to iTwinUI-react with the upcoming version 2. This includes things like component name changes, component structure changes, visual changes, file renames and moves, and deprecation. You can see the changes made to iTwinUI (CSS) recently for CSS v1 at https://github.com/iTwin/iTwinUI/wiki/v1-Migration-guide.

- 👁‍🗨 signifies a significant visual change
- ❗ signifies a breaking change that must be updated by users

# General
- We have officially ended support of Internet Explorer. If you still need IE support, please contact the team or make an issue.
- 👁‍🗨 The prioritized font has changed. The sans font now prioritizes 'Noto Sans' and the mono font now prioritizes 'Noto Sans Mono'. The previous fonts have not been deprecated. [See the updated list here.](https://github.com/iTwin/iTwinUI/blob/839bd5929362cba96fb8d82bf2ce369e0bc6a441/packages/itwinui-variables/src/typography.scss#L6)
- 👁‍🗨 Line height has changed from 22px to `--iui-size-l` (24px). This change visually affects most components.
- 👁‍🗨 All four theme colors have been updated.
  - The base themes (light and dark) meet [WCAG AA contrast score](https://www.w3.org/WAI/WCAG2AA-Conformance).
  - The high contrast themes (high contrast light and high contrast dark) meet [WCAG AAA contrast score](https://www.w3.org/WAI/WCAG2AAA-Conformance).

## Dependencies
- iTwinUI-react v2 depends on iTwinUI-CSS v1 (“@itwin/itwinui-css”: “1.x.x”).
- The dependency for the icons package ("@itwin/itwinui-icons-react") has been removed. SVGs are now accessed through the "icons" folder in the "utils" folder.

# Components
To see examples of the components, visit the [storybook page](https://itwin.github.io/iTwinUI-react/?path=/story/overview--page).

## Breaking Changes
- `Alert`
  - ❗ The previously deprecated property `onClick` has been removed and can no longer be used. Instead, use `clickableTextProps`.
- `Tab` (singular)
  - ❗ The previously deprecated `HorizontalTab` has been removed and can no longer be used. Use `Tab` instead.
  - ❗ The previously deprecated `HorizontalTabProps` has been removed and can no longer be used. Use `TabProps` instead.
- `Checkbox`
  - ❗ The previously deprecated property `checkmarkClassName` has been removed and can no longer be used. This is applied on the actual checkbox `<input>` element. The checkmark has been moved into a pseudo-element.
  - ❗ The previously deprecated property `checkmarkStyle` has been removed and can no longer be used. This is applied on the actual checkbox `<input>` element. The checkmark has been moved into a pseudo-element.

## Deprecations
- `UserIcon` has been deprecated and is now called `Avatar`.
  - `UserIcon` > `Avatar`
  - `UserIconProps` > `AvatarProps`
  - `UserIconStatus` > `AvatarStatus`
- `UserIconGroup` has been deprecated and is now called `AvatarGroup`.
  - `UserIconGroup` > `AvatarGroup`
  - `UserIconGroupProps` > `AvatarGroupProps`
- `Header`
  - The property `userIcon` has been deprecated. Avatars (previously user icons) can now be part of the `actions` property list.
- `Wizard` has been deprecated and is now separated into `Stepper` and `WorkflowDiagram`. `Stepper` is used for the ‘basic’ and ‘long’ types of wizard. `WorkflowDiagram` is used for the ‘workflow’ type of wizard. Continue using property `type` for `Stepper`. `WorkflowDiagram` has no property `type` as there is only one type – workflow.
  - `Wizard` > `Stepper` or `WorkflowDiagram`
  - `WizardProps` > `StepperProps` or`WorkflowDiagramProps`
  - `WizardLocalization` > `StepperLocalization`

## Significant Visual Changes
- 👁‍🗨 `Alert`: Visuals have changed to meet accessibility requirements.
- 👁‍🗨 `Table`, `Checkbox`, & `Tile`: Visual styling for disabled and loading are now the same across `Table`, `Checkbox`, and `Tile`.

## Code Structure Changes
- `Alert`
  - Class names for alert status type (eg. 'iui-alert-informational', 'iui-alert-positive') have been converted into data attributes under the attribute name `data-iui-status`. Instead of `classname = "iui-alert-positive"` it is now `classname = "iui-alert" data-iui-status= "positive"`.
  - Class names for alert style type (eg. 'iui-sticky') have been converted into data attributes under the attribute name `data-iui-variant`. Instead of `classname = "iui-sticky"` it is now `data-iui-variant = "sticky"`.
- Buttons - the following points can apply to multiple types of buttons
  - Class names for style type (eg. 'iui-cta', 'iui-high-visibility') have been converted into data attributes under the attribute name `data-iui-variant`. Instead of `classname = "iui-cta"` it is now `data-iui-variant = "cta"`.
  - Class names for button size (eg. 'iui-small') have been converted into data attributes under the attribute name `data-iui-size`. Instead of `classname = "iui-small"` it is now `data-iui-size= "small"`.
  - The class name for active buttons ('iui-active') has been converted into a data attribute under the attribute name `data-iui-active`. Instead of `classname = "iui-active"` it is now `data-iui-active = "true"`.
- `SplitButton`
  - The html formatting has changed. Previously `SplitButton` was formatted with `<span> <div> <Button/> </div> <div> <DropdownMenu/> </div> </span>` but now the divs have been dropped so that the formatting is now `<span <Button/> <DropdownMenu/> </span>`.

## Added Features
- `Table`
  - Added property `isLoading` to table rows.
  - Added counter to paginated tables that shows how many rows have been selected if multi-selection mode is enabled.



















### ComboBox
- The virtualized combobox menu has had the max height (of 315) removed.
- The virtualized combobox menu now applies a class name of 'iui-scroll' to the menu. This is also where class names can now be applied to the virtualized combobox menu.


### DropdownMenu
- css changes?

### ErrorPage
- react changes, html changes ****
- deprecated, now called non ideal state

### Modal
- dialog???

### SideNavigation
- 👁‍🗨 more significant visual changes


> __Note__ Related to `Tabs` (plural, container)
- *******

### Tile
- status ******
- isloading ******
- isdisabled ******

### Toasts
- significant visual changes. 
- toasts can be in different corners. Is it in this release of react? ?????? **** check for modal/dialog also

### Tree
- no longer transparent, has background

### Text
- deprecation/consolidation **************


### Button
- The class name "iui-button-label" has been removed from the `span` that surrounds a buttons's children.

### ButtonGroup

### DropdownButton

### IconButton

### IdeasButton

### SplitButton
- The html formatting has changed. Previously `SplitButton` was formatted with `<span> <div> <Button/> </div> <div> <DropdownMenu/> </div> </span>` but now the divs have been dropped so that the formatting is now `<span <Button/> <DropdownMenu/> </span>`.

## Input

### Checkbox
- 🆕 The previously deprecated property `checkmarkClassName` has been removed and can no longer be used. This is applied on the actual checkbox `<input>` element. The checkmark has been moved into a pseudo-element.
- 🆕 The previously deprecated property `checkmarkStyle` has been removed and can no longer be used. This is applied on the actual checkbox `<input>` element. The checkmark has been moved into a pseudo-element.

### Fieldset
- no major changes

### Input
- "iui-textarea" is removed, now just "iui-input" class modifiers are using attributes *************

### InputGroup
- class name changes ????

### LabeledInput
- no major changes

### LabeledSelect

### LabeledTextarea

### Radio
- 🆕 The previously deprecated property `checkmarkClassName` has been removed and can no longer be used. This is applied on the actual radio `<input>` element. The checkmark has been moved into a pseudo-element.
- 🆕 The previously deprecated property `checkmarkStyle` has been removed and can no longer be used. This is applied on the actual radio `<input>` element. The checkmark has been moved into a pseudo-element.

### RadioTileGroup

### Select

### Slider
- check for changes, may've gone into main

### Textarea
- now iui-input

### ToggleSwitch

## Progress Indicators

### ProgressLinear

### ProgressRadial