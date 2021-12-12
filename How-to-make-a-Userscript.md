Userscripts are simply just fancy Javascript files that get loaded onto certain pages you tell it to to interact with the page.

Now, I will show you the simplest way of making a userscript.

0. Make sure you have [Tampermonkey](https://www.tampermonkey.net/) installed on your browser. (And in this particular case, you also need [Underscript](https://feildmaster.github.io/UnderScript/) and [PrettyCards](https://github.com/CMD-God/prettycards/releases/latest), ofc.)
1. Make a file on your computer. Name it however you want, but set its extension to `.js`.
2. Open the file with an IDE or text editor. (Pls use something with [syntax highlighting](https://en.wikipedia.org/wiki/Syntax_highlighting), though. For your own sake.)
3. Copy paste this and change the values accordingly:

```js
// ==UserScript==
// @name THE_NAME_OF_YOUR_USERSCRIPT
// @namespace A_LINK_TO_YOUR_PAGE_OR_SMTH
// @version 0.1
// @description A short description of your userscript.
// @match https://*.undercards.net/*
// @exclude https://*.undercards.net/*/*
// @grant none
// @run-at document-body
// ==/UserScript==

// Code will come here later on.
```

Now, most of the things are either self-explanatory or can be left as-is because they were specifically made for Undercards . . .

However, here are some notes: 
- `// @version 0.1` can be replaced with anything, just make sure that you organize your versions so that they are in an ascending order of updates.
- `// @run-at document-body` is crucial here. While it is a default value this MUST be like this, otherwise everything will break again like in version 2.6.0.

And, yeah, that's pretty much the basics of how to make the simplest userscript.

You can test it by going to the file, left-click > Open As > Pick your browser of choice which has Tampermonkey installed.