Plugins are the way to change the look and functionality of PencilBlue, which was designed, from the ground up, to be modified in almost any way imaginable. Plugins can be themes, feature additions, changes to core functionality, or even services that other plugins can build off of.

### The Basics of Plugins
All plugins are stored in the ```/plugins``` directory, where they have their own folder, each one with a unique name. PencilBlue comes out-of-the-box with five plugins:

* PencilBlue theme - the default theme of the platform ```/plugins/pencilblue```
* Portfolio theme - a theme designed for portfolio and brand sites ```/plugins/portfolio```
* Google Analytics - track site traffic with Google Analytics ```/plugins/ga```
* WordPress importer - import your WordPress blog into PencilBlue ```/plugins/wp_import```
* Sample plugin - an example plugin for developmer reference ```/plugins/sample```

### The details.json File
Every plugin must have a *details.json* file in the root of its directory. This file describes the plugin to PencilBlue and defines settings to be used when the plugin is installed. Here are the common variables in a *details.json* file:

|Variable|Description|
|--------|-----------|
|uid|The unique ID of the plugin. This should be the same as the name of the plugin's folder.|
|name|The name of the plugin to be displayed to the user.|
|description|The description of what the plugin does.|
|version|The current version of the plugin.|
|author|The creator of the plugin, including name, email, website, and individual contributors.|
|settings|Settings for the plugin that will be changeable by the user. They are an array of objects with the setting name and default value.|
|permissions|Routes for the plugins controllers that can only be accessed by users of a certain permission level or higher.|
|main_module|The main JavaScript file of the plugin. This file describes what the plugin will do on installation, removal, startup, and shutdown.|
|theme|Settings for theme plugins, including changeable settings and content templates that can be used for individual articles and pages.|