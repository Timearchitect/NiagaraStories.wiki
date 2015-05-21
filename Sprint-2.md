# Sprint 2 summary


![Sprint 2 office](https://github.com/Timearchitect/NiagaraStories/raw/master/ScreenSwing/wikiResources/sprint2.jpg)

# Main goals
The focus of this weeks' sprint was to optimize the app on Android, with a few corresponding additions to Eclipse; namely being able to scroll through the word tray, drag-and-drop words from it and be able to move them around on the mobile device. Furthermore, in Eclipse, we want to let the user(s) know when a word is _owned_ by a user, leading to pushing a state of ownership to Firebase through Android which Eclipse then reads to colour the words accordingly on the main screen. Additional goals regarding visual material has been the re-design of the login screen, adding a logo and support for portrait view.

# Issues / Obstacles / Solutions

**Problem**

Dropped words from word tray to main view in android acted sketchy, some words kept going of the grid. The issue was later solved when it became clear that x-cordinates on a view dragged from one view to another would be relative to it's original view rather than the one dropped onto. So when scrolling the word tray x cordinates would be off. 

_**Solution**_

_We solved this by using a method to retrieve how much a scroll has been scrolled._

...

# Achievements
**The Rain**

The Minecraft rain has recieved a visual overhaul including mist at the bottom of the screen from water hitting the "ground", vortex physics when the user taps their screen, and a clearer sense of collision when the rain drops hit the words.

**Realtime Word Movement**

Words now update their positions in realtime as their position data is being sent through Android to Firebase and read directly by Eclipse, mimicing the movement happening on the mobile device.

**User Figures**

Instead of the distasteful color combinations projecting the original figures, users are now represented by animated, hovering crosshairs in a single, randomly picked color. 

# Retrospective
...