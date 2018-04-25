[Return to Tutorials](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorials)

In this tutorial, you'll create custom Mercury Messages.

There are two standard ways of creating new messages. 
* Deriving from MmMessage
* Passing a class which implements the IMmSerializable interface to the MmMessageSerializable

# [MmMessage](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message.html)
MmMessage is the base message type for all messages when using Mercury. A few important member variables:
* [MmMetadataBlock](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_metadata_block.html) - This indicates how a message is to be routed through a Mercury Network
* [MmMethod](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message.html#ae65ffc2606c0dfa83bd5b20b1136b9fb) - Indicates the "method" of the message. This is useful when sending multiple different message types to a responder, to help differentiate between them.

It also includes Serialization and Deserialization methods. These are used when Mercury is used in a networked context (please see [the networking tutorial](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorial-5:-Basic-networking-with-Mercury) for more details.

Derivations of MmMessage will include additional member variables to handle the particular payload of the message.

When you create your own message types, you'll need to override 3 methods to ensure proper functionality:
* Copy
   * Relay Nodes will sometimes need to create copies of messages, to ensure that this works properly, you'll need to specify how your payload is to be copied.
* Deserialize
   * For networking: Used by the lower-level networking infrastructure to deserialize a message (byte array to object).
* Serialize
   * For networking: Used by the lower-level networking infrastructure to serialize a message (object to byte array).

## Constructing a Mercury Message
Note: The [MmInvoke](https://columbiacgui.github.io/MercuryMessaging/html/interface_mercury_messaging_1_1_i_mm_responder.html#a28c17df0f0de94f789f83d472618110d) method takes a MmMessage as a parameter. MmRelayNodes include a number of utility overrides of MmInvoke that take supported payload (such as string, int, float, etc.) and automatically generate new messages, to simplify development.

All of the default Mercury message types support construction of the message by constructor, where the parameters of the constructor are used to create the payload. For example, in creating a [string message](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_string.html):
```
MmMessageString ms = new MmMessageString(
   "hello_world", //string payload
);
```
But you could also define it in much more detail:
```
MmMessageString ms = new MmMessageString(
   "hello_world", //string payload
   MmMethod.MessageString, //MmMethod method type
   new MmMetadataBlock( //Metadata block
      MmLevelFilter.Child, //Send to children relay nodes
      MmActiveFilter.All, //Send to all relay nodes, regardless of GameObject active status
      MmSelectedFilter.All, //Send to all relay nodes, including "unselected" objects
      MmNetworkFilter.All //Send to all local and networked nodes
   )
);
```

## Default, Framework-provided message types
Mercury provides the following messages types:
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

# [MmMessageSerializable](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_serializable.html)
We provide a special derivation of MmMessage that includes as payload a handle to an implementation of the [IMmSerializable](https://columbiacgui.github.io/MercuryMessaging/html/interface_mercury_messaging_1_1_task_1_1_i_mm_serializable.html) interface. 
As with derivations of MmMessage, you need to implement the following:
* Copy
* Deserialize
* Serialize

Using MmSerializable allows you to turn your own classes into MmMessages!

# Scene set up
In this scene, we'll want to use an override of a MmBaseMethod, in our own derivation, to enable gravity on a sphere so that it drops on the ground. When the sphere collides with the ground, it will send a new message to the InputHandler, which will change its color.

we'll want to use an override of a MmBaseMethod, in our own derivation, to enable gravity on a sphere so that it drops on the ground.

To get started, open up the Tutorial 3 base scene.
The scene contains 3 objects: a sphere, a ground plane, and an InputHandler GameObject. The sphere has a rigid body component and a collider. The Ground object also has a collider. 

* Start by adding a MmRelayNode to each object (select each item, then Add Component, then type MmRelayNode).
* Select the InputHandler.
* Press the "+" button in the InputHandler's routing table, and then drag-and-drop the Sphere GameObject onto the empty behavior field for the newly created row.

We'll need a few new scripts. Create the following InputHandler.cs, SphereResponder.cs. Open all of the scripts.
* Drag, or Add-Component InputHandler.cs onto InputHandler.
* Drag, or Add-Component SphereResponder.cs onto Sphere.