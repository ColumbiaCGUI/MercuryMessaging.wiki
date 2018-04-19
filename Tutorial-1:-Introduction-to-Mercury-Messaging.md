[Return to Home](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)

This tutorial will guide you through the basics of Mercury Messaging. 

We're going to start by creating a simple scene that will allow us to show and hide a number of items in the scene.

Mercury, which is built on its own messaging protocol, defines two types of entities, relay nodes (MmRelayNodes) and responders (MmResponders), along with the structure of a message (MmMessage) that those entities can interpret.

# Get Mercury
First start by downloading a copy of Mercury (please follow the instructions [here](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)).

You can then open the project folder directly in Unity or import the provided MercuryMessaging.UnityPackage file into your own project (see [here](https://docs.unity3d.com/Manual/AssetPackages.html)).

# Scene set-up
We want the scene controller to listen to input from the keyboard, and then hide or show a pair or spheres in the scene.

* Open up the Tutorial 1 Base scene.
   * The scene comes with a number of items.
* Let's add a Mercury Relay Node to the scene controller. First select the scene controller.
   * Select **Add Component**
   * Type in MmRelayNode