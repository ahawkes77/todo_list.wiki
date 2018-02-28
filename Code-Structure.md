### Code Structure

The code is written in vanilla JS and is modularised to make it easier to set up the framework. This has a number of advantages:

Simplifying dependency management

Code Organization: let us divide up functionality of our application, provide encapsulation

Offers code reusability

Decoupling (easing pain in refactoring)

Code Extensibility

>An overview of the code structure of the todo application.
>To view the actual code, please click on the file name.

[app.js](https://github.com/ahawkes77/todo_list/blob/master/js/app.js) - sets up brand new todo list

[controller.js](https://github.com/ahawkes77/todo_list/blob/master/js/controller.js) - takes a model and view and acts as the controller between them / loads and initialises the view / An event to fire on load. Will get all items and display them in the todo-list / Renders all active tasks / Renders all completed tasks / An event to fire whenever you want to add an item. Simply pass in the event object and it will handle the DOM insertion and saving of the new item. / Triggers the item editing mode / Finishes the item editing mode successfully / Cancels the item editing mode / By giving it an ID it will find the DOM element matching that ID, remove it from the DOM and also remove it from storage / Will remove all completed items from the DOM and storage / Give it an ID of a model and a checkbox and it will update the item in storage based on the checkbox’s state / Will toggle ALL checkboxes’ on/off state and completeness of models. Just pass in the event object / Updates the pieces of the page which change, depending on the remaining number of todos / Re-filters the todo items based on the active route / forces a re-painting of todo items / Update the elements on the page, which change with each completed todo / If the last active route isn’t “ALL” or we’re switching routes, we re-create the todo item elements, calling: … / Simply updates the filter nav’s selected states / store a reference to the active route, allowing us to re-filter todo items as they are marked complete or incomplete.

[helpers.js](https://github.com/ahawkes77/todo_list/blob/master/js/helpers.js) - attach a handler to event for all elements that match the selector, now or in the future, based on a root element

[model.js](https://github.com/ahawkes77/todo_list/blob/master/js/model.js) - creates a new Model instance and hooks up the storage / creates a new todo model / finds and returns a model in storage. If no query is given, it will simply return everything. If you pass in a string or a number, it will look that up as the ID of the model to find. Lastly, you can pass it an object to match against. / Updates a model by giving it an ID, data to update and a callback to fire when the update is complete. / removes a model from storage / returns a count of all todos;

[store.js](https://github.com/ahawkes77/todo_list/blob/master/js/store.js) - creates a new client side storage object and will create an empty collection if no collection already exists / Finds items based on a query given to a JS object / Will retrieve all data from the collection / Will save the given data to the DB. If no item exists, it will create a new item, otherwise it will simply update an existing item’s properties. / Generate an ID / If an ID was actually given, find the item and update each property / Assign an ID / Will remove an item from the Store based on its ID / Will drop all storage and start fresh /

[template.js](https://github.com/ahawkes77/todo_list/blob/master/js/template.js) - sets up defaults for all the Template methods such as a default template / Creates an li HTML string and returns it for placement in your app. Note – in real life, you should be using a templating engine such as Mustache or Handlebars, however, this is a vanilla js example. / Displays a counter of how many to dos are left to complete / Updates the text within the “clear completed” button /

[view.js](https://github.com/ahawkes77/todo_list/blob/master/js/view.js) - view that abstracts away the browser’s DOM completely. It has two simple entry points:
- bind (eventName, handler): takes a todo application event and registers the handler;
- render(command, parameterObject): renders the given command with the options.
