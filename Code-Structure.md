### Code Structure

#### Configuration

The architecture of this code is built on MVC principles. This separates the JS code into three distinct components: 
* Model: manages the data, logic and rules of the application
* View: presents and visualises the model for the user
* Controller: accepts input and converts it to commands for either the model or the view

Structuring the code in this way has several advantages. The code can be better managed as the key functions are modularised and organised according to their use. This in turn enables greater opportunities for scaling up the application as the code can be reused and extended more easily.

For more information on MVC architecture, see these useful resources. 
* https://developer.chrome.com/apps/app_frameworks

#### JS files

The code is written in vanilla JS and is modularised to make it easier to set up the framework. This has a number of advantages. It allows us to divide up the functionality of our application, offer code reusability and extend the code easily in the event that it forms the basis of a new, analogous program.

>The following provides an overview of the code structure of the todo application.
>To view the actual code, please click on the file name. To see the individual functions, expand the description below.

[app.js](https://github.com/ahawkes77/todo_list/blob/master/js/app.js) 
<details>
 <summary>
This sets up a brand new todo list.
</summary>

    function Todo(name) {
		this.storage = new app.Store(name);
		this.model = new app.Model(this.storage);
		this.template = new app.Template();
		this.view = new app.View(this.template);
		this.controller = new app.Controller(this.model, this.view);
	}

	var todo = new Todo('todos-vanillajs');

	function setView() {
		todo.controller.setView(document.location.hash);
	}
	$on(window, 'load', setView);
	$on(window, 'hashchange', setView);
</details>

<br>

[controller.js](https://github.com/ahawkes77/todo_list/blob/master/js/controller.js)

<details>
  <summary>
This takes a model and view and acts as the controller between them.
  </summary>

          function Controller(model, view) {
		var self = this;
		self.model = model;
		self.view = view;

		self.view.bind('newTodo', function (title) {
			self.addItem(title);
		});

		self.view.bind('itemEdit', function (item) {
			self.editItem(item.id);
		});

		self.view.bind('itemEditDone', function (item) {
			self.editItemSave(item.id, item.title);
		});

		self.view.bind('itemEditCancel', function (item) {
			self.editItemCancel(item.id);
		});

		self.view.bind('itemRemove', function (item) {
			self.removeItem(item.id);
		});

		self.view.bind('itemToggle', function (item) {
			self.toggleComplete(item.id, item.completed);
		});

		self.view.bind('removeCompleted', function () {
			self.removeCompletedItems();
		});

		self.view.bind('toggleAll', function (status) {
			self.toggleAll(status.completed);
		});
	}

</details>

<details>
  <summary>
Loads and initialises the view 
  </summary>
	
        Controller.prototype.setView = function (locationHash) {
		var route = locationHash.split('/')[1];
		var page = route ||;
		this._updateFilterState(page);
	};

</details>

<details>
  <summary>
Will get all items and display them in the todo-list 
  </summary>

          Controller.prototype.showAll = function () {
		var self = this;
		self.model.read(function (data) {
			self.view.render('showEntries', data);
		});
	};
</details>

<details>
  <summary>
Renders all active and completed tasks
  </summary>

       Controller.prototype.showActive = function () {
		var self = this;
		self.model.read({ completed: false }, function (data) {
			self.view.render('showEntries', data);
		});
	};

	Controller.prototype.showCompleted = function () {
		var self = this;
		self.model.read({ completed: true }, function (data) {
			self.view.render('showEntries', data);
		});
	};
</details>

<details>
  <summary>
Triggers, finishes and cancels the item editing mode successfully 
  </summary>

        Controller.prototype.editItem = function (id) {
		var self = this;
		self.model.read(id, function (data) {
			self.view.render('editItem', {id: id, title: data[0].title});
		});
	};

	Controller.prototype.editItemSave = function (id, title) {
		var self = this;

		while (title[0] === " ") {
			title = title.slice(1);
		}

		while (title[title.length-1] === " ") {
			title = title.slice(0, -1);
		}

		if (title.length !== 0) {
			self.model.update(id, {title: title}, function () {
				self.view.render('editItemDone', {id: id, title: title});
			});
		} else {
			self.removeItem(id);
		}
	};

         Controller.prototype.editItemCancel = function (id) {
		var self = this;
		self.model.read(id, function (data) {
			self.view.render('editItemDone', {id: id, title: data[0].title});
		});
	};

</details>

<details>
  <summary>
By giving item an ID it will find the DOM element matching that ID, remove it from the DOM and also remove it from storage
  </summary>

      Controller.prototype.removeItem = function (id) {
		var self = this;
		var items;
		self.model.read(function(data) {
			items = data;
		});

		items.forEach(function(item) {
			if (item.id === id) {
				console.log("Element with ID: " + id + " has been removed.");
			}
		});

		self.model.remove(id, function () {
			self.view.render('removeItem', id);
		});

		self._filter();
	};

</details>
	
<details>
  <summary>
Will remove all completed items from the DOM and storage
  </summary>

	Controller.prototype.removeCompletedItems = function () {
		var self = this;
		self.model.read({ completed: true }, function (data) {
			data.forEach(function (item) {
				self.removeItem(item.id);
			});
		});

		self._filter();
	};
</details>
	 
<details>
  <summary>
Gives it an ID of a model and a checkbox and it will update the item in storage based on the checkbox’s state 
  </summary>

	Controller.prototype.toggleComplete = function (id, completed, silent) {
		var self = this;
		self.model.update(id, { completed: completed }, function () {
			self.view.render('elementComplete', {
				id: id,
				completed: completed
			});
		});

		if (!silent) {
			self._filter();
		}
	};
</details>
	 
<details>
  <summary>
Will toggle ALL checkboxes’ on/off state and completeness of models. 
  </summary>

	Controller.prototype.toggleAll = function (completed) {
		var self = this;
		self.model.read({ completed: !completed }, function (data) {
			data.forEach(function (item) {
				self.toggleComplete(item.id, completed, true);
			});
		});

		self._filter();
	};
</details>
	
<details>
  <summary>
Updates the pieces of the page which change, depending on the remaining number of todos
  </summary>

	Controller.prototype._updateCount = function () {
		var self = this;
		self.model.getCount(function (todos) {
			self.view.render('updateElementCount', todos.active);
			self.view.render('clearCompletedButton', {
				completed: todos.completed,
				visible: todos.completed > 0
			});

			self.view.render('toggleAll', {checked: todos.completed === todos.total});
			self.view.render('contentBlockVisibility', {visible: todos.total > 0});
		});
	};

</details>

<details>
  <summary>
Re-filters the todo items based on the active route 
  </summary>

	Controller.prototype._filter = function (force) {
		var activeRoute = this._activeRoute.charAt(0).toUpperCase() + this._activeRoute.substr(1);

		// Update the elements on the page, which change with each completed todo
		this._updateCount();

		// If the last active route isn't "All", or we're switching routes, we
		// re-create the todo item elements, calling:
		//   this.show[All|Active|Completed]();
		if (force || this._lastActiveRoute !== 'All' || this._lastActiveRoute !== activeRoute) {
			this['show' + activeRoute]();
		}

		this._lastActiveRoute = activeRoute;
	};
</details>
	

<details>
  <summary>
If the last active route isn’t “ALL” or we’re switching routes, we re-create the todo item elements
   </summary>

		if (force || this._lastActiveRoute !== 'All' || this._lastActiveRoute !== activeRoute) {
			this['show' + activeRoute]();
		}

		this._lastActiveRoute = activeRoute;
	};
</details>
	
<details>
  <summary>
Store a reference to the active route, allowing us to re-filter todo items as they are marked complete or incomplete.   </summary>

      this._activeRoute = currentPage;

		if (currentPage === '') {
			this._activeRoute = 'All';
		}

		this._filter();

		this.view.render('setFilter', currentPage);

</details>

<br>

[helpers.js](https://github.com/ahawkes77/todo_list/blob/master/js/helpers.js) 
<br>
<details>
<summary>
This attaches a handler to event for all elements that match the selector, now or in the future, based on a root element.
</summary>

            window.$delegate = function (target, selector, type, handler) {
		function dispatchEvent(event) {
			var targetElement = event.target;
			var potentialElements = window.qsa(selector, target);
			var hasMatch = Array.prototype.indexOf.call(potentialElements, targetElement) >= 0;

			if (hasMatch) {
				handler.call(targetElement, event);
			}
		}
</details>
<br>
[model.js](https://github.com/ahawkes77/todo_list/blob/master/js/model.js)
<br>
<details>
<summary>
This creates a new Model instance and hooks up the storage. It creates a new todo model as well as finds and returns a model in storage. If no query is given, it will simply return everything. If you pass in a string or a number, it will look that up as the ID of the model to find. Lastly, you can pass it an object to match against.  It Updates a model by giving it an ID, data to update and a callback to fire when the update is complete. It will remove a model from storage  and return  a count of all todos;
</summary>
</details>



<details>
<summary>
</summary>
</details>

<br>

[store.js](https://github.com/ahawkes77/todo_list/blob/master/js/store.js)  This creates a new client side storage object and will create an empty collection if no collection already exists. It finds items based on a query given to a JS object and will retrieve all data from the collection. It will save the given data to the DB. If no item exists, it will create a new item, otherwise it will simply update an existing item’s properties. If an ID was actually given, it will find the item and update each property. It will remove an item from the Store based on its ID.
[template.js](https://github.com/ahawkes77/todo_list/blob/master/js/template.js) This sets up defaults for all the Template methods such as a default template. It creates an li HTML string and returns it for placement in your app. Note – in real life, you should be using a templating engine such as Mustache or Handlebars, however, this is a vanilla js example. Displays a counter of how many to dos are left to complete. Updates the text within the “clear completed” button.

[view.js](https://github.com/ahawkes77/todo_list/blob/master/js/view.js) - View that abstracts away the browser’s DOM completely. It has two simple entry points:
- bind (eventName, handler): takes a todo application event and registers the handler;
- render(command, parameterObject): renders the given command with the options.
