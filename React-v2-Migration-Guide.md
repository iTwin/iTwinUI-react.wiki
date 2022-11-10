---------------------BEING EDITED - DO NOT EDIT----------------------

This wiki page is to document all of the changes occurring to iTwinUI-react with the upcoming version 2. This includes things like component name changes, component structure changes, visual changes, file renames and moves, and deprecation. You can see the changes made to iTwinUI (CSS) recently for CSS v1 at https://github.com/iTwin/iTwinUI/wiki/v1-Migration-guide.

- 👁‍🗨 signifies a visual change
- 🆕 signifies a change that needs to be updated by users (includes component name, structure, and property changes)

# General
- 👁‍🗨 Font has changed to prefer 'Noto Sans'.
- 👁‍🗨 Line height has changed from 11px to 12px.
- We have officially ended support of Internet Explorer. If you still need IE support, please contact the team or make an issue.

## Dependencies
- iTwinUI-react v2 depends on iTwinUI CSS version 1 (“@itwin/itwinui-css”: “1.0.0”) and on the new iTwinUI variables package version 1 (“@itwinui/itwinui-variables”: “0.3.0”)


## Variables


# Components 
The components part of this file is arranged following our storybook page (https://itwin.github.io/iTwinUI-react/?path=/story/overview--page).


## Core

### Alert
- Sticky alert now has spacing between the top and sides of the page.
- The previously deprecated property `onClick` has been removed and can no longer be used. Instead, use `clickableTextProps`.

## Avatar
- See `UserIcon`.

### Badge
- IE support has ended and can affect this component.

### Breadcrumbs

### Carousel

### ColorPicker

### ComboBox

### DatePicker

### Dialog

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

### Tabs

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

### Button
- Class names for style type (eg. 'iui-cta', 'iui-high-visibility') have been converted into data attributes under the attribute name `data-iui-variant`. Instead of `classname = "iui-cta"` it is now `data-iui-variant = "cta"`. _**This also applies to all button subtypes (eg. DropdownButton, IconButton, etc.).**_
- The class name "iui-button-label" has been removed from the `span` that surrounds a buttons's children.

### ButtonGroup

### DropdownButton
- The class name "iui-dropdown" is now "iui-button-dropdown".

### IconButton

### IdeasButton

### SplitButton

## Input

### Checkbox

### Fieldset

### Input

### InputGroup

### LabeledInput

### LabeledSelect

### LabeledTextarea

### Radio

### RadioTileGroup

### Select

### Slider

### Textarea

### ToggleSwitch

## Progress Indicators

### ProgressLinear

### ProgressRadial