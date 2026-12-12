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

Here is an example: 

| Icon URL | URL in the browser |
|---|---|
chrome://browser/skin/* | resource:///chrome/browser/skin/classic/browser/  | 
chrome://global/skin/* | resource://gre/chrome/toolkit/skin/classic/global/ | 
chrome://mozapps/skin/* | resource://gre/chrome/toolkit/skin/classic/mozapps/  |

---

To make it easier to look for specific icons, you can also use this small bookmarklet I wrote. Just save it as a bookmark, run on any of these pages, and it will show previews for all icons right next to them: 

```
javascript:document.querySelectorAll('.file').forEach((tile) => { const iconUrl = tile.href; if (!iconUrl.includes('.svg') && !iconUrl.includes('.png')) return; const image = tile.firstChild; image.src = iconUrl + '?size=16'; image.style.objectFit = 'contain'; })
```

---

If you don't like some of the icons I used, you can easily change to the custom ones. You can even use your own SVG markup like this: 
```
background-image:url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg">...</svg>');
```

<details>
<summary>Example of a custom icons for the "Send by email" and "Copy link" actions</summary>

```
menuitem[data-l10n-id$="-email"],
menuitem[data-l10n-id$="-email-link"]{
background-image:url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16"><path fill="context-fill" d="M2.94 2.1h10.12a2.44 2.44 0 0 1 2.43 2.3v7.26a2.44 2.44 0 0 1-2.3 2.43H2.95a2.44 2.44 0 0 1-2.43-2.3V4.55a2.44 2.44 0 0 1 2.3-2.43zh10.12zm11.43 4.03-6.1 3.22a.6.6 0 0 1-.46.03l-.07-.03-6.11-3.22v5.53a1.3 1.3 0 0 0 1.2 1.3l.11.01h10.12a1.3 1.3 0 0 0 1.3-1.2l.01-.1zm-1.31-2.9H2.94a1.3 1.3 0 0 0-1.3 1.2l-.01.11v.32L8 8.21l6.37-3.35v-.32a1.3 1.3 0 0 0-1.2-1.3z"/></svg>');
}
```

```
menuitem[data-l10n-id*="-copy-"][data-l10n-id*="-link"]:not(.menuitem-iconic){
background-image:url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="context-fill"><path d="M2.7 9q.6.6 1.4.6T5.5 9l.3-.3-1-1-.3.3q-.4.5-.8 0L1.6 6a.6.6 0 0 1 0-1L5 1.7q.4-.4.8 0l2.1 2 .2.5-.2.4-.3.3 1 1 .3-.3Q10.2 4 9 2.7L7 .6a2 2 0 0 0-3 0L.7 4a2 2 0 0 0 0 2.8zm3-4.3-1 1 5.6 5.6 1-1zM10.5 16a2 2 0 0 1-1.4-.6L7 13.3a2 2 0 0 1 0-2.8l.3-.3 1 1-.3.3-.2.4q0 .3.2.4l2 2.1q.5.5 1 0l3.4-3.5q.5-.4 0-.8l-2-2.1a1 1 0 0 0-.9 0l-.3.3-1-1 .3-.3a2 2 0 0 1 2.8 0l2.1 2q1.2 1.5 0 3L12 15.3a2 2 0 0 1-1.4.6"/></svg>');
}
```
</details>