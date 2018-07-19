[Return to Tutorials](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorials)

![Physically powered sphere floating above ground plane.](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Images/Tutorial3/Tutorial3.png)

In this tutorial, you'll create your own Mercury Responders.
Additionally, you'll explore creating your own Mercury methods.

With Mercury, you can specify exactly how you want your code to handle a message. This code is placed in a Responder.

Note: Relay nodes are technically responders as well! They derive from the MmResponder class (which implements the IMmResponder interface - where MmInvoke is specified). The special thing about relay nodes is all of the routing logic that is present in the MmRelayNode's MmInvoke method override (in addition to all of the specialized member variables and utility methods).

So, your own message handling code will live in a MmResponder derivation. To make your life easier, we provide the MmBaseResponder class which handles much of message handling you would normally require.
* As noted in Tutorial 1, you could create your own implementation of the IMmResponder interface, but you won't be able to drag-and-drop your scripts onto the relay node and would need to do this by script. This is due to how Unity's Editor deals with C# interface abstractions, and unfortunately has not yet been addressed. 

# [MmBaseResponder](https://columbiacgui.github.io/MercuryMessaging/html/class_mercury_messaging_1_1_mm_base_responder.html)
The MmBaseResponder class is a derivation of the MmResponder class and handles many of the common routing tasks you would need and provides an override-able method that handles each message type provided by Mercury by default.

As you'll see soon, all Message handling in responders starts in the override of the MmInvoke method.
The code below is the MmBaseResponder's override of the function. When you derive from MmBaseResponder, you can override the specific method handling a particular message type, or override the entire MmInvoke method.

```
        public override void MmInvoke(MmMessageType msgType, MmMessage message)
        {
            var type = message.MmMethod;

            switch (type)
            {
                case MmMethod.SetActive:
                    var messageBool = (MmMessageBool) message;
                    SetActive(messageBool.value);
                    break;
                case MmMethod.Initialize:
                    Initialize();
                    break;
                {...}
                case MmMethod.MessageBool:
                    ReceivedMessage((MmMessageString)message);
                    break;
                case MmMethod.MessageFloat:
                    ReceivedMessage((MmMessageFloat)message);
                    break;
                case MmMethod.MessageInt:
                    ReceivedMessage((MmMessageInt)message);
                    break;
                {...}
            }
        }

        public virtual void SetActive(bool active)
        {
            gameObject.SetActive(active);
        }
```

# [MmMethod](https://columbiacgui.github.io/MercuryMessaging/html/namespace_mercury_messaging.html#a7bf6fb9e3027456756c46250d5c54c1e) - Message Type Identifiers
One thing you may have noticed in the code in the previous section is the switch on a value of type MmMethod.

To help you in handling messages, Mercury allows you to pass messages with a method name, "MmMethod." This is simply an enum. Mercury provides the following types:
* NoOp = 0
* Initialize = 1
* SetActive = 2
* Refresh = 3
* Switch = 4
* Complete = 5
* TaskInfo = 6
* Message = 7
* MessageBool = 8
* MessageByteArray = 9
* MessageFloat = 10
* MessageInt = 11
* MessageSerializable = 12
* MessageString = 13
* MessageTransform = 14 
* MessageTransformList = 15
* MessageVector3 = 16
* MessageVector4 = 17
* Transform = 18

Since this is simply an enum, you can define your own method types. When you pass your method enum or direct number to an MmInvoke, just cast it to MmMethod, like so:
```
myRelayNode.MmInvoke((MmMethod)MyMethods.Method1, myMessage);
```

We recommend starting your method values above 100, so that you can use derive from MmBaseResponders without clashing with the handling of the base message types.

# Scene set up
In our new scene, we'll want to use an override of a MmBaseMethod, in our own derivation, to enable gravity on a sphere so that it drops on the ground. When the sphere collides with the ground, it will send a new message to the InputHandler, which will change its color.

