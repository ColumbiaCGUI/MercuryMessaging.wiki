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
                case MmMethod.NoOp:
                    break;
                case MmMethod.SetActive:
                    var messageBool = (MmMessageBool) message;
                    SetActive(messageBool.value);
                    break;
                case MmMethod.Refresh:
                    var messageTransform = (MmMessageTransformList) message;
                    Refresh(messageTransform.transforms);
                    break;
                case MmMethod.Initialize:
                    Initialize();
                    break;
                case MmMethod.Switch:
                    var messageString = (MmMessageString) message;
                    Switch(messageString.value);
                    break;
                case MmMethod.Complete:
                    var messageCompleteBool = (MmMessageBool)message;
                    Complete(messageCompleteBool.value);
                    break;
                case MmMethod.TaskInfo:
                    var messageSerializable = (MmMessageSerializable)message;
                    ApplyTaskInfo(messageSerializable.value);
                    break;
                case MmMethod.Message:
                    ReceivedMessage(message);
                    break;
                case MmMethod.MessageBool:
                    ReceivedMessage((MmMessageString)message);
                    break;
                case MmMethod.MessageByteArray:
                    ReceivedMessage((MmMessageByteArray)message);
                    break;
                case MmMethod.MessageFloat:
                    ReceivedMessage((MmMessageFloat)message);
                    break;
                case MmMethod.MessageInt:
                    ReceivedMessage((MmMessageInt)message);
                    break;
                case MmMethod.MessageSerializable:
                    ReceivedMessage((MmMessageSerializable)message);
                    break;
                case MmMethod.MessageString:
                    ReceivedMessage((MmMessageString)message);
					break;
                case MmMethod.MessageTransform:
                    ReceivedMessage((MmMessageTransform)message);
                    break;
                case MmMethod.MessageTransformList:
                    ReceivedMessage((MmMessageTransformList)message);
                    break;
                case MmMethod.MessageVector3:
                    ReceivedMessage((MmMessageVector3)message);
                    break;
                case MmMethod.MessageVector4:
                    ReceivedMessage((MmMessageVector4)message);
                    break;
                default:
                    Debug.Log(message.MmMethod.ToString());
                    throw new ArgumentOutOfRangeException();
            }
        }
```
