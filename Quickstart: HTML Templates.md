HTML templates are definitions of page views that get populated with relevant information. PencilBlue uses the common Model/View/Controller structure, where templates are loaded by page controllers (application logic files) and modified by information from the database, before being sent to the user's browser as a completed page.

On top of traditional MVC structure, PencilBlue HTML templates also utilize a hierarchical loading pattern, where plugins override core templates. They also use both static and configurable directives that allow the injection of complicated data outputs.

### The Template Service
The PencilBlue [template service](https://github.com/pencilblue/pencilblue/blob/master/include/service/entities/template_service.js), located at ```/include/service/entities/template_service.js```, loads HTML templates into controllers and overwrites directives with the proper content. If we wanted to load a template located at ```/templates/admin/index.html`` and output its raw content, we would use the following code in a controller:

```JavaScript
// Instantiate the controller
function AdminIndexController(){};

// AdminIndexController inherits the PencilBlue base controller
util.inherits(AdminIndexController, pb.BaseController);

// The render function is called by the router to render the page
AdminIndexController.prototype.render = function(cb) {
    // The template service is located at this.ts in BaseController
    this.ts.load('admin/index', function(error, result) {
        // Call the callback function with content set to the result of the template loading
        cb({content: result});
    });
};
```