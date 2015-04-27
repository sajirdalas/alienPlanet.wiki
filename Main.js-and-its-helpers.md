Main.js is the hearth of the add-on as usual.

The visible elements of the add-on are simply a button (via the button element on the add-on SDK) that shows a panel (via the panel element on the add-on sdk) when clicked. 

Since this add-on needs to keep track and display something different for each link and tab an object called "tabMap" is created and used to keep track of every panel associated with each tab, as well as its properties, current stage and other information. Every panel in tabMap is stored by the unique Firefox ID of the tab.

    var newPanel = createNewPanel(200, 200);
    tabMap[tab.id] = newPanel;

Additionally, ever panel on tabMap is added a set of properties with information regarding the tab associated with the panel:

* **tabMap[tab.id].lastURL:** _string_, the last URL the tab was pointing to.
* **tabMap[tab.id].viewState:** _Number_, The current state of the panel, see the next section for more details.
* **tabMap[tab.id].redditPosts:** _Object_, The json object associated with the reddit posts of the current panel as returned by reddit.js (see below for details on this object).

When the button is pressed the panel from the tabMap saved with the correct tab id is shown.

When a new tab is opened a new tab is created and added to the tabMap.

When a tab triggers the "ready" or "pageshow" event a function will be executed to check if the new url has been posted on reddit. The lastURL property on the panel is used to ensure that each link is only checked once (some pages triggers both events). The lastURL property is also used on the callback from the reddit checking function. Since the reddit API may answer at unpredictable times it is important to ensure that the checked URL is actually the URL currently tab, or else the panel may show wrong results when the user quickly navigates between pages.

When the script is first executed a panel is created for each opened tab and each opened URL is checked on reddit so the panel can show the appropriate results.

## The panel states on TabMap

The panel can be in one of three states at any given moment.

### 0: The not detected state

The panel is 200x200 pixels and simply displays a message. The message by default is "link not found on reddit", but panel.js is able to change to other text such as "you are currently on reddit" or "network error". The panel's URL is pointing to the local panel.html

### 1: List mode

The panel is 350x300 pixels and displays a list of reddit links and the subs they originate from. The panel's URL is pointing to the local panel.html

### 2: Reddit Mode

The panel is 500x700 pixels and displays a reddit thread on reddit mobile (compact). The panel's URL is pointing to the reddit URL.

## reddit.js

Reddit.js is one of the scripts imported by main.js. It includes all the functions necessary for communicating with reddit and returning data regarding a link on reddit. 

One of the functions exported by reddit.js is the **checkIfOnReddit()** function that takes a url and a callback as parameters. After checking the callback is executed with an object with 4 properties:

* **Found:** _Boolean_, if the link has been posted on reddit before. False also if there was an error.
* **posts:** _Array_, an array of json objects containing each of the reddit posts where the link has been summited and their data. This is taken directly from the response, so refer to the reddit API for more details. This returns an empty object if no posts have been found.
* **checkedUrl:** _String_, the url that was just checked.
* **error:** _String_, "none" if there was no error, "network" if reddit returned an error.

Thanks to code taken from [Reddit Submission Finder](https://github.com/ntv1000/reddit-submission-finder) (big thanks to ntv1000 for that), the search functionality is enhanced by generating a list of possible links to check reddit for (with and without http, https, and so on). Each link is checked in parallel (asynchronously) keeping an array of the results and a counter of how many have been checked. After all links are checked all the results are put together into one and sent into the callback.

Another exported function is **getEmpyRedditPostsObject()**, which simply returns and object with all the parameters used by the checkIfOnReddit() but with the current format 

    {detected:false, posts:[], checkedUrl: "", error:"none"}

The last exported function is **getRedditComments()** that takes an url and a callback. This function makes a request for the reddit comments on a reddir URL and returns and object with two parameters:

* **comments:** _Object_, a JSON object with the reddit comments.
* **error:** _String_, "none" if there was no error, "network" if reddit returned an error.

## panelHelper.js

The panel helper is the other script imported by main.js. It exports the functions used to switch a panel to any of the three stages by resetting, resizing and sending relevant data to the panel:

* **panelNotDetectedMode**: That sets a panel into state 0.
* **panelListMode**: That sets a panel into state 1.
* **panelRedditMode**: That sets a panel into state 2.

There is some noteworthy comments to be made about the way states are switched for a panel. When a panel is switched to state 0 or 1 its contents need to be reset. If the panel was already on state 0 or 1 this is simply done by sending a message to the content script in the panel (panel.js), and the content script takes care of hiding, adding or removing elements to reach the desired stage.

However, if the panel is in state 2 (reddit mode) we run into several problems. All of them are related to the panel.contentURL property on the panel and its bugs in the SDK. The contentURL is supposed to return the current URL of the said panel. If changed, it should load the new URL immediately and the content Script is ran again.

The first problem I ran into was the fact if contentURL is set to the same URL it is currently set to the content script is never ran again. The content script remains unresponsive no matter what. This bug was reported [here](https://bugzilla.mozilla.org/show_bug.cgi?id=1142551). This could simply be avoided by checking the contentURL before setting it up.

The second problem is that contentURL sometimes returns the path to panel.html even tough the panel itself is clearly showing reddit. I never managed to make this happen consistently enough to file a bug, but it happened very often, making it very hard to avoid the previous bug. This is why the panel's state is checked using its viewState property and not by checking contentURL.

The third problem is that sometimes setting the contentURL to the path to panel.html simply does not reset the panel. I suspect it is related to [this](https://bugzilla.mozilla.org/show_bug.cgi?id=795490) bug.

It is easy to see why these three bugs working all together make it impossible to reset the panel in an easy manner. A first solution was to forget about showing external URLs on the panel and have reddit on an iframe, but as far as I am able to tell reddit is blocked on iframes.

So in order to work around these problems when the panel is in state 2, showing reddit, and it requires a reset the entire panel is destroyed and created again, copying over all the properties. The new panel is returned to the callback and is up to the callback to update the tabMap.
