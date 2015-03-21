Main.js is the hearth of the add-on as usual.

The visible elements of the add-on are simply a button (via the button element on the add-on SDK) that shows a panel (via the panel element on the add-on sdk) when clicked. 

Since this add-on needs to keep track and display something diferent for each link and tab an object called "tabMap" is created and used to keep track of every panel asociated with each tab, as well as its properties, current stage and other information. Every panel in tabMap is stored by the unique Firefox ID of the tab.

    var newPanel = createNewPanel(200, 200);
    tabMap[tab.id] = newPanel;

Additionally, ever panel on tabMap is added a set of properties with information regarding the tab associated with the panel:

* **tabMap[tab.id].lastURL:** _string_, the last URL the tab was pointing to.
* **tabMap[tab.id].buttonState:** _boolean_, the button on the add on bar with the reddit logo is either grey (when the current link has not been posted on reddit) or blue (when the current link has been posted). This variable keeps track of the button's color. False is grey and true is blue.
* **tabMap[tab.id].viewState:** _Number_,The current state of the panel, see blow for more details.

## The panel states

The panel can be in one of three states at any given moment.

### 0: The not detected state

The panel is 200x200 pixels and simply displays a message. The message by default is "link not found on reddit", but panel.js is able to change to other text such as "you are currently on reddit" or "network error". The panel's URL is pointing to the local panel.html

### 1: List mode

The panel is 350x300 pixels and displays a list of reddit links and the subs they originate from. The panel's URL is pointing to the local panel.html

### 2: Reddit Mode

The panel is 500x700 pixels and displays a reddit thread on reddit mobile (compact). The panel's URL is pointing to the reddit URL