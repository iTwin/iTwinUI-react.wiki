Lets start putting a list of breaking changes/amazing features for the V2 release of itwinui-react!

* Rename UserIcon -> Avatar. It can be used not only for user icons, but also to display images of product.. Its basically a circle container for what ever image you want to put there. https://csslayout.io/patterns/avatar/
* HorizontalTabs. Here we need to rethink the prop Labels, even the component name. Labels was supposed to get only content inside button, whereas now we support disabled button, sublabel, etc.. Which is already hard to code nicely with current API.