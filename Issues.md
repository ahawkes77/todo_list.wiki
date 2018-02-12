### Issues

When a todo item is added, an ID is assigned to this by using the math.Random function. Over time, this does not guarantee a unique identifier (perhaps include some general background about the shortcomings of the math.Random function).

The programme continues to work and the chances of the ID causing a conflict – when used on a small scale – remain low. However, if the application is to be enhanced or subjected to more intensive use, an alternative should be found.

UUID: - include instructions on how this can be installed and used.