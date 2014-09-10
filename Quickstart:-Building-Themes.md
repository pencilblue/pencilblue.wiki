**Note:** you may want to read [HTML Templates](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-HTML-Templates), [Controllers](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-Controllers), and [Plugins](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-Plugins) before starting this quickstart subject. They cover the more general topics of setting up a plugin and providing alternate templates for existing PencilBlue pages.

Themes are an integral part of website development with PencilBlue, and we've added multiple tools to simplify the process for developers. From [hierarchical loading](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-HTML-Templates#hierarchical-loading-of-templates) of templates, to built-in [localization](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-Localization), to a slew of services designed to easily retrieve the data you need, you'll find that building themes for PencilBlue is a quick and repeatable process.

### Create the Plugin
For this quickstart, we'll be creating a theme called "Company Website." Create a new plugin in ```/plugins/company/``` and add a *details.json* file with the following content:

```JSON
{
    "uid": "company",
    "name": "Company Website",
    "description": "A company website theme example.",
    "version": "0.0.1",
    "icon": "/imgs/sample.ico",
    "author": {
        "name": "John Doe",
        "email": "john.doe@customdev.com",
        "website": "http://www.customdev.com",
        "contributors": [
            {
                "name": "Jane Doe",
                "email": "jane.doe@customdev.com"
            }
        ]
    },
    "settings": [],
    "permissions": {
        "ACCESS_USER": [],
        "ACCESS_WRITER": [],
        "ACCESS_EDITOR": [],
        "ACCESS_MANAGING_EDITOR": []
    },
    "main_module": {
        "path": "company.js"
    },
    "theme": {
        "settings": [],
        "content_templates":[]
    }
}
```

### Build a Custom Page
Many themes are tailored to the a certain niche of website and offer the creation and management of pages that are expected of their genre. The home page of one theme might be a blog feed, like the default PencilBlue theme, while another might be a landing page with information on a company, like the Portfolio theme. For the latter type, the root route of PencilBlue must be overridden with a landing page controller.

Following the steps from the [controllers quickstart](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-Controllers#putting-it-all-together), we'll start by creating a basic controller for the landing page.

```JavaScript