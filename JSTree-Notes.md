## Using the JSTree API

### Events

JSTree events can be used by tapping into the standard JQuery event bus. YThe JQuery object needs to be selected from the DOM, then the event handler can then be applied to it using the `on()` function.

Assuming the JSTree is created on element `<div id="top"></div>`:
``` javascript
$("#top").on("EVENT_NAME", function(event, data) { /* do stuff */ });
```

* `activate_node.jstree` : will have the activated node JSTree object
``` javascript
data: {
  "node" {}
}
```
* `select_node.jstree` : contains an array of all currently selected nodes and the selected JSTree object
``` javascript
data: {
  "node": {},
  "selected: []
}
```