To get started, open up the Tutorial3_Base scene.
The scene contains 3 objects: a sphere, a ground plane, and an InputHandler GameObject. The sphere has a rigid body component and a collider. The Ground object also has a collider. 

* Start by adding a MmRelayNode to each object (select each item, then Add Component, then type MmRelayNode).
* Select the InputHandler.
* Press the "+" button in the InputHandler's routing table, and then drag-and-drop the Sphere GameObject onto the empty behavior field for the newly created row.

We'll need a few new scripts. Create the following: T3_InputHandler.cs, T3_SphereResponder.cs. Open all of the scripts.
* Drag, or Add-Component T3_InputHandler.cs onto InputHandler.
* Drag, or Add-Component T3_SphereResponder.cs onto Sphere.

# New Responder
Let's first look at the T3_SphereResponder.cs script. This is where we'll want to handle the gravity-enabling message.

Looking at the collection of message types supported by MmBaseResponder, we can just reuse the Initialize method.

First, add the "using MercuryMessaging;" directive to the top of the file, under the current list of directives.

Next, change the signature of the class so that it derives from MmBaseResponder:
```
public class T3_SphereResponder : MmBaseResponder {
```
Now it derives from MmBaseResponder. As shown in the MmBaseResponder section above, that class' MmInvoke takes a message with MmMethod type: Initialize, and calls its own Initialize method. It's virtualized, so let's overload it:
```
        public override void Initialize()
        {
           GetComponent<Rigidbody>().useGravity = true;
        }
```
Now, when this responder receives an Initialize message, gravity will be enabled on that object.

# Input Handler 
We will now add some logic to the T3_InputHandler.cs script. 

First, add the "using MercuryMessaging;" directive to the top of the file, under the current list of directives.

Next, change the signature of the class so that it derives from MmBaseResponder (you'll need this below):
```
public class T3_InputHandler : MmBaseResponder {
```

Add the following to the Update Method:
```
            if(Input.GetKeyDown(KeyCode.Space))
            {
                GetRelayNode().MmInvoke(MmMethod.Initialize);
            }
```
That's it!

# Test Scene
Go back to Unity and hit play.
Press the space bar and the sphere will drop onto the ground plane.
Great job! 

We also want to change the color of the InputHandler's cube to help indicate that a collision has occurred.

# Collision and new message
Go back to the T3_SphereResponder.cs script. 
We're going to send a message using a new MmMethod value, which MmBaseResponder doesn't handle by default. This message will indicate that a collision has occurred between a pair objects (to which it has no direct connection).

Above the class definition, add the following:
```
public enum T3_myMethods
{
	Collision = 100
}
```

Then, in the class, add the following method:
```
public void OnCollisionEnter()
    {
        GetRelayNode().MmInvoke((MmMethod)T3_myMethods.Collision,
            new MmMetadataBlock(MmLevelFilter.Parent));
    }
```
This will trigger a upward-directional message (which will reach the InputHandler), using the MmMethod type: Collision.

# Overriding MmInvoke
Go back to the T3_InputHandler.cs script.

We need to be able to handle the new message type, Collision.

First, let's create a method that can change the color of the object:
```
public void ChangeColor()
    {
        GetComponent<MeshRenderer>().material.color = new Color(0.5f, 0.3f, 0.1f);
    }
```

Next, let's override the MmBaseResponder's MmInvoke:

```
public override void MmInvoke(MmMessageType msgType, MmMessage message)
    {
        var type = message.MmMethod;

        switch (type)
        {
            case (MmMethod)T3_myMethods.Collision:
                ChangeColor();
                break;
            default:
                base.MmInvoke(msgType, message);
                break;
        }
    }
```

That's it, let's test again.

# Complete Test
Go back to Unity and press play.
Press spacebar - the sphere will fall, and when it collides with the ground, the color of the InputHandler cube will change.

Congratulations, you've created your own Responder!

In the [next tutorial](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki/Tutorial-4:-Creating-new-Mercury-Messages), we're going to create our own Messages.