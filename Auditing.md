### Performance Testing and Auditing

Because the application is not yet live, it has been difficult to test accurately in relation to the load speed and to identify any latency issues. However, some audits have been carried out on similar websites, and the reports on their performance provide some useful guidance on what we could do to ensure that our application runs and performs at an optimal level.
The analysis below draws on some of the lessons that were learned following testing on a competitor’s website, http://todolistme.net/. The testing and auditing tools which were used were:
-	Google lighthouse audit; and
-	The Google page speed tool.

#### **GOOGLE LIGHTHOUSE AUDIT**

This audit highlighted the need to ensure that the application was a progressive web app, had high performance, was accessible and conformed to best practice.

**Ensure it is a progressive web app**

- **register a service worker:** Service workers enable applications to control network requests, cache those requests to improve performance, and provide offline access to cached content. Caching resources will make content load faster under most network conditions.
- **respond with a 200 when offline:** This allows the application to work offline as when the user is offline, it uses the service worker as a network proxy to return the locally cached version of the file.
- **redirect HTTP traffic to HTTPS:** All websites should be protected with HTTPS, even ones that don't handle sensitive data. HTTPS prevents intruders from tampering with or passively listening in on the communications between your site and your users. Once you've got HTTPS set up, you need to make sure that all unsecure HTTP traffic to your site is redirected to HTTPS.
- **configure for a custom splash screen:** A custom splash screen makes your progressive web app (PWA) feel more like a native app.
- **address bar should not match brand colors:** Theming the browser's address bar to match your brand's colors provides a more immersive user experience.
- **include a <meta name=”viewport”> tag with width or initial-scale:** Without a viewport meta tag, mobile devices render pages at typical desktop screen widths, and then scale the pages to fit the mobile screens. Setting the viewport enables you to control the width and scaling of the viewport.
- **content should be sized correctly for the viewport:** This audit checks that the width of the content on your page is equal to the width of the viewport. When content width is smaller or larger than viewport width, that's often a cue that the page is not optimized for mobile screens.

**Ensure High Performance**

- **Reduce render-blocking stylesheets:** Fast page loads result in higher user engagement, more pageviews, and improved conversion. Page load speed can be improved by inlining links and scripts that are required for first paint, and deferring those that aren't.
- **Enable text compression:** Text compression minimizes the byte size of network responses that include text content. Less bytes downloaded means faster page loads.

**Accessibility**

- **Make sure that form elements have associated labels():** This ensures that forms are more readily understood by the visually impaired and who rely on screen readers;
- **Background and foreground colors should have sufficient contrast ratio:** Low contrast text is difficult or impossible for many viewers to read. By ensuring sufficient contrast, it will be easier to read the site content.

**Best Practices**

- **use HTTP/2 for all its resources:** HTTP/2 can serve your page's resources faster, and with less data moving over the wire.


#### **GOOGLE PAGE SPEED TOOL**

This tested both the mobile site and the desktop site. For the mobile site, data about the real-world performance was unavailable. However, PageSpeed Insights was still able to analyze this page to find potential optimizations. Applying these optimizations may improve the speed of this page. 

**Optimization Suggestions**

Eliminate render-blocking JavaScript and CSS in above-the-fold content. The test page has 3 blocking CSS resources. This causes a delay in rendering the page.

None of the above-the-fold content on your page could be rendered without waiting for the following resources to load. Try to defer or asynchronously load blocking resources, or inline the critical portions of those resources directly in the HTML.

**Leverage browser caching**

Setting an expiry date or a maximum age in the HTTP headers for static resources instructs the browser to load previously downloaded resources from local disk rather than over the network.

**Enable compression**

Compressing resources with gzip or deflate can reduce the number of bytes sent over the network.

**Minify JavaScript, CSS and HTML**

Compacting JavaScript code, CSS and HTML can save many bytes of data and speed up downloading, parsing, and execution time.

**Avoid landing page redirects**
Your page has no redirects. Learn more about avoiding landing page redirects.

**Optimize images**

Images can be optimized in a number of ways. This can include using CSS Image Sprites or other methods to compact images. Your images are optimized. 
