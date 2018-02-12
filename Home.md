# Technical Documentation

### Introduction

>Usually, technical documentation is for other developers and/or administrators.
>
>Imagine:
>
>a) you are a new developer joining a software project. What kind of information would be useful to get introduced to the project.
>
>b) you are an administrator who needs to maintain a software product. What kind of information would be useful (e.g. in case of errors, ...).

### Welcome

Welcome to the todo list application! This application will allow you to keep a track of what you need to do, and let you tick them off as they get done!

The application is simple to use and saves automatically, so you don't risk losing items when you close the application.


#### [Running the Application](https://github.com/ahawkes77/todo_list/wiki/Running-the-Application)

#### [Code Structure](https://github.com/ahawkes77/todo_list/wiki/Code-Structure)

#### [Architecture](https://github.com/ahawkes77/todo_list/wiki/Architecture)

The code is written in vanilla JS and is modularised to make it easier to set up the framework for each

Simplifying dependency management
Code Organization: let us divide up functionality of our application, provide encapsulation
Offers code reusability
Decoupling (easing pain in refactoring)
Code Extensibility
 

#### [Testing](https://github.com/ahawkes77/todo_list/wiki/Testing)

Testing has been set up through the use of Spec Runner. This was made possible by installing the npm package For details on how to install this package, please see [include link here to relevant part]

 

A number have been carried out on the code. These are all contained in the xxxxxxxxxx.js file. Below is a list of the tests which I have run, with links to the relevant code.

There were also a number of specs which were set up – (is this different from the tests – perhaps just include link to the specRunner.html file.

#### [Issues](https://github.com/ahawkes77/todo_list/wiki/Issues)

When a todo item is added, an ID is assigned to this by using the math.Random function. Over time, this does not guarantee a unique identifier (perhaps include some general background about the shortcomings of the math.Random function).

The programme continues to work and the chances of the ID causing a conflict – when used on a small scale – remain low. However, if the application is to be enhanced or subjected to more intensive use, an alternative should be found.

UUID: - include instructions on how this can be installed and used.

#### [Enhancements](https://github.com/ahawkes77/todo_list/wiki/Enhancements)


#### Its place in the system landscape (which other systems interact with it)
