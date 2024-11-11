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
```cs
MmMessageString ms = new MmMessageString(
   "hello_world", //string payload
);
```
But you could also define it in much more detail:
```cs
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

## [MmMessageTypes](https://columbiacgui.github.io/MercuryMessaging/html/namespace_mercury_messaging.html#a4faf97c39748c9c8932576a87512fc0e)
One additional note, when creating your own messages types, and if using networking, you will need to provide a message type numerical identifier.
Mercury defines an enum with a full list of all of the default provided message types (numerical values 1001-1011).
You can safely define any message type values beginning from 1100.

# [MmMessageSerializable](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_message_serializable.html)
We provide a special derivation of MmMessage that includes as payload a handle to an implementation of the [IMmSerializable](https://columbiacgui.github.io/MercuryMessaging/html/interface_mercury_messaging_1_1_task_1_1_i_mm_serializable.html) interface. 
As with derivations of MmMessage, you need to implement the following:
* Copy
* Deserialize
* Serialize

Using MmSerializable allows you to turn your own classes into MmMessages!

# Scene set up
In this scene, we will synchronize the color of two objects by transmitting a new color message.

To get started, open up the Tutorial 4 base scene.
The scene contains 2 objects: a sphere and a cylinder. 

* Start by adding a MmRelayNode to each object (select each item, then Add Component, then type MmRelayNode).
* Select the Sphere.
* Press the "+" button in the Sphere's routing table, and then drag-and-drop the cylinder GameObject onto the empty responder field for the newly created row.

We'll need a few new scripts. Create the following: T4_SphereHandler.cs, T4_CylinderResponder.cs, T4_ColorMessage.cs.
* Drag, or Add-Component T4_SphereHandler.cs onto Sphere.
* Drag, or Add-Component T4_CylinderResponder.cs onto Cylinder.

# New Color Message
Open the T4_ColorMessage.cs script.

Now, make the class derive from MmMessage:
```cs
public class T4_ColorMessage : MmMessage {
```

Let's add our new color payload as a member variable (this is what we'll be passing).
```cs
public Color value;
```

We'll want a constructor that takes in color:
```cs
public T4_ColorMessage(Color iVal,
    MmMethod mmMethod,
    MmMessageType mmMType,
    MmMetadataBlock metadataBlock)
    : base(metadataBlock, mmMType)
{
    value = iVal;
    MmMethod = mmMethod;
    MmMessageType = mmMType;
    MetadataBlock = metadataBlock;
}

```


Now, you can also override the Copy method. Overriding Serialize and De-serialize are not necessary for this tutorial:
```cs
    public override MmMessage Copy()
    {
        T4_ColorMessage newMessage = new T4_ColorMessage(this.value, this.MmMethod, this.MmMessageType, this.MetadataBlock);

        return newMessage;
    }
```

# Set up our input handler
In the Sphere input handler, we'll want to detect various key presses and change the color of the cylinder accordingly.
Start by opening the T4_SphereHandler.cs file.

First, add the following method enum above the class:
```cs
public enum T4_myMethods
{
   UpdateColor = 100,
}
```

And in anticipation of our new message type, also add the following message type enum above the class:
```cs
public enum T4_myMsgTypes
{
   Color = 1100
}
```

Now, make this class a derivation of MmBaseResponder:
```cs
public class T4_SphereHandler : MmBaseResponder {
```

Next, add the following code to the Update method in T4_InputHandler.cs:

```cs
        if (Input.GetKeyDown(KeyCode.Alpha1))
        {
            GetRelayNode().MmInvoke(
                new T4_ColorMessage(new Color(1, 0, 0, 1),
                (MmMethod)T4_myMethods.UpdateColor,
                (MmMessageType)T4_myMsgTypes.Color,
                new MmMetadataBlock(MmLevelFilter.Child)));
        }
        if (Input.GetKeyDown(KeyCode.Alpha2))
        {
            GetRelayNode().MmInvoke(
                new T4_ColorMessage(new Color(0, 1, 0, 1),
                (MmMethod)T4_myMethods.UpdateColor,
                (MmMessageType)T4_myMsgTypes.Color,
                new MmMetadataBlock(MmLevelFilter.Child)));
        }
        if (Input.GetKeyDown(KeyCode.Alpha3))
        {
            GetRelayNode().MmInvoke(
                new T4_ColorMessage(new Color(0, 0, 1, 1),
                (MmMethod)T4_myMethods.UpdateColor,
                (MmMessageType)T4_myMsgTypes.Color,
                new MmMetadataBlock(MmLevelFilter.Child)));
        }
 ```

# CylinderResponder - Reacting to color message
We need to be able to react to our new message type.

First, make the class derive from MmBaseResponder:
```cs
public class T4_CylinderResponder : MmBaseResponder {
```

We also need to override the MmBaseResponder's MmInvoke in the scripts where we call MmInvoke. 
In this case, add the following code snippet to both `T4_SphereHandler.cs` and `T4_CylinerResponder.cs`.
This is to respond to our new color message type:

```cs
    public override void MmInvoke(MmMessage message)
    {

        var type = message.MmMethod;

        switch (type)
        {
            case ((MmMethod)T4_myMethods.UpdateColor):
                Color col = ((T4_ColorMessage) message).value;
                ChangeColor(col);
                break;
            default:
                base.MmInvoke(message);
                break;
        }
    }
```

Now, let's create a method that can change the color of the object. Add this to both `T4_SphereHandler.cs` and `T4_CylinerResponder.cs`.

```cs
public void ChangeColor(Color col)
{
    GetComponent<MeshRenderer>().material.color = col;
}
```

Your complete `T4_SphereHandler.cs` and `T4_CylinerResponder.cs` should look like this:

### T4_SphereHandler.cs

```cs
using UnityEngine;
using MercuryMessaging;

public enum T4_myMethods
{
    UpdateColor = 100,
}

public enum T4_myMsgTypes
{
    Color = 1100
}

public class T4_SphereHandler : MmBaseResponder
{
    public void ChangeColor(Color col)
    {
        GetComponent<MeshRenderer>().material.color = col;
    }

