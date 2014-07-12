Changes to the details.json file:

Optional block of:
```javascript
...
"dependencies": {
    "async": "0.2.9",
    "cookies": "0.4.0",
    "fakeredis": "0.2.0",
    "formidable": "1.0.14",
    "htmlencode": "0.0.4",
    "locale": "*"
}
...
```

Details file validator function must be updated to check format of block.
Does the "npm" node module support verifying a dependency exists?

OnInstall:
Must call upon the "npm" module to attempt to install all dependencies.  This must be an action that gets triggered across all of the processes in the cluster.  Will need to trigger a verify cluster command to ensure that the plugin can be installed on every machine.  Then followed by an install command. 

PluginService Require function:
Add a function "require" to the plugin service:
```javascript
PluginService.require = function(pluginUid, moduleInPluginNodeModulesDir) {
    //verify both parameters exist and are strings

    //create path to module

    //attempt to load module

    //return module export
};


Do we load all dependencies for a plugin at runtime?  
* What is the memory impact of doing that?
* Any security concerns?
* Is it better to let the plugins manage when modules should be loaded.  If they need them all at the start they can be required from the plugin's onStart function.


Blockers:
Ability to receive responses from members of the cluster to a command (two-way communication).


Workarounds:
The above blocker can be worked around as long as the environment is 1 process.