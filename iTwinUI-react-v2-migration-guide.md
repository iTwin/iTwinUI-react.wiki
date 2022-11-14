--------------------- EDITING - DO NOT EDIT ----------------------

This wiki page is to document all of the changes occurring to iTwinUI-react with the upcoming version 2. This includes things like component name changes, component structure changes, visual changes, file renames and moves, and deprecation. You can see the changes made to iTwinUI (CSS) recently for CSS v1 at https://github.com/iTwin/iTwinUI/wiki/v1-Migration-guide.

- 👁‍🗨 signifies a visual change
- ❗ signifies a change that needs to be updated by users (includes component name, structure, and property changes)

# General
- We have officially ended support of Internet Explorer. If you still need IE support, please contact the team or make an issue.
- 👁‍🗨 The prioritized font has changed. The sans font now prioritizes 'Noto Sans' and the mono font now prioritizes 'Noto Sans Mono'. The previous fonts have not been deprecated. [See the updated list here.](https://github.com/iTwin/iTwinUI/blob/839bd5929362cba96fb8d82bf2ce369e0bc6a441/packages/itwinui-variables/src/typography.scss#L6)
- 👁‍🗨 Line height has changed from 22px to `--iui-size-l` (24px). This change visually affects most components.
- 👁‍🗨 All four theme colors have been updated.
  - The base themes (light and dark) meet [WCAG AA contrast score](https://www.w3.org/WAI/WCAG2AA-Conformance).
  - The high contrast themes (high contrast light and high contrast dark) meet [WCAG AAA contrast score](https://www.w3.org/WAI/WCAG2AAA-Conformance).


## Dependencies
- iTwinUI-react v2 (version 2) depends on iTwinUI-CSS v1 (version 1) (“@itwin/itwinui-css”: “1.x.x”) and on the new iTwinUI variables package v1 (version 1) (“@itwinui/itwinui-variables”: “1.x.x”).
- The dependency for the icons package ("@itwin/itwinui-icons-react") has been removed. SVGs are now accessed through the "icons" folder in the "utils" folder.

## Variables
SASS variables (in the format `$iui-variable-name`) have been replaced with CSS variables (in the format `--iui-variable-name`). Many of the variable names have been changed to better communicate their use. Additionally, some variables have been removed entirely, some new variables have been added, and some variables have significantly changed their usage and don't have one-to-one counterparts. Variables not mentioned have not changed names and only need to be converted from SASS to CSS.

### Theming
- Background Color Variables
  - `$iui-color-background-1`   > `--iui-color-background`
  - `$iui-color-background-2`   > `--iui-color-background-backdrop`
  - `$iui-color-background-3`   > No counterpart - if you're using these as backgrounds, you should consider changing to use `--iui-color-background`.
  - `$iui-color-background-4`   > No counterpart - if you're using this as a background, you should consider changing to use `--iui-color-background`.
  - `$iui-color-background-5`   > No counterpart - if you're using these as backgrounds, you should consider changing to use `--iui-color-background`.
  - If using `$iui-color-background-4` or `$iui-color-background-5` as a border:
    - `$iui-color-background-4` > `--iui-color-border-subtle`
    - `$iui-color-background-5` > `--iui-color-border`
    - NEW Border Color Variable:  `--iui-color-border-disabled`
  - Use `--iui-color-background-zebra` for zebra striping.
  - Use `--iui-color-background-hover` for the hover state for `$iui-color-background`.
  - Use `--iui-color-background-backdrop-hover` for the hover state for `$iui-color-background-backdrop`.
  - `$iui-color-background-1-overlay`  > `--iui-color-background-hover`
  - `$iui-color-background-disabled`   > `--iui-color-background-disabled`
  - `$iui-color-background-primary`           > `--iui-color-background-informational` or `--iui-color-background-accent`
    - * Currently the default for 'accent' is the same as 'informational', but branding colors can be introduced by replacing `--iui-color-background-accent`
  - `$iui-color-background-primary-overlay`   > `--iui-color-background-accent-hover` or `--iui-color-background-informational-hover`
    - * Currently the default for 'accent' is the same as 'informational', but branding colors can be introduced by replacing `--iui-color-background-accent`
  - `$iui-color-background-positive-overlay`  > `--iui-color-background-positive-hover`
  - `$iui-color-background-warning-overlay`   > `--iui-color-background-warning-hover`
  - `$iui-color-background-negative-overlay`  > `--iui-color-background-negative-hover`
  - NEW Background Color Variables
    - `--iui-color-background-accent-muted`
    - `--iui-color-background-informational-muted`
    - `--iui-color-background-positive-muted`
    - `--iui-color-background-warning-muted`
    - `--iui-color-background-negative-muted`
  - `--iui-color-background-transparent-hover` (used by borderless buttons for hover)
- Text Color Variables
  - `$iui-text-color`              > `--iui-color-text`
  - `$iui-text-color-muted`        > `--iui-color-text-muted`
  - `$iui-text-color-placeholder`  > --iui-color-text-disabled` (confusing, clarify???)
  - NEW Text Color Variables
    - `--iui-color-text-hover`
    - `--iui-color-text-accent`
    - `--iui-color-text-accent-hover`
    - `--iui-color-text-informational`
    - `--iui-color-text-informational-hover`
    - `--iui-color-text-positive`
    - `--iui-color-text-positive-hover`
    - `--iui-color-text-warning`
    - `--iui-color-text-warning-hover`
    - `--iui-color-text-negative`
    - `--iui-color-text-negative-hover`
- Icons Color Variables
  - `$iui-icons-color`                       > `--iui-color-icon-muted`
  - `$iui-icons-color-actionable`            > `--iui-color-icon`
  - `$iui-icons-color-actionable-hover`      > `--iui-color-icon-hover`
  - `$iui-icons-color-actionable-disabled`   > `--iui-color-icon-disabled`
  - `$iui-icons-color-primary`               > `--iui-color-icon-accent` or `--iui-color-icon-informational`
  - `$iui-icons-color-positive`              > `--iui-color-icon-positive`
  - `$iui-icons-color-warning`               > `--iui-color-icon-warning`
  - `$iui-icons-color-negative`              > `--iui-color-icon-negative`
  - NEW Icons Color Variables
    - `--iui-color-icon-muted-hover`
- Foreground Color Variables
  - `$iui-color-foreground-accessory`  > `--iui-color-white`
  - `$iui-color-foreground-primary`    > `--iui-color-icon` or `--iui-color-border` or `--iui-color-text-accent` or `--iui-color-text-informational`
    - * Use relevant variable.
  - `$iui-color-foreground-positive`   > `--iui-color-icon` or `--iui-color-border` or `--iui-color-text-positive`
    - * Use relevant variable.
  - `$iui-color-foreground-warning`    > `--iui-color-icon` or `--iui-color-border` or `--iui-color-text-warning`
    - * Use relevant variable.
  - `$iui-color-foreground-negative`   > `--iui-color-icon` or `--iui-color-border` or `--iui-color-text-negative`
    - * Use relevant variable.
  - `--iui-color-foreground-body-rgb`      > `--iui-color-foreground-hsl`
  - NEW Foreground Color Variable:           `--iui-color-background-hsl`
  - `--iui-color-foreground-primary-rgb`   > `--iui-color-accent-hsl` or `--iui-color-informational-hsl`
  - `--iui-color-foreground-positive-rgb`  > `--iui-color-positive-hsl`
  - `--iui-color-foreground-warning-rgb`   > `--iui-color-warning-hsl`
  - `--iui-color-foreground-negative-rgb`  > `--iui-color-negative-hsl`
  - RGBA usage should be converted to HSL.
    - rgba( var(--iui-color-foreground-body-rgb), var(--iui-opacity-6) ) > hsl( var(--iui-color-foreground-hsl) / var(--iui-opacity-6) )
  - For inputs:
    - `$iui-color-foreground-body-x` > `--iui-color-border-foreground` and `--iui-color-border-foreground-hover`
    - `$iui-color-foreground-body-invert` has been removed. ??????replacement

### Other

- `$iui-color-dataviz-*` have been removed as iTwinUI is not using these variables. To continue using the colors
- `$iui-color-system-*` have been removed as iTwinUI is not using these variables. To continue using the colors, 
- `$iui-baseline` has been removed. The closest variable is `--iui-size-s` (12px). Line height was also changed from 22px to 24px, so 12px would be half of line height.

- Elevation/Shadow Variables
  - `$iui-elevation-0`   > `--iui-shadow-0`
  - `$iui-elevation-2`   > `--iui-shadow-1`
  - `$iui-elevation-4`   > `--iui-shadow-2`
  - `$iui-elevation-8`   > `--iui-shadow-3`
  - `$iui-elevation-16`  > `--iui-shadow-4`
  - `$iui-elevation-24`  > `--iui-shadow-5`
- Speed/Duration Variables
  - `$iui-speed-instant`   > `--iui-duration-0`
  - `$iui-speed-fast`      > `--iui-duration-1`
  - `$iui-speed`           > `--iui-duration-2`
  - `$iui-speed-slow`      > `--iui-duration-3`
- Size Variables
  - `$iui-xxs`   > `--iui-size-3xs`
  - `$iui-xs`    > `--iui-size-2xs`
  - `$iui-s`     > `--iui-size-xs`
  - `$iui-sm`    > `--iui-size-s`
  - `$iui-m`     > `--iui-size-m`
  - `$iui-l`     > `--iui-size-l`
  - `$iui-xl`    > `--iui-size-xl`
  - `$iui-xxl`   > `--iui-size-2xl`
  - `$iui-3xl`   > `--iui-size-3xl`
- Border Radius Variables
  - `$iui-border-radius` > `--iui-border-radius-1`
- Component Variables
  - `$iui-component-offset` has been removed. ??????replacement
  - `$iui-component-padding-vertical-small` has been removed. ??????replacement
  - `$iui-component-padding-vertical-large` has been removed. ????????replacement
- Blur Variables
  - `$iui-blur-filter` has been removed. ????????replacement
- Typography
  - `$iui-sans`        > `--iui-font-sans`
  - `$iui-monospace`   > `--iui-font-mono`
  - `$iui-sans-fallback` has been removed. ????????replacement
  - `$iui-font-family` has been removed. ?????????replacement
  - `$iui-font-loaded-class` has been removed. ?????????replacement
  - Font Size Variables
    - `$iui-font-size`             > `--iui-font-size-0`
    - `$iui-font-size-small`       > `--iui-font-size-1`
    - `$iui-font-size-leading`     > `--iui-font-size-2`
    - `$iui-font-size-subheading`  > `--iui-font-size-3`
    - `$iui-font-size-title`       > `--iui-font-size-4`
    - `$iui-font-size-headline`    > `--iui-font-size-5`

# Components
The components part of this file is arranged following our [storybook page](https://itwin.github.io/iTwinUI-react/?path=/story/overview--page).

## Core

### Alert
- 👁‍🗨 Sticky alert positioning changed from absolute to sticky. -now has spacing between the top and sides of the page.- ???????
- 🆕 The previously deprecated property `onClick` has been removed and can no longer be used. Instead, use `clickableTextProps`.
- Class names for alert status type (eg. 'iui-alert-informational', 'iui-alert-positive') have been converted into data attributes under the attribute name `data-iui-status`. Instead of `classname = "iui-alert-positive"` it is now `classname = "iui-alert" data-iui-status= "positive"`.
- Class names for alert style type (eg. 'iui-sticky') have been converted into data attributes under the attribute name `data-iui-variant`. Instead of `classname = "iui-sticky"` it is now `data-iui-variant = "sticky"`.
- 👁‍🗨 Alert visuals have changed to meet accessibility requirements. The orange color for warning needed to be changed to a dark color (brown), which wasn't pretty.

### Avatar
- `UserIcon` has been deprecated in favor of `Avatar`.
- `UserIconProps` has been deprecated in favor of `AvatarProps`.
- `UserIconStatus` has been deprecated in favor of `AvatarStatus`.
- Class names have been altered: 'iui-user-icon' is now 'iui-avatar', 'iui-user-icon-list' is now 'iui-avatar-list', and 'iui-user-icon-count' is now 'iui-avatar-count'.

### AvatarGroup
- `UserIconGroup` has been deprecated in favor of `AvatarGroup`.
- `UserIconGroupProps` has been deprecated in favor of `AvatarGroupProps`.

### Badge

### Breadcrumbs
- maybe something

### Carousel
- no major changes

### ColorPicker

### ComboBox
- The virtualized combobox menu has had the max height (of 315) removed.
- The virtualized combobox menu now applies a class name of 'iui-scroll' to the menu. This is also where class names can now be applied to the virtualized combobox menu.

### DatePicker
- no major changes

### Dialog
- no major changes

### DropdownMenu
- css changes?

### ErrorPage
- react changes, html changes ****
- deprecated, now called non ideal state

### ExpandableBlock
- no major changes

### FileUpload
- no major changes

### Footer
- no major changes

### Header
- The property `userIcon` has been deprecated. Avatars (previously user icons) can now be part of the `actions` property list.
- Class names have been altered: ***get from css v1 migration guide

### InformationalPanel
- no major changes

### Modal
- dialog???

### SideNavigation
- 👁‍🗨 more significant visual changes

### SkipToContentLink
- no major changes

### Stepper
- [See `Wizard`.](#user-content-wizard)

### Surface
- no major changes

### Table
- Added property `isLoading` to table rows.
- Added counter to paginated tables that shows how many rows have been selected if multi-selection mode is enabled.
- ask Adam *******
- visual styling for disabled and loading are the same acress Table, Checkbox, and Tile ****** add note in checkbox and tile

### Tabs
> __Note__ Related to `Tab` (singular)
- 🆕 The previously deprecated `HorizontalTab` has been removed and can no longer be used. `Tab` should be used instead.
- 🆕 The previously deprecated `HorizontalTabProps` has been removed and can no longer be used. `TabProps` should be used instead.
> __Note__ Related to `Tabs` (plural, container)
- *******

### Tag
- no major changes

### TagContainer
- no major changes

### Tile
- status ******
- isloading ******
- isdisabled ******

### TimePicker
- no major changes

### Toasts
- significant visual changes. 
- toasts can be in different corners. Is it in this release of react? ?????? **** check for modal/dialog also

### Tooltip
- no major changes

### Tree
- no longer transparent, has background

### UserIcon
- [See `Avatar`.](#user-content-avatar)

### UserIconGroup
- [See `AvatarGroup`.](#user-content-avatar-group) *SWAP BACK*

### Wizard
- `Wizard` has been deprecated in favor of `Stepper` and `WorkflowDiagram`. `Stepper` is used for the ‘basic’ and ‘long’ types of wizard. `WorkflowDiagram` is used for the ‘workflow’ type of wizard. Continue using property `type` for `Stepper`. `WorkflowDiagram` has no property `type` as there is only one type – workflow.
- `WizardProps` has been deprecated in favor of `StepperProps` and `WorkflowDiagramProps`.
- `WizardLocalization` has been deprecated in favor of `StepperLocalization`.

### WorkflowDiagram
- [See `Wizard`.](#user-content-wizard)

## Typography

### Anchor
- no major changes

### Blockquote
- no major changes

### Body

### Code

### Headline

### Keyboard Key

### Label
- disabled labels now have a different text color and appear gray and are visually different from regular labels

### Leading

### Small

### Subheading

### Text
- deprecation/consolidation **************

### Title

## Buttons
> __Note__ The following 3 points apply to most types of buttons.
- Class names for style type (eg. 'iui-cta', 'iui-high-visibility') have been converted into data attributes under the attribute name `data-iui-variant`. Instead of `classname = "iui-cta"` it is now `data-iui-variant = "cta"`.
- Class names for button size (eg. 'iui-small') have been converted into data attributes under the attribute name `data-iui-size`. Instead of `classname = "iui-small"` it is now `data-iui-size= "small"`.
- The class name for active buttons ('iui-active') has been converted into a data attribute under the attribute name `data-iui-active`. Instead of `classname = "iui-active"` it is now `data-iui-active = "true"`.

look at v1 for html and class name changes **********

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