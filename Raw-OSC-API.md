Any application capable of sending and receiving OSC messages can interact with a p2psc node. Here is an example using only OSC messages in supercollider:
```sc
(
~node = NetAddr("localhost", 3760);

OSCdef.trace; // So we don't  have to write Handlers

// An oberview of P2PSC API
// "1" indicates that we are a client
// "T1 T2" is a space-separated list of groups we want to be in
// "/test1 /test2" is a space-separated list of paths we subscribe
~node.sendMsg("/p2psc/peerinfo", 1, "T1 T2", "/test1 /test2");

// You can request your local node's "peerinfo" by sending a "/p2psc/peerinfo" message with no arguments
~node.sendMsg("/p2psc/peerinfo");

// You can also request the "peerinfo" of all nodes in the network
~node.sendMsg("/p2psc/peerinfos");

// There are some methods for convenients, which allow you to get specific information on the network
// (You could also just parse the peerinfos locally though ;) )

// NAMES
// Request the name of local node
// Response is a name (string)
~node.sendMsg("/p2psc/name");

// Set this node's name
~node.sendMsg("/p2psc/name", "anothername");

// Request names of all nodes in network
// Response is a space-separated list of names (string)
~node.sendMsg("/p2psc/peernames");

// PATHS
// NOTE: Response has the node's name as argument to allow mapping in the handler function
// Request paths of local node
~node.sendMsg("/p2psc/paths");

// Request paths of other node (only works if node is connected and not your local node)
~node.sendMsg("/p2psc/paths", "TEST");

// GROUPS
// NOTE: That the original order of groups/paths is not preserved (A node can have multiple clients!)
// Request groups of local node
~node.sendMsg("/p2psc/groups");

// Request groups of other node (only works if node is connected and not your local node)
~node.sendMsg("/p2psc/groups", "nodeC");
)

(
~node.sendMsg("/p2psc/disconnect"); // Disconnect from node
)


( // Practical example: update information on peers available in network
~node = NetAddr("localhost", 3760);

// Define how the response should be handled: The returned list of names is converted
// to a list of strings and printed afterwards

// Note: "asString" required here because the OSC message argument is technically a "Symbol" not a string
// The .split($ ) is another speciality, where "$ " references a "space"
OSCdef(\peernames, {|msg| ~peers = msg[1].asString.split($ ); ~peers.postln}, "/p2psc/peernames", ~node);


// Request the names of peers in the network
~node.sendMsg("/p2psc/peernames");

)

``` 