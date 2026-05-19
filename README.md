# Lab 7

## Name: Janoj Rengaraj

## Question 1:  
I would run automated tests in a Github action that runs whenever code is pushed. This is because we need to ensure any code that is added to the repo passes our baseline tests. If we rely on manually running them locally, people may forget or just not do it. Additionally, the point of testing is to test software as it is being developed so you can identify issues early on. This means the third option, running them after all development is completed, is not viable.   

## Question 2:  
No, since end-to-end is for the entire system.   

## Question 3:   
Navigation mode analyzes the page based on how it performs after page load. This means it ignores the current state of the site, and also can't analyze how the site performs on user interactions. Snapshot mode, on the other hand, analyzes the page in its current state after it was already loaded. It allows developers to find accessibility issues, but can't look at JS performance or changes to the DOM.   

## Question 4:  
 - Lighthouse estimated about 57 KiB of unused JS, so I would reduce this to improve performance and loading speed
 - Add a meta description (enables crawlers to better understand the app's content)
 - Improve the cache lifetimes for site resources to reduce data transfers/downloads (Lighthouse estimated this could save 10 KiB).







