Controllers are what contain the logic of your PencilBlue website. They are the middlemen between your data and [HTML templates](https://github.com/pencilblue/pencilblue/wiki/Quickstart:-HTML-Templates), pulling information from the database and fitting it into a layout for user consumption.

### The Base Controller
The PencilBlue base controller, located at ```/controllers/base_controller.js``` contains the necessary variables and functions for rendering a page and configuring routes to itself. All controllers in PencilBlue extend the BaseController or other controllers that are derived from the base controller themselves.

The following JavaScript code instantiates a new controller and has it extend BaseController.

```JavaScript
var MyController = function(){};

//inheritance
util.inherits(MyController, pb.BaseController);
```

### Rendering Pages
