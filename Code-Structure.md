### Code Structure

The code is written in vanilla JS and is modularised to make it easier to set up the framework. This has a number of advantages. It allows us to divide up the functionality of our application, offer code reusability and extend the code easily in the event that it forms the basis of a new, analogous program.
>The following provides an overview of the code structure of the todo application.
>To view the actual code, please click on the file name.

[app.js](https://github.com/ahawkes77/todo_list/blob/master/js/app.js) This sets up a brand new todo list.
[controller.js](https://github.com/ahawkes77/todo_list/blob/master/js/controller.js) – This takes a model and view and acts as the controller between them. It also: 
-	loads and initialises the view 
-	Will get all items and display them in the todo-list 
-	Renders all active and completed tasks
-	Triggers, finishes and cancels the item editing mode successfully 
-	By giving item an ID it will find the DOM element matching that ID, remove it from the DOM and also remove it from storage 
-	Will remove all completed items from the DOM and storage 
-	Gives it an ID of a model and a checkbox and it will update the item in storage based on the checkbox’s state 
-	Will toggle ALL checkboxes’ on/off state and completeness of models. 
-	Updates the pieces of the page which change, depending on the remaining number of todos
-	Re-filters the todo items based on the active route 
-	Forces a re-painting of todo items 
-	Update the elements on the page, which change with each completed todo 
-	If the last active route isn’t “ALL” or we’re switching routes, we re-create the todo item elements
-	Store a reference to the active route, allowing us to re-filter todo items as they are marked complete or incomplete.

[helpers.js](https://github.com/ahawkes77/todo_list/blob/master/js/helpers.js) This attaches a handler to event for all elements that match the selector, now or in the future, based on a root element.

[model.js](https://github.com/ahawkes77/todo_list/blob/master/js/model.js) – This creates a new Model instance and hooks up the storage. It creates a new todo model as well as finds and returns a model in storage. If no query is given, it will simply return everything. If you pass in a string or a number, it will look that up as the ID of the model to find. Lastly, you can pass it an object to match against.  It Updates a model by giving it an ID, data to update and a callback to fire when the update is complete. It will remove a model from storage  and return  a count of all todos;

[store.js](https://github.com/ahawkes77/todo_list/blob/master/js/store.js)  This creates a new client side storage object and will create an empty collection if no collection already exists. It finds items based on a query given to a JS object and will retrieve all data from the collection. It will save the given data to the DB. If no item exists, it will create a new item, otherwise it will simply update an existing item’s properties. If an ID was actually given, it will find the item and update each property. It will remove an item from the Store based on its ID.
[template.js](https://github.com/ahawkes77/todo_list/blob/master/js/template.js) This sets up defaults for all the Template methods such as a default template. It creates an li HTML string and returns it for placement in your app. Note – in real life, you should be using a templating engine such as Mustache or Handlebars, however, this is a vanilla js example. Displays a counter of how many to dos are left to complete. Updates the text within the “clear completed” button.

[view.js](https://github.com/ahawkes77/todo_list/blob/master/js/view.js) - View that abstracts away the browser’s DOM completely. It has two simple entry points:
- bind (eventName, handler): takes a todo application event and registers the handler;
- render(command, parameterObject): renders the given command with the options.
