_Don't see your problem listed here? You can create a [discussion](https://github.com/iTwin/iTwinUI-react/discussions) or [issue](https://github.com/iTwin/iTwinUI-react/issues)._

## General

### iTwinUI packages

<details>
<summary>What is the difference between iTwinUI-css and iTwinUI-react? Do I need one or both?</summary>

The base [iTwinUI-css](https://github.com/iTwin/iTwinUI) package is meant to offer standalone component styling, as well as Sass variables for spacing, color, etc.

The iTwinUI-react package depends on and uses styles from the base iTwinUI-css package to offer React components.

If you only need to use the components in isolation, you only need to install iTwinUI-react. But if you're building a complete app, you might also need to make use of the Sass variables exported in iTwinUI-css.
</details>

---

## Components

### Popover (tooltips, dropdowns, etc)

Our popover components wrap an external library called [tippy.js](https://atomiks.github.io/tippyjs/). We recommend going through their documentation if you have trouble using them.

<details>
<summary>My tooltip does not show up on hover.</summary>

This can happen if the child component does not forward its ref ([see docs](https://github.com/atomiks/tippyjs-react#component-children)). It can also happen if the child component is disabled. One workaround is to **wrap your content** in a `div` or `span`.
</details>

<details>
<summary>My tooltip appears cut off!</summary>

This can happen due to the parent container using CSS `overflow` or `position: absolute` or `z-index` stacking contexts. (By default, Tooltip is appended to the parent container.) The workaround is to **use `appendTo={() => document.body}`**. 
</details>

<details>
<summary>I want to show my tooltip on a different element</summary>

If you want your popover to be triggered on an element that is not a direct child, you can use the [`reference`](https://github.com/atomiks/tippyjs-react/#reference-reactrefobject--element) prop.
</details>

### Table

Our table is a styled wrapper around [react-table](https://react-table.tanstack.com/). We recommend going through their documentation and issues before opening new issues in iTwinUI-react.

<details>
<summary>Missing table features</summary>

If you find that our table is missing a feature, there may already be an existing issue for it. You can upvote 👍 the relevant issue (and/or leave a comment) to help us prioritize it.

- [Resizable columns](https://github.com/iTwin/iTwinUI-react/issues/84)
- [Virtualized rows](https://github.com/iTwin/iTwinUI-react/issues/157)
- [Pagination](https://github.com/iTwin/iTwinUI-react/issues/159)
- [Expandable sub-rows](https://github.com/iTwin/iTwinUI-react/issues/192)
</details>

<details>
<summary>Conflicts with react-table v6</summary>

iTwinUI-react uses react-table v7, which can cause problems if your project is also using react-table v6. It can help to use custom aliases in package.json for both react-table v6 and its types:

```
...
"react-table-v6": "npm:react-table@^6.11.5"
...
"@types/react-table-v6: "npm:@types/react-table@^6.8.8"
...
```
</details>