**Jump to:**

* [The Base Controller](#the-base-controller)
* [Rendering Pages](#rendering-pages)
* [Registering Routes](#registering-routes)
* [Putting It All Together](#putting-it-all-together)

Controllers are what contain the logic of your PencilBlue website. They are the middlemen between your data and [HTML templates](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-HTML-Templates), pulling information from the database and fitting it into a layout for user consumption.

### The Base Controller
The PencilBlue base controller, located at ```/controllers/base_controller.js```, contains the necessary variables and functions for rendering a page and defining routes to itself. All controllers in PencilBlue extend the BaseController - or extend other controllers that are derived from the base controller themselves.

The following JavaScript code instantiates a new controller and has it extend BaseController.

```JavaScript
var MyController = function(){};

// Extend the base controller
util.inherits(MyController, pb.BaseController);
```

### Rendering Pages
When a controller is loaded, the application will attempt to run the controller's *render* function. This function has a single parameter of a callback function to return the content to be rendered, including HTML header information like content-type and status code.

The following Javascript instantiates a controller and returns a string as an HTML output with the render function.

```JavaScript
var MyController = function(){};

// Extend the base controller
util.inherits(MyController, pb.BaseController);

MyController.prototype.render = function(cb) {
    var output = {
        content_type: 'text/html',
        code: 200,
        content: 'Hello, World'
    };
    cb(output);
};
```

Very few pages are going to render hardcoded strings. Most of them will load a HTML template with the template service, like in the following example.

```JavaScript
var MyController = function(){};

// Extend the base controller
util.inherits(MyController, pb.BaseController);

MyController.prototype.render = function(cb) {
    var output = {
        content_type: 'text/html',
        code: 200
    };
    this.ts.load('hello_world', function(error, result) {
        output.content = result;
        cb(output);
    });
};
```

### Registering Routes
Your plugins' custom controllers will need to register new routes or override existing ones. This is accomplished with the *getRoutes* function in your controller. Note that the *getRoutes* function is tied directly to the controller and not its prototype.

```JavaScript
MyController.getRoutes = function(cb) {
    var routes = [{
        // Only allow registered users to see the page
        method: 'get',
        path: "/hello-world",
        auth_required: true,
        access_level: ACCESS_USER,
        content_type: 'text/html'
    }, {
        // Override the home page
        method: 'get',
        path: "/",
        auth_required: false,
        content_type: 'text/html'
    }];
    cb(null, routes);
};
```

### Putting It All Together
With all the pieces in place, a basic but complete controller might look like the following example.

```JavaScript
// Instantiate the controller
var MyController = function(){};

// Extend the base controller
util.inherits(MyController, pb.BaseController);

// Define the content to be rendered
MyController.prototype.render = function(cb) {
    var output = {
        content_type: 'text/html',
        code: 200
    };
    this.ts.load('hello_world', function(error, result) {
        output.content = result;
        cb(output);
    });
};

// Define the routes for the controller
MyController.getRoutes = function(cb) {
    var routes = [{
        method: 'get',
        path: "/hello-world",
        auth_required: false,
        content_type: 'text/html'
    }];
    cb(null, routes);
};

// Export the controller so it can be loaded into the application
module.exports = MyController;
```