    public override void MmInvoke(MmMessage message)
    {
        var type = message.MmMethod;

        switch (type)
        {
            case ((MmMethod)T4_myMethods.UpdateColor):
                Color col = ((T4_ColorMessage)message).value;
                ChangeColor(col);
                break;
            default:
                base.MmInvoke(message);
                break;
        }
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Alpha1))
        {
            GetRelayNode().MmInvoke(
                new T4_ColorMessage(new Color(1, 0, 0, 1),
                    (MmMethod)T4_myMethods.UpdateColor,
                    (MmMessageType)T4_myMsgTypes.Color,
                    new MmMetadataBlock(MmLevelFilter.Child)));
        }
        if (Input.GetKeyDown(KeyCode.Alpha2))
        {
            GetRelayNode().MmInvoke(
                new T4_ColorMessage(new Color(0, 1, 0, 1),
                    (MmMethod)T4_myMethods.UpdateColor,
                    (MmMessageType)T4_myMsgTypes.Color,
                    new MmMetadataBlock(MmLevelFilter.Child)));
        }
        if (Input.GetKeyDown(KeyCode.Alpha3))
        {
            GetRelayNode().MmInvoke(
                new T4_ColorMessage(new Color(0, 0, 1, 1),
                    (MmMethod)T4_myMethods.UpdateColor,
                    (MmMessageType)T4_myMsgTypes.Color,
                    new MmMetadataBlock(MmLevelFilter.Child)));
        }
    }
}
```

### T4_CylinerResponder.cs

```cs
using UnityEngine;
using MercuryMessaging;

public class T4_CylinderResponder : MmBaseResponder
{
    public void ChangeColor(Color col)
    {
        GetComponent<MeshRenderer>().material.color = col;
    }

    public override void MmInvoke(MmMessage message)
    {
        var type = message.MmMethod;

        switch (type)
        {
            case ((MmMethod)T4_myMethods.UpdateColor):
                Color col = ((T4_ColorMessage)message).value;
                ChangeColor(col);
                break;
            default:
                base.MmInvoke(message);
                break;
        }
    }
}
```

That's it, let's test again.