# The P2PSC Supercollider Class

This is a helper class for interacting with a local p2psc node via OSC.
This class requires a p2psc node running (usually on your local machine).
See (https://github.com/bontric/p2psc) for more information regarding the p2psc node.

By default this class registers some OSC functions:

```sc
		// say: Prints the meassage
		this.addPath({|msg| msg.postln}, "/say");

		// hush: Frees all OSCdefs
		this.addPath({|msg| this.resetPaths()}, "/hush");

		// load: Loads a file from given path
		this.addPath({|msg| PathName.new(msg[1].asString).asAbsolutePath.load}, "/load");

		// reset: Recompile class interpreter
		this.addPath({thisProcess.recompile()}, "/reset");
```


# Class Methods

## new
Creates a new instance of P2PSC
+ arg `ip`: IP address of the node as a string (Default:localhost)
+ arg `port`: Port of the node (Default:3760)
+ **returns**: A P2PSC object


# Instance Methods
## getPeers
Get peer names as a list of strings. 

> Note: this function MUST be called within a routine, since it communicates with the p2psc node and waits for a response.

+ **returns**: A list of strings representing peer names currently available in the network.

## getPaths
Get all paths for the local p2psc node or a peer. 

> Note: this function MUST be called within a routine, since it communicates with the p2psc node and waits for a response.

+ arg `peer`: If present, request this peers path's. Otherwise the local paths are returned.
+ **returns**: List of strings representing OSC paths subscribed by given peer.

## addPath
Add a OSC path to the local and node registry.

+ arg `function`: A function to call when a message for the given path is received. The arument for this function is a list of path and arguments (So the first element of this list is the path and all following elements are the arguments).

```sc
    p = P2PSC();
    p.addPath({
        arg msg;
        var path = msg[0];
        var osc_arguments = msg.copyToEnd(1);
        path.postln;
        osc_arguments.postln;
    },"/test");
```

+ arg `path`: OSC path
+ aeg `matching`: If matching is set to true, you can register a path containing simple regular expressions. For example you could set path to `/test*` and your function will match any path beginning with "/test".

## paths
A Dictionary with paths as keys and associated OSCFunc as value.

## resetPaths
Remove all paths registered by this instance of P2PSC.

## removePath
Remove given path. Deletes local OSCFunc and removes registry entry at local node.
+ arg `path`: Path which should be removed.

## getGroups
Get groups of the local node or a peer.

> Note: this function MUST be called within a routine, since it communicates with the p2psc node and waits for a response.

+ arg `peer`: If peer is nil, the call returns the groups of the local node. Otherwise groups of the given peer (if it exists) are returned. 
+ **returns**: List of groups for local node or peer.

## addGroup
Add a group to your local p2psc node. All messsages sent to this group will also be sent to you (if you subscribe the path). 

+ arg `group`: Group you want to add.

## removeGroup
Remove given group at local node.

+ arg `group`: Group which should be removed.

## resetGroups
Remove all groups set by this P2PSC instance from the local node.

## groups
A list of the local groups (All groups added locally by addGroup)

## sendMsg
Send a OSC message to the p2psc node.

+ arg `path`: An OSC path.
+ arg `... args`: An arbitrary number of arguments which are added to the OSC message.

## setName
Set the local p2psc node's name.

+ arg `name`: Name which should be set.

## resetName
Reset the name to the name set in the p2psc node's config

## name
Your local node's name.

## disconnect
Disconnect from your local p2psc node

# Examples
```sc
(
// Note: A p2psc instnance must be running on your local machine with the default port (3760) for this to work.
// See (https://github.com/bontric/p2psc) for more information 
{
	var paths,groups,oname;

	p = P2PSC();
	0.1.sleep();

	// Add Group
	p.addGroup("test");
	0.1.sleep();

	groups = p.getGroups();
	if (groups[1] != "test", {"ERROR: AddGroup failed!".postln; groups.postln});

	// Remove Group
	p.removeGroup("test");
	0.1.sleep();
	groups = p.getGroups();
	if (groups.size != 1, {"ERROR: RemoveGroup failed!".postln; groups.postln});

	// Add Path
	p.addPath({}, "/test");
	0.1.sleep();

	paths = p.getPaths();
	if (paths != ["/hush", "/load", "/reset", "/say", "/test"], {"ERROR: addPath failed!".postln; paths.postln});

	// Remove Path
	p.removePath("/test");
	0.1.sleep();
	paths = p.getPaths();
	if (paths != ["/hush", "/load", "/reset", "/say"], {"ERROR: RemovePaths failed!".postln; paths.postln });

	// Set Name
	if(p.name == nil,{ "ERROR: Name not initialized".postln});

	oname = p.name;
	p.setName("blabla");
	0.1.sleep();
	if(p.name != "blabla",{ "ERROR: Name not updated".postln; p.name});
	p.resetName();
	0.1.sleep();
	if(p.name != oname,{ "ERROR: Name not reset".postln; p.name});

	// Get Peers
	p.getPeers().postln;

    // Reset/Disconnect
	p.resetGroups();
	p.resetPaths();
	p.resetName();

	p.disconnect();
	"Done!".postln;

}.fork;
)
```