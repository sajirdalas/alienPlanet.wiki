Panel.js (and its modules) is the script running inside the panel (a content script in add-on SDK terms). Each panel has its own instance of panel.js running in the background. The content script is responsible for changing the appearance of the DOM of the panel so it either shows a simple centered message or a list of reddit posts. All manipulation is achieved by showing, hiding, cloning and deleting HTML elements.

Panel.js reacts to messages emitted by the main.js script. 

When the "sendPosts" message is received an array of reddit posts is taken and a list is created of them on the panel.

When the "clearAll" message is received all reddit posts and comments are deleted and their wrappers hidden.

When the "setNotFoundMessage" message is received the message in the center of the page is set based on the payload.

When the "loadingScreen" message is received the loading screen is shown or hidden, depending on the payload.

When the "redditModeReady" message is received a reddit JSON object is taken and the comments are created on the html interface.

The script is also able to send the "redditMode" message to main.js to request the resizing of the panel and the "contentScriptReady" message to announce that the entire script has been read and is ready to receive to receive messages.

Some of the functions of panel.js are divided into the two other content scripts panelListMode.js and panelRedditMode.js in order to simplify modification.
