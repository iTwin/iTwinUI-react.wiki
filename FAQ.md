_Don't see your problem listed here? You can create a [discussion](https://github.com/iTwin/iTwinUI-react/discussions) or [issue](https://github.com/iTwin/iTwinUI-react/issues)._

## Popover (tooltips, dropdowns, etc)

Our popover components wrap an external library called [tippy.js](https://atomiks.github.io/tippyjs/). We recommend going through their documentation if you have trouble using them.

### My tooltip does not show up on hover.

This can happen if the child component does not forward its ref ([see docs](https://github.com/atomiks/tippyjs-react#component-children)). It can also happen if the child component is disabled. One workaround is to **wrap your content** in a `div` or `span`.

### My tooltip appears cut off!

This can happen due to the parent container using CSS `overflow` or `position: absolute` or `z-index` stacking contexts. (By default, Tooltip is appended to the parent container.) The workaround is to **use `appendTo={() => document.body}`**. 

---

## Table

Our table is a styled wrapper around [react-table](https://react-table.tanstack.com/). We recommend going through their documentation and issues before opening new issues in iTwinUI-react.

### Missing table features

If you find that the table is missing a feature that you want, chances are there is already an existing issue for it. You can upvote 👍 the relevant issue (and/or leave a comment) to help us prioritize it.

- [Resizable columns](https://github.com/iTwin/iTwinUI-react/issues/84)
- [Virtualized rows](https://github.com/iTwin/iTwinUI-react/issues/157)
- [Pagination](https://github.com/iTwin/iTwinUI-react/issues/159)
- [Expandable sub-rows](https://github.com/iTwin/iTwinUI-react/issues/192)

### Using react-table v6 locally and iTwinUI-react

iTwinUI-react uses v7 and sometimes people get some build or runtime errors, if they use react-table v6. To solve this, we suggest to use alias for the local package. In `package.json` have something like that:
```
...
"react-table-v6": "npm:react-table@^6.11.5"
...
"@types/react-table-v6: "npm:@types/react-table@^6.8.8"
...
```