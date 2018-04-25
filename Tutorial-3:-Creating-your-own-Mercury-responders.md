[Return to Home](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)

In this tutorial, you'll create your own Mercury Responders.
Additionally, you'll explore creating your own Mercury methods.

With Mercury, you can specify exactly how you want your code to handle a message. This code is placed in a Responder.

Note: Relay nodes are technically responders as well! They derive from the MmResponder class (which implements the IMmResponder interface - where MmInvoke is specified). The special thing about relay nodes is all of the routing logic that is present in the MmRelayNode's MmInvoke method override (in addition to all of the specialized member variables and utility methods).

So, your own message handling code will like in a MmResponder derivation. To make your life easier, we provide the MmBaseResponder class which handles much of message handling you would normally require.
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
Open 