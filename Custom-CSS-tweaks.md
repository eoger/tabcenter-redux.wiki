# For [userChrome.css](http://kb.mozillazine.org/index.php?title=UserChrome.css)

## Hide the horizontal tab strip [#15](https://github.com/eoger/tabcenter-redux/issues/15)
```css
#tabbrowser-tabs {
  visibility: collapse;
}
```

## Hide header at top of the sidebar

```css
#sidebar-box[sidebarcommand="_0ad88674-2b41-4cfb-99e3-e206c74a0076_-sidebar-action"] #sidebar-header {
  visibility: collapse;
}
```

## Reduce height of sidebar header

```css
#sidebar-box[sidebarcommand="_0ad88674-2b41-4cfb-99e3-e206c74a0076_-sidebar-action"] #sidebar-header * {
  margin-top: -3px !important;
  margin-bottom: -3px !important;
}