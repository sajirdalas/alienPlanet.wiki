Panel.js is the script running inside the panel (a content script in add-on SDK terms). Each panel has its own instance of panel.js running in the background. The content script is responsible for changing the appearance of the DOM of the panel so it either shows a simple centered message or a list of reddit posts. All manipulation is achieved by showing, hiding, cloning and deleting HTML elements.

Panel.js reacts to messages emitted by the main.js script. 

When the "sendPosts" message is received an array of reddit posts is taken and a list is created of them on the panel.

When the "clearList" message is received all elements on the list are removed and the list is hidden. A simple message is displayed in the center of the panel.

When the "setNotFoundMessage" message is received the message in the center of the page is set based on the payload.

The script is also able to send the "redditMode" message to main.js to request the resizing of the panel and the "contentScriptReady" message to announce that the entire script has been read and is ready to receive to receive messages.

## The content script on Reddit Mode

The content script is still ran when the panel is displaying a reddit thread. When panel.js detects that the current url in the panel is on reddit two new buttons are added to the existing HTML. 

The first is a "See on reddit" button. When clicked this button will send a "newTab" message to main.js with the reddit thread URL. The main.js script will receive the message and open a new tab with the url.

The second is a "Back to List" button. When clicked this button will send a "goBack" message to main.js. The main script will then change the panel into list mode using the reddit object stored in the tabMap.

Both these buttons are styled by reddit.css which is loaded into the panel.

### reddit.css

Reddit.css is loaded into the panel when it is created. Reddit.css is able to affect any content in the panel, so we use it to play around with the reddit mobile interface in order to hide unneeded elements, buttons, links, images, thumbnails, etc and maximize the use of space.

The advantage of using this to modify reddit mobile to fit our needs rather than making our own html reddit interface is not having to deal with the reddit API and still retain the ability to upvote/downvote.