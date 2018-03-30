
# APIs

* [BootNode](#class-bootnode)

## Class: BootNode

To start a boot node server:

```
var BootNode = require('./index').BootNode;
var node = new BootNode();

node.start();
```

### BootNode.start(options)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success 
  of creating the Websocket connection.
  * ```onmessage``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onquery``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data

Example:

```
// Start the boot node with event handlers
node.start({
	onstart: onstart,
	onmessage: onmessage,
	onquery: onquery,
	ondata: ondata
});
```

### &lt;Function&gt; onstart(req, res)

Example:

```
var onstart = function(req, res) {
    // Chord node ID
    var id = req.node.id;

    // Node IP address
    var address = req.node.address;
};
```

### &lt;Function&gt; onmessage(req, res)

### &lt;Function&gt; onquery(req, res)

### &lt;Function&gt; ondata(req, res)
