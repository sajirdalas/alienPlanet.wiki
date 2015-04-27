The add-on is made by two main parts:

* The main.js script and its modules that runs most actions regarding how the add-on interacts with the browsers. 
* Panel.js and it mosudles that run each and every panel. The panel is what the user sees when they click the alien icon on the add-on toolbar. This includes the panel.html that is used for the content of the panel and the panel.css that styles it.

The main.js script (and its modules) and each instance of the panel.js (and its modules) running every panel communicate using [port messages](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/Content_Scripts/using_port).

