### Testing

Testing has been set up through the use of Spec Runner. This was made possible by installing the npm package For details on how to install this package, please see [click here]( https://www.npmjs.com/get-npm).

A number have been carried out on the code. These are all contained in the [ControllerSpec.js](https://github.com/ahawkes77/todo_list/blob/master/test/ControllerSpec.js) file. Below is a list of the tests which I have run, with links to the relevant code.

There were also a number of specs which were set up. These can be viewed in the
[SpecRunner file](https://github.com/ahawkes77/todo_list/blob/master/test/SpecRunner.html) file.


### Tree shaking

The code at the moment is reasonably tight and works well. However, the application is still in its developmental phase and it would be good to build in some additional features (see [enhancements]( https://github.com/ahawkes77/todo_list/wiki/Enhancement)). 

When implementing some of these additional features, it will be possible to leverage of some of the existing code, however, there is a risk of duplication. When the process has been completed, it might be useful to do some tree shaking and get rid of any dead code. 

I recommend using rollup to do this. This can be installed through the command prompt:


![rollup1](https://github.com/ahawkes77/todo_list/blob/master/images/rollup1.jpg)


To check that it has been installed correctly, type the following into the command prompt.

![rollup2](https://github.com/ahawkes77/todo_list/blob/master/images/rollup2.jpg)

Rollup can be used either through a command line interface with an optional configuration file, or else through its JavaScript API. 

Run rollup --help to see the available options and parameters. The starter project templates, rollup-starter-lib and rollup-starter-app, demonstrate common configuration options, and more detailed instructions are available throughout the user guide.
