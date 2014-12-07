**Jump to:**

* [The Base Controller](#the-base-controller)
* [Rendering Pages](#rendering-pages)
* [Registering Routes](#registering-routes)
* [Putting It All Together](#putting-it-all-together)

Controllers are what contain the logic of your PencilBlue website. They are the middlemen between your data and [HTML templates](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-HTML-Templates), pulling information from the database and fitting it into a layout for user consumption.

### The Base Controller
The PencilBlue base controller, located at ```/controllers/base_controller.js```, contains the necessary variables and functions for rendering a page and defining routes to itself. All controllers in PencilBlue extend the BaseController, or extend other controllers that are derived from the base controller themselves.

The following JavaScript code defines a new controller prototype and has it extend BaseController.

```JavaScript
function MyController(){};

// Extend the base controller
util.inherits(MyController, pb.BaseController);

module.exports = MyController;
```

### Rendering Pages
When an incoming request's HTTP verb and URL match that of a registered controller, the RequestHandler will instantiate the controller and initialize it by calling the ```init``` function.  The RequestHandler will then proceed to call either the function that matches the specified handler or the ```render``` function by default. The handler function will always be passed a single parameter of a callback function to return the content to be rendered, including HTML header information like content-type and status code.

The following Javascript declares a controller that returns a string as an HTML output with the render function.

```JavaScript
function MyController(){};

// Extend the base controller
util.inherits(MyController, pb.BaseController);

MyController.prototype.render = function(cb) {
    var output = {
        content_type: 'text/html',
        code: 200,
        content: '<h1>Hello, World</h1>'
    };
    cb(output);
};
```

Very few pages are going to render hardcoded strings. Most of them will load a HTML template with the template service, like in the following example.

```JavaScript
function MyController(){};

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
/**
 * Provides the routes that are to be handled by an instance of this prototype.  
 * The route provides a definition of path, permissions, authentication, and 
 * expected content type. 
 * Method is optional
 * Path is required
 * Permissions are optional
 * Access levels are optional
 * Content type is optional
 * 
 * @param cb A callback of the form: cb(error, array of objects)
 */
MyController.getRoutes = function(cb) {
	var routes = [
		{
            //This is the HTTP verb that should be used for the route.  If none 
            //is provided it is assumed to be executed for all routes.
	    	method: 'get',
            
            //This is the URL pattern that will be used to match against 
            //incoming requests to determine if this the controller to execute. 
            //The route handler supports parameters and wild cards such as: 
            //"/user/:id/*
	    	path: "/sample/random/text",
            
            //indicates if the route requires the user to be authenticated in 
            //order to access the resource.  Defaults to false.
	    	auth_required: true,
            
            //specifies the role that is required of the authenticated user.  
            //Defaults to no role
	    	access_level: ACCESS_USER,
            
            //specifies the specific permissions that are required by users in 
            //order to access the resource.  The permissions are AND'ed 
            //together. Defaults to []
	    	permissions: ["sample_view"],
            
            //Indicates the content type that will be returned to the 
            //requesting client. Defaults to "text/html"
	    	content_type: 'text/html',
            
            //specifies the controller prototype instance function that will be 
            //called to handle the incoming request.  Defaults to "render"
            handler: "getRandomText"
		},
//		{ //Use the setup below to override the home page when your plugin is set as the active theme
//	    	method: 'get',
//	    	path: "/",
//	    	auth_required: false,
//	    	content_type: 'text/html'
//		}
	];
	cb(null, routes);
};
```

### Putting It All Together
With all the pieces in place, a basic but complete controller might look like the following example.

```JavaScript
// Instantiate the controller
function MyController(){};

// Extend the base controller
util.inherits(MyController, pb.BaseController);

// Define the content to be rendered
MyController.prototype.helloWord = function(cb) {
    var output = {

        //specify the content here or when you declare the route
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
        handler: 'helloWorld',
        auth_required: false,
        content_type: 'text/html'
    }];
    cb(null, routes);
};

// Export the controller so it can be loaded into the application
module.exports = MyController;
```