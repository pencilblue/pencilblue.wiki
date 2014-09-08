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

The previous code does the following:

1. Creates a controller called *AdminIndexController*.
2. Extends the controller with the PencilBlue base controller, which contains standard controller elements, including an object instance of the template service.
3. In the render function, tells the template service to load the *admin/index* template and receives the result in a callback function.
4. Uses the render function's callback function to tell PencilBlue that the content to render is the result from the template service load.

### Global Directives
HTML templates can contain several globally accessible directives that will automatically add dynamic content to pages. There are three major global directives:

* ```^tmp_[subtemplate]^```: subloads a template
* ```^loc_[localizaton_key]^```: loads localized text
* ```^analytics^```: loads code for installed analytics providers

Using all three, the *admin/index* template might look like this:

```HTML
<!-- Loads template at admin/head.html -->
^tmp_admin=head^
<div class="container">
    <!-- Retrieves the HELLO_WORLD localized text -->
    ^loc_HELLO_WORLD^
</div>
<!-- Loads analytics code -->
^analytics^
<!-- Loads template at admin/footer.html -->
^tmp_admin=footer^
```

After being loaded through the template service, output of this page might look like this:

```HTML
<html>
    <head>
        <title>My Site</title>
    </head>
    <body>
        <div class="container">
            Hello World
        </div>
        <script>(function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,'script','//www.google-analytics.com/analytics.js','ga');ga('create', 'UA-1234567-8', 'mysite.com');ga('send', 'pageview');</script>
    </body>
</html>
```