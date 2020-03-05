**For other developers looking at the source code to understand it, add to it, and/or modify it, I'm going to try to explain the different things I ran into and what I did to make things work.  I am, by no means, an expert programmer, so forgive me for the poor design and such.  I am definitely open to suggestions, even for a complete restructuring of the entire thing if there's a better way to do things.**

* [User Script Metadata Block](https://wiki.greasespot.net/Metadata_Block)
  * @require lines - Besides using jQuery for easier coding, the script also uses a function called waitForKeyElements because many of the pages on the site dynamically load content, and without this function, many page elements would be missed by the script when it is run, even when the script runs at document-end.
* Main Section
  * `this.$ = this.jQuery = jQuery.noConflict(true);`
    * This line was added because conflicts between the jQuery used by the script's @require line and jQuery used by the myschoolapp site were causing Podium pages to fail loading.
  * The section under the "Check for page hashchanges" comment was added because certain navigation actions would change the web page, but not cause the script to reload and act on the new page.

* General Flow
  * The main script function is gmMain, run every time the page loads or URL changes.
  * First step is to identify what type of page is loaded, based on the URL.  This is done in the GetModule function.
  * The switch statement in gmMain then determines what to do with the page.
  * waitForKeyElements will wait until the specified element (identified by ID whenever possible) exists on the page, then calls the appropriate function.  In some instances, this will happen multiple times in a page load and even when such elements are created dynamically.
  *  Below the switch statement are a few more waitForKeyElements calls that act on any page (provided the specified element is found).

* Other Notes
  * Some script features require data that exists on other pages, so data is shared between script instances using [localStorage](https://www.w3schools.com/jsref/prop_win_localstorage.asp).  This is also used to store persistent user settings.
  * Changing certain (maybe all?) form fields directly with jQuery or JavaScript won't necessarily allow saving those changes.  (See SalutationFormulas function)  After several failed attempts, adding this code to trigger the change event on the input field worked:`var event = document.createEvent("Event")`
`event.initEvent("change", true, false)`
`$("#TheInputField")[0].dispatchEvent(event)`
  * `console.log("Function: " + arguments.callee.name)` at the beginning of every function is there for easier debugging: console in Chrome's DevTools will show functions that run and in what order.

* Private Data
  * There may be things that schools want to keep private, such as school-specific API URLs.  Some of the new script features access Google Web Apps that I have written to do data processing that would be infeasible to do in the user script.  Instead of putting the URL in the public user script, the following method is used to keep the URL secure, but still usable by the script.
    * The Settings page (resource board) must have an Embed widget added to it.
    * In the embed code, add `<input type="hidden" id="id-for-your-data" value="value for your data">`
    * Near the top of the GenerateSettingsPage function that runs when the Settings page loads, is a section that does `localStorage.setItem("id-for-your-data", $("#id-for-your-data").val())` to grab the data and save it to the browser's local storage for future use.
    * Because the Settings page needs to be loaded before the script has these pieces of data, as of version 2.6.0, the script checks if it's the first time the script has run since it was last updated, and if so, opens the Settings page automatically in a new tab.  This also serves as a notification for the user and reminder of the settings available to them.