### Sprint 2 Summary 

![Sprint 2 office](https://github.com/Timearchitect/NiagaraStories/raw/master/ScreenSwing/wikiResources/sprint2.jpg)

**Sprint main goals**

**Main issues during sprint**

* Dropped words from word tray to main view in android acted sketchy, some words kept going of the grid. The issue was later solved when it became clear that x-cordinates on a view dragged from one view to another would be relative to it's original view rather than the one dropped on. So when scrolling the word tray x cordinates would be off. We solved this by using a method to retrieve how much a scroll has been scrolled.