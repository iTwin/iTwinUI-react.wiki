--------------------- can edit ----------------------

This wiki page is to document all of the changes occurring to iTwinUI-react with the upcoming version 2. This includes things like component name changes, component structure changes, visual changes, file renames and moves, and deprecation. You can see the changes made to iTwinUI (CSS) recently for CSS v1 at https://github.com/iTwin/iTwinUI/wiki/v1-Migration-guide.

- 👁‍🗨 signifies a visual change
- 🆕 signifies a change that needs to be updated by users (includes component name, structure, and property changes)

# General
- 👁‍🗨 Font has changed to prefer 'Noto Sans'
  - Monospace font now uses Noto Sans Mono ([Change](https://github.com/iTwin/iTwinUI/blob/839bd5929362cba96fb8d82bf2ce369e0bc6a441/packages/itwinui-variables/src/typography.scss#L6))
- 👁‍🗨 Line height has changed from 22px to `--iui-size-l` (24px).
- We have officially ended support of Internet Explorer. If you still need IE support, please contact the team or make an issue.
- 👁‍🗨 All four themes's colors have been updated: 
  - Base theme meets WCAG AA
  - High contrast theme meets WCAG AAA


## Dependencies
- iTwinUI-react v2 depends on iTwinUI-CSS v1 (“@itwin/itwinui-css”: “1.0.0”) and on the new iTwinUI variables package v1 (“@itwinui/itwinui-variables”: “1.0.0”). (??? Fill the correct version number, maybe put 1.x.x)
- The dependency for the icons package ("@itwin/itwinui-icons-react") has been removed. SVGs are now accessed through the "icons" folder in the "utils" folder.


## Variables

We've replaced sass variables with CSS variables

- `$iui-color-dataviz-*` have been removed (??? Think what is the recommended alternative, maybe they can provide themselves, but that could be dangerous.)
- `$iui-color-system-*` have been removed
- `$iui-baseline` is removed, the closest variable would be `--iui-size-s` (12px)

- `$iui-elevation-0` is now `--iui-shadow-0`
- 
- `--iui-shadow-0`

# Components 
The components part of this file is arranged following our storybook page (https://itwin.github.io/iTwinUI-react/?path=/story/overview--page).


## Core

### Alert
- 👁‍🗨 Sticky alert now has spacing between the top and sides of the page.
- 🆕 The previously deprecated property `onClick` has been removed and can no longer be used. Instead, use `clickableTextProps`.
- Class names for alert have been adjusted. Now all alerts have the class name "iui-alert" rather than the status type being part of the class name (eg. 'iui-alert-informational', 'iui-alert-positive'). The information for the status types is now in the data attribute `data-iui-status`. Instead of `classname = "iui-alert-positive"` it is now `classname = "iui-alert" data-iui-status= "positive"`.
- Class names for alert style type (eg. 'iui-sticky') have been converted into data attributes under the attribute name `data-iui-variant`. Instead of `classname = "iui-sticky"` it is now `data-iui-variant = "sticky"`.

## Avatar
- See `UserIcon`.

### Badge
- IE support has ended and can affect this component.

### Breadcrumbs

### Carousel

### ColorPicker
- IE support has ended and can affect this component.

### ComboBox
- The virtualized combobox menu has had the max height (of 315) removed.
- The virtualized combobox menu now applies a class name of 'iui-scroll' to the menu. This is also where class names can now be applied to the virtualized combobox menu.

### DatePicker

### Dialog
- 

### DropdownMenu

### ErrorPage

### ExpandableBlock

### FileUpload

### Footer

### Header
- The property `userIcon` has been deprecated. Avatars (previously user icons) can now be part of the `actions` property list.

### InformationalPanel

### Modal

### SideNavigation

### SkipToContentLink

### Stepper
- See `Wizard`.

### Surface

### Table
- Added property `isLoading` to table rows.
- Added counter to paginated tables that shows how many rows have been selected if multi-selection mode is enabled.

### Tabs
> __Note__ Related to `Tab` (singular)
- 🆕 The previously deprecated `HorizontalTab` has been removed and can no longer be used. `Tab` should be used instead.
- 🆕 The previously deprecated `HorizontalTabProps` has been removed and can no longer be used. `TabProps` should be used instead.
> __Note__ Related to `Tabs` (plural, container)
- 

### Tag

### TagContainer

### Tile

### TimePicker

### Toasts

### Tooltip

### Tree

### UserIcon
- `UserIcon` has been deprecated in favor of `Avatar`.
- `UserIconProps` has been deprecated in favor of `AvatarProps`.
- `UserIconStatus` has been deprecated in favor of `AvatarStatus`.
- Class names have been altered: 'iui-user-icon' is now 'iui-avatar', 'iui-user-icon-list' is now 'iui-avatar-list', and 'iui-user-icon-count' is now 'iui-avatar-count'.

### UserIconGroup
- `UserIconGroup` has been deprecated in favor of `AvatarGroup`.
- `UserIconGroupProps` has been deprecated in favor of `AvatarGroupProps`.

### Wizard
- `Wizard` has been deprecated in favor of `Stepper` and `WorkflowDiagram`. `Stepper` is used for the ‘basic’ and ‘long’ types of wizard. `WorkflowDiagram` is used for the ‘workflow’ type of wizard. Continue using property `type` for `Stepper`. `WorkflowDiagram` has no property `type` as there is only one type – workflow.
- `WizardProps` has been deprecated in favor of `StepperProps` and `WorkflowDiagramProps`.
- `WizardLocalization` has been deprecated in favor of `StepperLocalization` and `Workflow ??????

### WorkflowDiagram
- See `Wizard`.

## Typography

### Anchor

### Blockquote

### Body

### Code

### Headline

### Keyboard Key

### Label

### Leading

### Small

### Subheading

### Text

### Title

## Buttons
> __Note__ The following 3 points apply to most types of buttons.
- Class names for style type (eg. 'iui-cta', 'iui-high-visibility') have been converted into data attributes under the attribute name `data-iui-variant`. Instead of `classname = "iui-cta"` it is now `data-iui-variant = "cta"`.
- Class names for button size (eg. 'iui-small') have been converted into data attributes under the attribute name `data-iui-size`. Instead of `classname = "iui-small"` it is now `data-iui-size= "small"`.
- The class name for active buttons ('iui-active') has been converted into a data attribute under the attribute name `data-iui-active`. Instead of `classname = "iui-active"` it is now `data-iui-active = "true"`.

### Button
- The class name "iui-button-label" has been removed from the `span` that surrounds a buttons's children.

### ButtonGroup

### DropdownButton
- The class name "iui-dropdown" is now "iui-button-dropdown".

### IconButton

### IdeasButton

### SplitButton
- The class name "iui-button-split-menu" is now "iui-button-split".
- The html formatting has changed. Previously `SplitButton` was formatted with `<span> <div> <Button/> </div> <div> <DropdownMenu/> </div> </span>` but now the divs have been dropped so that the formatting is now `<span <Button/> <DropdownMenu/> </span>`.

## Input

### Checkbox
- 🆕 The previously deprecated property `checkmarkClassName` has been removed and can no longer be used. This is applied on the actual checkbox `<input>` element. The checkmark has been moved into a pseudo-element.
- 🆕 The previously deprecated property `checkmarkStyle` has been removed and can no longer be used. This is applied on the actual checkbox `<input>` element. The checkmark has been moved into a pseudo-element.

### Fieldset

### Input

### InputGroup

### LabeledInput

### LabeledSelect

### LabeledTextarea

### Radio
- 🆕 The previously deprecated property `checkmarkClassName` has been removed and can no longer be used. This is applied on the actual radio `<input>` element. The checkmark has been moved into a pseudo-element.
- 🆕 The previously deprecated property `checkmarkStyle` has been removed and can no longer be used. This is applied on the actual radio `<input>` element. The checkmark has been moved into a pseudo-element.

### RadioTileGroup

### Select

### Slider

### Textarea

### ToggleSwitch

## Progress Indicators

### ProgressLinear

### ProgressRadial