# For Tab Center Redux
To add custom CSS for Tab Center Redux open about:addons in your browser bar. Then select "Tab Center Redux" and scroll to the bottom. There you'll find the custom CSS editor.

## Use reversed tab order [#202](https://github.com/eoger/tabcenter-redux/issues/202)
```css
#tablist {
  flex-direction: column-reverse;
  display: flex;
  flex: 0 0 auto;
}
.tab.pinned {
  order: 1;
}
```

## Hide the tab bar

(the one containing the new tab button/search)

```css
#topmenu {
  display: none;
}
```

## Hide the new tab button

```css
#newtab {
  display: none;
}
```

## Reduce the height of compact tabs
```css
#tablist.shrinked .tab:not(.pinned) {
  height: 29px;
}
```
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
```

## Floating auto-shrinking sidebar [#103](https://github.com/eoger/tabcenter-redux/issues/103)
```css
/* Windows users might also want to consider setting
 * browser.tabs.drawInTitlebar to false in about:config
 */

#tabbrowser-tabs {
  visibility: collapse !important;
}

#sidebar-box {
  overflow: hidden;
  min-width: 4vw;
  max-width: 4vw;
  position: fixed;
  transition: all 0.2s ease;
  border-right: 1px solid #ddd;
}

#sidebar-box:hover,
#sidebar-header,
#sidebar {
  min-width: 20vw !important;
  max-width: 20vw !important;
}

#sidebar-header,
#sidebar-splitter {
  display: none;
}

/*
 * ADJUST!
 * You need to subtract the height of the panels above sidebar: nav bar,
 * bokmarks bar, sidebar header, etc. -- whichever you have enabled.
 * 
 * 42px subtracted below is the height of the nav bar with default theme.
 * I don't have bookmarks bar enabled, and sidebar header is hidden with
 * CSS above, so this is all I need to do.
 * 
 * Compact theme nav bar height is 29px btw, if you use that.
 */
#sidebar {
  height: calc(100vh - 42px); 
}

#appcontent {
  margin-left: 4vw;
}

#main-window[inFullscreen][inDOMFullscreen] #appcontent {
  margin-left: 0;
}

#main-window[inFullscreen] #sidebar {
  height: 100vh;
}
```