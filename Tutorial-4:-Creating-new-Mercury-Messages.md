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

Note: The [MmInvoke](https://columbiacgui.github.io/MercuryMessaging/html/interface_mercury_messaging_1_1_i_mm_responder.html#a28c17df0f0de94f789f83d472618110d) method takes a MmMessage as a parameter. MmRelayNodes include a number of utility overrides of MmInvoke that take supported payload (such as string, int, float, etc.) and automatically generate new messages, to simplify development.

Derivations of MmMessage will include additional member variables to handle the particular payload of the message.

When you create your own message types, you'll need to override 3 methods to ensure proper functionality:
* Copy
   * Relay Nodes will sometimes need to create copies of messages, to ensure that this works properly, you'll need to specify how your payload is to be copied.
* Deserialize
   * For networking: Used by the lower-level networking infrastructure to deserialize a message (byte array to object).
* Serialize
   * For networking: Used by the lower-level networking infrastructure to serialize a message (object to byte array).