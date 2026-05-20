# Name: Noah Terrell

1) ## Where would you fit your automated tests in your Recipe project development pipeline? Select one of the following and explain why.


   Within a Github action that runs whenever code is pushed 

- I would have a github action that runs whenever code is pushed (which ideally would not be the main branch) because the goal is automation and when you push your code you can get automated feedback like if there is bugs in the code before you are able to merge the code. Addidtionally I would choose option 1 because the second answer would not be automated and the third answer doesnt make sense because the tests are supposed to help you before development is completed. 

---
2) ## Would you use an end to end test to check if a function is returning the correct output? (yes/no)

- no, because unit tests are for tests that involve functions and their output and end to end tests are for front end testing like workflow and interacting with the DOM. 

---

3) ## What is the difference between navigation and snapshot mode?
   
- Navigation mode loads the page from scratch and measures the full load process — JavaScript execution, network requests, time-to-interactive, etc. It produces performance scores and can catch issues that only appear during page startup.

- Snapshot mode analyzes the page exactly as it currently sits in the browser without triggering any load. It's useful for catching accessibility or best-practice issues in a specific UI state (e.g., after you've opened a modal or added items to a cart), but it can't measure load performance or JavaScript execution time because nothing is being loaded or run.

---

4) ## Name three things we could do to improve the CSE 110 shop site based on the Lighthouse results.

1. Add a lang attribute to the <html> element. The Accessibility section flags this as a failing audit (the only one that costs points, dropping Accessibility to 90). Adding lang="en" to <html> lets screen readers correctly announce the page's language. 
   
2. Add a <meta name="description"> tag The SEO section flags this as a failing audit (dropping SEO to 91). A meta description is shown in search engine results to summarize the page. Adding one to the <head> in index.html would bring SEO to 100.

3. Minify the JavaScript files for estimated savings of 8 KiB. Lighthouse flags the JS files (main.js, product-item.js, storage.js) as unminified. Basically the browser is downloading all the comments, whitespace, and long variable names that are only really there to help developers read the code. Running the files through a minifier like Terser would strip all that out and shrink the JS payload by around 8 KiB, making the page load a bit faster. 