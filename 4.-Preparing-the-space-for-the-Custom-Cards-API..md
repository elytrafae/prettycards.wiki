Now that you have your very basic userscript and Underscript Plugin, it's time to use these two to use my API.

All you have to do here is to just write this after the plugin initialization:

```js
plugin.events.on("PrettyCards:customCards", function () {
	var c = window.prettycards.newCollection({
		name: "My Card Set!",
		author: "YOUR_NAME",
		note: `This is my custom card set and I can describe its purpose here!`
	});

	// More content will be added here!
})
```

Ok, but what exactly is this "collection" thing?

Well, it is a separate space for your content and your content only! Here, card sets will be separated in collections so that others doing same things will not get entangled by what you're doing and vice-versa. This is also the main object you'll be working with for the rest of your adventure, as well as the place where you will add EVERYTHING. Cards, Artifacts, Tribes, Souls, Keywords, load Fonts, preset values and prefixes for convenience etc.

Which is why it is very important to name it something short, but memorable so that you don't end up breaking your hands or your brain! ^^

On this topic, I should probably mention "Uniqueification", but that should be its own page!