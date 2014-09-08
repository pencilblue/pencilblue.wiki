HTML templates are definitions of page views that get populated with relevant information. PencilBlue uses the common Model/View/Controller structure, where templates are loaded by page controllers (application logic files) and modified by information from the database, before being sent to the user's browser as a completed page.

On top of traditional MVC structure, PencilBlue HTML templates also utilize a hierarchical loading pattern, where plugins override core templates. They also use both static and configurable directives that allow the injection of complicated data outputs.

### The Template Service
The PencilBlue [template service](https://github.com/pencilblue/pencilblue/blob/master/include/service/entities/template_service.js), located at ```/include/service/entities/template_service.js```, loads HTML templates into controllers and overwrites directives with their proper content.