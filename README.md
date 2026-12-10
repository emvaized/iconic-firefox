# Iconic Firefox 🦊 
[![](https://shields.io/badge/Ko--fi-Support_project-ff5f5f?logo=Ko-Fi&style=for-the-badgeKo-fi)](https://ko-fi.com/emvaized)

This CSS snippet adds back icons for most context and popup menu entries in Firefox. Originally published as [Gist](https://gist.github.com/emvaized/a379d61ed8970e5711ca7278a39c1895).

## Features ##
- Adds icon to almost every entry in context menus and toolbar popups
- Uses only Firefox's built-in icons for optimal performance and authentic look
- Adds checkbox decoration to toggle-able menu items (such as "Loop" for video context menu)
- Icons are slightly dimmed relative to the text (75% opacity). Can be modified by `--uc-popup-menu-icon-color` variable
- Shows favicon of selected search engine for the "Search selected text in ..." context menu entry 

![ff-context-menu-icons](./assets/banner.png) 

## Installation
Just add the code to your `userChrome.css` file, or import it as a separate file with `@import url(iconic_firefox.css);`. 
If you need help setting up the userChrome file, refer to the [guide](https://www.userchrome.org/). 

## Custom icons
This snippet uses only built-in icons of Firefox, which I carefully selected using [this guide](https://support.mozilla.org/gl/questions/961818). 

Here are some examples: 

| Icon URL | URL in the browser |
|---|---|
chrome://browser/skin/* | resource:///chrome/browser/skin/classic/browser/ (/browser/omni.ja) | 
chrome://global/skin/* | resource://gre/chrome/toolkit/skin/classic/global/ (/omni.ja) (/browser/omni.ja) | 
chrome://mozapps/skin/* | resource://gre/chrome/toolkit/skin/classic/mozapps/  |

---

To make it easier to look for specific icons, you can also use this small bookmarklet I wrote. Just save it as a bookmark, run on any of these pages, and it will show previews for all icons right next to them: 

```
javascript:document.querySelectorAll('.file').forEach((tile) => { const iconUrl = tile.href; if (!iconUrl.includes('.svg')) return; const image = tile.firstChild; image.src = iconUrl + '?size=16'; image.style.objectFit = 'contain'; })
```

---

If you don't like some of the icons I used, you can easily change to the custom ones. You can even use your own SVG markup like this: 
```
background-image:url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg">...</svg>');
```