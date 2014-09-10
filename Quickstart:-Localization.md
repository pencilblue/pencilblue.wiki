Internet users speaks many languages and a top-tier content management has to be able to support any language you might throw at it. Because of this, we built PencilBlue, from the ground up, to be localizable. Any static content on your site can be easily set up to work in multiple languages.

Localization is automatically driven by the user's preferred language in their browser. As long as a matching language definition exists, that language will be displayed in the user's browser.

### The Localization Directive
To localize a string in [HTML templates](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-HTML-Templates), the ```^loc_[localization_key]^``` directive is used. PencilBlue comes with a core localization setup in the ```/public/localization/``` folder. These are the default keys that can be called with the localization directive.

For example, to display the localized text for "left," "right," and "center," the following localization directives would be used.

```HTML
<div>^loc_LEFT^</div>
<div>^loc_RIGHT^</div>
<div>^loc_CENTER^</div>
```

The resulting English output, loaded from ```/public/localization/en-us.js```, would be:

```
Left
Right
Center
```

### Adding Custom Localization to Your Plugins
Any plugin can define it's own localization keys and values in any number of languages. 