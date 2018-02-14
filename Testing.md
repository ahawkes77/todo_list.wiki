### Testing

Testing has been set up through the use of Spec Runner. This was made possible by installing the npm package For details on how to install this package, please see [click here]( https://www.npmjs.com/get-npm).

A number have been carried out on the code. These are all contained in the [ControllerSpec.js](https://github.com/ahawkes77/todo_list/blob/master/test/ControllerSpec.js) file. Below is a list of the tests which I have run, with links to the relevant code.

There were also a number of specs which were set up – (is this different from the tests – perhaps just include link to the specRunner.html file.
[SpecRunner.html](https://github.com/ahawkes77/todo_list/blob/master/test/SpecRunner.html) file.

### Performance Testing 

The application performs well overall. In terms of ….. [include some information here about the outcomes of the lighthouse testing]. 

Because the application is not yet live, it has been difficult to test accurately in relation to the load speed and to identify any latency issues. However, some audits have been carried out on similar websites, and the reports on their performance provide some useful guidance on what we could do to ensure that our application runs and performs at an optimal level. Some recommendations are:

**Ensure it is a progressive web app**

- register a service worker;
- respond with a 200 when offline;
- redirect HTTP traffic to HTTPS;
- prompt user to install the Web App;
- configure for a custom splash screen;
- address bar should not match brand colors;
- include a <meta name=”viewport”> tag with width or initial-scale;
- content should be sized correctly for the viewport.        

**Ensure High Performance**

- Reduce render-blocking stylesheets;
- Enable text compression.

**Accessibility**

- Make sure that form elements have associated labels;
- Background and foreground colors should have sufficient contrast ratio.

**Best Practices**

- use HTTP/2 for all its resources.


### Tree shaking

The code at the moment is reasonably tight and works well. However, the application is still in its developmental phase and it would be good to build in some additional features (see [enhancements]( https://github.com/ahawkes77/todo_list/wiki/Enhancement)). 

When implementing some of these additional features, it will be possible to leverage of some of the existing code, however, there is a risk of duplication. When the process has been completed, it might be useful to do some tree shaking and get rid of any dead code. I recommend using rollout to do this. It is simple to install and you can find instructions on how to do this by [clicking here]( https://www.npmjs.com/package/rollout).
