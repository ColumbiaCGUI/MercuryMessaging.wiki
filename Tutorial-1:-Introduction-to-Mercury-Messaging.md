[Return to Home](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)

This tutorial will guide you through the basics of Mercury Messaging. 

We're going to start by creating a simple scene that will allow us to show and hide a number of items in the scene.

Mercury, which is built on its own messaging protocol, defines two types of entities, relay nodes (MmRelayNodes) and responders (MmResponders), along with the structure of a message (MmMessage) that those entities can interpret.

Mercury sends MmMessages through MmRelayNodes to other MmRelayNodes and to MmResponders.

## Mercury Relay Nodes - MmRelayNode
* A relay node is a self-contained component and includes a list of connections, akin to a routing table in a traditional computer network
* Each relay node can be connected to other downstream (child) or upstream (parent) relay nodes, as well as to responders
* Responders on the same GameObject are automatically detected by the Relay Node and added to its Routing Table
* Each relay node has a routing table that defines its relationship to other relay nodes (parent or child) and responders that belong to the same entity as the relay node (self).
* Includes a number of expandable filters that will change how messages are routed
* Can define order of message execution
   * Click and drag items in the routing table to re-order

## Mercury Responders - MmResponder



# Get Mercury
First start by downloading a copy of Mercury (please follow the instructions [here](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)).

You can then open the project folder directly in Unity or import the provided MercuryMessaging.UnityPackage file into your own project (see [here](https://docs.unity3d.com/Manual/AssetPackages.html)).

# Scene set-up
We want the scene controller to listen to input from the keyboard, and then hide or show a pair or spheres in the scene.

* Open up the Tutorial 1 Base scene.
   * The scene comes with a number of items.
* Let's add a Mercury Relay Node to the scene controller. First select the scene controller.
   * Select **Add Component**
   * Type in "MmRelayNode" - Select that component
Your scene controller now has a relay node.

Now let's create a script that can send a message through the relay node to it's children.

In your project folder, create a new C# script. Let's name this "SceneController.cs." Open the file to edit.

Let's add a 
