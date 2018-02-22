### Issues

#### Assignment of Item ID

When a todo item is added, an ID is assigned to this by using the math.Random function. Over time, this does not guarantee a unique identifier (perhaps include some general background about the shortcomings of the math.Random function).

The programme continues to work and the chances of the ID causing a conflict – when used on a small scale – remain low. However, if the application is to be enhanced or subjected to more intensive use, an alternative should be found.

UUID: - include instructions on how this can be installed and used.

#### Miscellaneous

There are some improvements which were identified through the testing phase and these are covered in more detail on the [testing page](https://github.com/ahawkes77/todo_list/wiki/Testing).

Whilst they are not necessarily issues in terms of functionality of the application, there are also some ideas on how the application could be enhanced in the [enhancements section](https://github.com/ahawkes77/todo_list/wiki/Enhancements).