[Return to Home](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)

In this tutorial, we'll explore some basic routing options with Mercury Messaging.

Mercury Messages are highly customizable. Both in terms of payload of the message and routing capabilities.

Messages contain a MetadataBlock which defines a number of variables used by Relay Nodes in routing decisions.
* Level flag. Can include one or more of “children,” “self,”and “parents.” In the relay node’s routing table, other relay nodes can be either “child” or “parent,” with responders always designated as “self.”
* Active flag. Has one of two values: “ActiveOnly” and “All.” This specifies whether a message should be passed to active
components only or also to disabled components (assuming that the application supports enabling and disabling components). Selected flag. Is similar to the active flag, and has the values “SelectedOnly” and “All.” It enables the programmer to define one or more components as selected and pass messages only
to those components. One example of this is the switch node, described below, which allows only one of the children of the relay node to be selected at a given time and passes messages to only that selected child.
* Mercury tags. Are an enumerated set of application-specific flags. By default, messages are assigned the “everything” tag and are propagated to all responders without paying attention to this flag. Setting this flag to anything other than the default value allows the programmer to limit responders to those that have the matching tag assigned in the routing table.
* Network flag. Has one of three values: “LocalOnly,” “NetworkOnly,” and “Both.” This allows programmers to easily specify whether messages should be propagated across network connections, if any.