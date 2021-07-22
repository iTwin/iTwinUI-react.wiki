List of _planned_ breaking changes/features for the v2 release of iTwinUI-react:

- **Rename `UserIcon` → `Avatar`**.
Also, it can be used not only for user icons, but also to display images of product. It's basically a circular container for any kind of image. https://csslayout.io/patterns/avatar/

- **`HorizontalTabs`**.
Here we need to rethink the `labels` prop, and even the component name. Originally, `labels` was supposed to only get the content inside button, whereas now we support disabled button, sublabel, etc, all of which is hard to do while maintaining backwards compatibility (see [#181](https://github.com/iTwin/iTwinUI-react/pull/181)).

- **`Table`** columns.
Currently if you want to have a simple table, you need to wrap columns with a parent column. This was done by mistake and `Table` should accept columns list without parent column (see [#153](https://github.com/iTwin/iTwinUI-react/issues/153)).

- **`Modal`** common props.
Style and className are applied on different parts of modal (overlay and modal itself). Review and decide, how we want those to work. Usually we apply both on the same element of the component.


---

Components/props to rename (discussable):

- **`MenuItem`** props: `badge` → `endIcon` and `icon` → `startIcon`.

- **`Body` → `Text`**. Current name is easily confused with html `body` element.