Since iizuna relies heavily on custom events, a polyfill is implemented for browsers that do not yet support CustomEvents.

How custom events are normally triggered can be read [here](https://gomakethings.com/custom-events-with-vanilla-javascript/). 

Since sending custom events is a common use case, there is an [EventHelper](https://github.com/Nano1237/iizuna/wiki/EventHelper) that sends custom events in one line of code to the document.


