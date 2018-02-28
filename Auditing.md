### Performance Testing 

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

