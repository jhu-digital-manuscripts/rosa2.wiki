## Using the JSTree API

See example code: https://github.com/jhu-digital-manuscripts/rosa2/wiki/JSTree-Example

### Events

JSTree events can be used by tapping into the standard JQuery event bus. YThe JQuery object needs to be selected from the DOM, then the event handler can then be applied to it using the `on()` function.

Assuming the JSTree is created on element `<div id="top"></div>`:
``` javascript
$("#top").on("EVENT_NAME", function(event, data) { /* do stuff */ });
$("#top").on("EVENT_NAME", (event, data) => { /* do stuff */ });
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
  "selected": []
}
```
### JSTree Nodes
Structure of a node object in JSTree:

``` javascript
node: {
  a_attr: {},        // Attributes on node anchor tag
  children: [],      // Any child nodes
  children_d: [],    // ?? Looks like copy of 'children', but sorted
  ...                // Contains some other config properties here, like icon, data, etc
  id: "SOME_ID",     // Internal object ID for JSTree. This ID can be used to retrieve nodes
  li_attr: {},       // Attributes on node <li> tag
  original: {},      // Original data used to populate this node. Can contain extra data not used in UI
  parent: "STR_ID",  // ID of parent. "#" if this is a top level node
  parents: [],       // Array of all parents (in order?)
  state: {},         // Internal state of tree node in UI
  text: "TEXT_STR"   // Text shown in UI
}
```
