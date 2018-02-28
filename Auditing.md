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


Until this website goes live, we cannot test the page speed accurately. I have, however, undertaken a number of tests on a competitor’s website (http://todolistme.net/) to test their page speed and identify potential areas where our own site could be improved. 

Google Page Speed
This tested both the mobile site and the desktop site. For the mobile site, data about the real-world performance was unavailable. However, PageSpeed Insights was still able to analyze this page to find potential optimizations. Applying these optimizations may improve the speed of this page. 

Optimization Suggestions
Eliminate render-blocking JavaScript and CSS in above-the-fold content
Your page has 3 blocking CSS resources. This causes a delay in rendering your page.
None of the above-the-fold content on your page could be rendered without waiting for the following resources to load. Try to defer or asynchronously load blocking resources, or inline the critical portions of those resources directly in the HTML.
Leverage browser caching
Setting an expiry date or a maximum age in the HTTP headers for static resources instructs the browser to load previously downloaded resources from local disk rather than over the network.

Enable compression
Compressing resources with gzip or deflate can reduce the number of bytes sent over the network.

Minify JavaScript
Compacting JavaScript code can save many bytes of data and speed up downloading, parsing, and execution time.

Optimizations Already Present
Hide details
Avoid landing page redirects
Your page has no redirects. Learn more about avoiding landing page redirects.
Minify CSS
Your CSS is minified. Learn more about minifying CSS.
Minify HTML
Your HTML is minified. Learn more about minifying HTML.
Optimize images
Your images are optimized. Learn more about optimizing images.
Prioritize visible content
You have the above-the-fold content properly prioritized. Learn more about prioritizing visible content.
Reduce server response time
Your server responded quickly. Learn more about server response time optimization.
