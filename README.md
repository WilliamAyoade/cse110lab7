1) 
I would put automated tests within a Github action that runs whenever code is pushed(#1). This is because this allows bugs to be caught earlier, and having it be done automatically will have the tests being run more consistently across all people working. 

2) no, you would test that specific function with something like a unit test instead. 

3) Navigation mode analyzes the page during and after loading, while snapshot mode takes a 'snapshot' of the page in its current state ignoring what happens before and after . Snapshot mode is good at showing issues with accessibility and practices the page(for example the shop page had no [lang] attribute or meta description). Navigation mode gives a more in depth analysis, and rates page performance unlike snapshot mode. 

4) 
As mentioned above, we can add [lang] attribute and meta description to improve accessibility and search engine optimization. 
The browser has to load several files before the page can fully render(product-item.js, storage.js, main.js, and, main.css), so we can defer or reduce the size of these files so the page can load fatser. For main.css we can move essential css inline, and defer the less important styling. 
It also might help to lengthen cache lifetimes for images, js, and css, so repeated visits to the page load faster. This has a tradeoff of taking more memory however, so should be done carefully. 