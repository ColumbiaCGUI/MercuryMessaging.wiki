[Return to Tutorials](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorials)

![Basic scene layout](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Images/Tutorial1/Tutorial1.png)

This tutorial will guide you through the basics of Mercury Messaging. 

We're going to start by creating a simple scene that will allow us to show and hide a number of items in the scene.

Mercury, which is built on its own messaging protocol, defines two types of entities, relay nodes (MmRelayNodes) and responders (MmResponders), along with the structure of a message (MmMessage) that those entities can interpret. Mercury sends MmMessages through MmRelayNodes to other MmRelayNodes and to MmResponders. Messages are passed using the MmInvoke method.

Let's cover some of those base topics first!

## Mercury Relay Nodes - [MmRelayNode](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_relay_node.html)
* A relay node is a self-contained component and includes a list of connections, akin to a routing table in a traditional computer network
* Each relay node can be connected to other downstream (child) or upstream (parent) relay nodes, as well as to responders
* Responders on the same GameObject are automatically detected by the Relay Node and added to its Routing Table
* Each relay node has a routing table that defines its relationship to other relay nodes (parent or child) and responders that belong to the same entity as the relay node (self).
   * Includes a number of expandable filters that will change how messages are routed
* Can define order of message execution
   * Click and drag items in the routing table to re-order
* **Please note: Relay Nodes should always be the first (top-down) Mercury-related component script on a GameObject. 
    * As we want to support communication to objects that have Responders, but not necessarily RelayNodes, but cannot simply send MmMessages to all implementations of IMmResponder (which would defeat the purpose of having RelayNodes), we send MmMessages into a GameObject by grabbing the first IMmResponder implementation. **

## Mercury Responders - [MmResponder](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_responder.html)
* A responder is a component that can consume Mercury messages, typically by triggering a response function that is implemented by the application programmer, based on message type
* Programmers can write custom responders to handle Mercury messages in the context of their application.

## Mercury Messages - [MmMessage](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message.html)
* Mercury messages are passed along relay nodes and contain data that can be consumed by responders.
   * Programmers can easily extend the message class to include custom data
* Merges all forms of communication between components into a single representation
* Can be agnostic to each other's data types or function definitions
* Mercury message types (MmMethod) are internally stored as integer values
* The base framework supports sending messages with the following payloads: 
   * [bool](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_bool.html)
   * [int](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_int.html)
   * [float](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_float.html)
   * [string](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_string.html)
   * [Vector3](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_vector3.html) 
   * [Vector4](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_vector4.html)
   * [Transform (Mercury defines its own Transform structure, but we support conversions)](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_transform.html)
   * [TransformList (A list of the structure above)](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_transform_list.html)
   * [ByteArray](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_byte_array.html)
   * [Serializable (Pass your own classes as payload with little effort)](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_serializable.html)

### Mercury Metadata block - [MmMetadataBlock](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_metadata_block.html)
A routing (Metadata) block is a collection of flags that are used by a relay node (i.e., the transport layer) to decide how to propagate the message through a Mercury network.

## Mercury Invocation Method - [MmInvoke](https://columbiacgui.github.io/MercuryMessaging/html/interface_mercury_messaging_1_1_i_mm_responder.html#a28c17df0f0de94f789f83d472618110d)
* All Mercury messages get passed and handled using the MmInvoke Method
* Called on a relay node, the node passes MmMessages (passed directly or converted from supported parameters passed into the function) to responders and other relay nodes
* The programmer places their code in a responder's MmInvoke function

# Get Mercury
First start by downloading a copy of Mercury (please follow the instructions [here](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)).

You can then open the project folder directly in Unity or import the provided MercuryMessaging.UnityPackage file into your own project (see [here](https://docs.unity3d.com/Manual/AssetPackages.html)).

**Please note, MercuryMessaging uses a few components of UNET in the framework. Unity is deprecating and removing UNET from Unity post 2019.4 (LTS) and 2018.4.(LTS) (see [here](https://support.unity3d.com/hc/en-us/articles/360001252086-UNet-Deprecation-FAQ)). We are already transitioning the code away from UNET, but while we are, if you try to use MercuryMessaging in Unity 2019.1.4 and beyond, you may encounter compilation issues. To resolve these, all you need to do is ensure that you have the Multiplayer HLAPI enabled in packages (Unity->Window->Package Manager->Multiplayer HLAPI (Install)).**

# Scene set-up
We want the scene controller to listen to input from the keyboard, and then hide or show a pair or spheres in the scene.

* Open up the Tutorial1_Base scene.
   * The scene comes with a number of items.
* Let's add a Mercury Relay Node to the scene controller. First select the scene controller.
   * Select **Add Component**
   * Type in "MmRelayNode" - Select that component

We also need to make our spheres reactive to Mercury.
* On each sphere, add a MmRelayNode and a MmBaseResponder to each node as well.
   * We'll be using MmBaseResponders on our spheres, which can respond to a Message with the MmMethod.SetActive method.
      * When a SetActive message is received, the responder invokes Unity's `setActive` method on the GameObject to enable/disable a GameObject
      * NOTE: Mercury can still send Messages to disabled GameObjects

Now we'll want to set up a basic Mercury hierarchy. The SceneController will be the "parent" of both spheres.
 * Select the SceneController
 * Press the "+" button in the routing table, and then drag-and-drop one of the Sphere GameObjects onto the empty behavior field for the newly created row. 
 * You should see that the name field is taken from the GameObject name automatically. Additionally, the item is labeled a "Child" level item. 
    * You can change the name if you want.
 * Do the same for the second sphere.
 * Great! You've set up the relationships in the Mercury hierarchy.

Now let's create a script that can send a message through the relay node to it's children.
* In your project folder, create a new C# script. Let's name this "T1_SceneController.cs." 
* Add this script to the SceneController GameObject.
   * Select **Add Component**
   * Type in "T1_SceneController" - Select that component

# Message invocation
We'll now prepare to handle this 
* Open the T1_SceneController.cs file to edit.
* Add the "using MercuryMessaging;" directive to the top of the file, under the current list of directives.
* Since this script isn't an MmResponder, let's get a handle to the MmRelayNode on the same object.
* Create a member variable in the script to store the relay node. 
* Also, create a member variable to store our current state.

```
MmRelayNode _myRelayNode;
bool active = true;
```

* Your `Start` function should look like this:

```
        public void Start () {
            _myRelayNode = GetComponent<MmRelayNode>();
        }
```

* Let's add a few lines in the Update method to handle input. Once the space bar is pressed, a message will be sent to this object's own relay node. Your update method should look like this:
```
        void Update () {
            if(Input.GetKeyDown(KeyCode.Space))
            {
                active = !active;
                _myRelayNode.MmInvoke(MmMethod.SetActive, active,
                   new MmMetadataBlock(MmLevelFilter.Child, MmActiveFilter.All));
            }
         }
```

In this example, the `MmInvoke` is sending a message with the following:
* Method: `MmMethod.SetActive`
* Payload: `boolean active`
* MetadataBlock: Simple routing to all active children. 

# Test Scene
That's all we need to get started.

* Go back to your Unity scene and press Play.
* Once the scene is started, press the space bar to toggle the spheres in the scene.

Great job, you've prepared your first Mercury project! Mercury is highly customizable, so be sure to check out the other tutorials to see what else you can do. Additionally, please find [Mercury's documentation here](https://columbiacgui.github.io/MercuryMessaging/html/index.html).

In the [next tutorial](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorial-2:-Basic-Routing) we'll explore some basic routing with Mercury.