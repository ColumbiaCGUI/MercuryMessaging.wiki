[Return to Home](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)

In this tutorial, we'll explore some basic routing options with Mercury Messaging.

Mercury Messages are highly customizable. Both in terms of payload of the message and routing capabilities.

Messages contain a MetadataBlock which defines a number of variables used by Relay Nodes in routing decisions.
* Level flag: In the relay node’s routing table, other relay nodes can be either “child” or “parent,” with responders always designated as “self.”  Can include one or more of: 
   * Children
   * Self 
   * Parents
* Active flag: This specifies whether a message should be passed to active components only or also to disabled components (assuming that the application supports enabling and disabling components). Supports:
   * ActiveOnly
   * All 
* Selected flag: It enables the programmer to define one or more components as selected and pass messages only
to those components. Basic MmRelayNodes don't use this for routing. The [MmRelaySwitchNode](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_relay_switch_node.html), described in [Tutorial 6](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorial-6:-Switch-Nodes-and-Advanced-Routing), allows only one of the children of the relay node to be selected at a given time and passes messages to only that selected child. Supported values:
   * SelectedOnly
   * All
* Mercury tags. Are an enumerated set of application-specific flags. By default, messages are assigned the “everything” tag and are propagated to all responders without paying attention to this flag. Setting this flag to anything other than the default value allows the programmer to limit responders to those that have the matching tag assigned in the routing table.
* Network flag. Has one of three values: “LocalOnly,” “NetworkOnly,” and “Both.” This allows programmers to easily specify whether messages should be propagated across network connections, if any.