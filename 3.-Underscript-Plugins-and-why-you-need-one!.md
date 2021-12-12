
Let's face it, Feildmaster has put A LOT on the table over the years, and that includes a useful API, an event system I share with him, and many many user-experience features I often built upon.

But what does that have to do with MY API?

Well, my API also uses Underscript's event system in order to communicate when the precise time is to do some things, such as adding custom cards, where if they get added before they will bug out, and if they get added too late, then they might not appear on the list. ¯\_(ツ)_/¯

So, how does one make an Underscript Plug-In?

Well, after you have your userscript, all you have to do is type in something along the lines of:

```js
var plugin = window.underscript.plugin("THE_NAME_OF_MY_PLUGIN");
```

This will register that you want to do stuff with underscript, and it gives you the plug-in object to work with.

Congratulations, you did it!