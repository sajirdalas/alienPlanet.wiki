The add-on is made by two main parts:

* The main.js script that runs most actions regarding how the add-on interacts with the browsers. This includes all other scripts with functions that are imported by main.js to help this task.
* Panel.js that runs each and every panel. The panel is what the user sees when they click the alien icon on the add-on toolbar. This includes the panel.html that is used for the content of the panel most of the time and the panel.css that styles it, as well as reddit.css that styles reddit links inside the panel.

The main.js script and each instance of the panel.js running every panel communicate using [port messages](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/Content_Scripts/using_port).

