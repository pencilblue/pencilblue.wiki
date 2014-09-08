The config.json file allows you to modify the core application settings for PencilBlue. Anything that is set in the core config file, located at ```/include/config.js```, can be overwritten.

### Creating the config.json File
**Note:** if you installed PencilBlue via [pencilblue-cli](https://www.npmjs.org/package/pencilblue-cli), your config.json file will already be created and located in the root directory of your installation.

1. Copy the supplied sample.config.json file and save it as config.json, either in the root directory of your installation or ```/etc/pencilblue/config.json```. PencilBlue will load the file from either location.
2. Open the config.json file and edit it to meet your desired configuration.

### Common config.json Variables
|Variable Name|Description|
|-------------|-----------|
|siteName|The name of your site that will display in page titles.|
|siteRoot|The main URL of your site (e.g., http://pencilblue.org).|
|siteIP|The IP address of your site. This can also be localhost or your domain, depending on the installation.|
|log_level|The amount of console output PencilBlue will generate (info, debug, silly).|
|db|The database settings, including type, server URLs, database name, and the write concern. This doesn't need to be changed on localhost installations.|
|cache|Turns on and off the cache and sets whether Redis or FakeRedis is used.|
|settings|Whether to cache the site's settings in memory or an actual cache.|
|templates|Whether to cache the site's HTML templates in memory or an actual cache.|

### Other Variables
Any other variable in the config object file at ```/include/config.js``` can be overridden by including it in the config.json file.