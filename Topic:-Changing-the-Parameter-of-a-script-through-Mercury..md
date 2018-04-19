[Return to Home](https://github.com/ColumbiaCGUI/MercuryMessaging/wiki)

Let's consider the simple example of changing a parameter in one script, from another, the easiest way with Mercury is to MmInvoke to the object (class, not Unity) you want, using either a Mercury Relay Node as an intermediary, or just MmInvoking the responder directly. In Mercury, literally everything happens through MmInvokes - both the internals of the framework and application-level implementations are built on it.

So let's say you want to update a boolean, but you don't know the class structure of the receiving side, the call would look something like this:

```
myComponentScript.GetRelayNode().MmInvoke((MmMethod)MyMethodEnum.ChangeState, true), new MmMetadataBlock(MmLevelFilter.Self));
```

That's going to happen on the calling side. The first parameter is the method definition (which can be anything, providing your receiving side knows how to deal with that function value - and the framework provides a few defaults, e.g., SetActive). The second parameter in this case is a boolean. Now, usually the second parameter of the MmInvoke is the payload of the call. I provide a bunch of convenience methods to make it easier to send messages and not directly have to construct a MmMessage. Here, for example. I pass a 'true,' which will be converted into a `MmMessageBool` by my system. If you wanted to construct the message yourself, all you need to do is:

```
new MmMessageBool(true);
```

Now, `MmMessageBools` derive from MmMessage. So if you wanted to, you can construct your own message type, and my system won't care. When deriving, the important thing is to make sure you override the Serialize and Deserialize functions (and call the base serialize/deserialize - don't forget that bit). This makes sure that you can then throw in networking (without any effort on your part. That said, if you don't override the serialize/deserialize, but never use networking, it will still work fine.

Take a look at `MmMessageBool` to get an example of how to derive.

The last part of the MmInvoke with the MetadataBlock. This allows you to specify exactly how a message is to propagate through a "Mercury Network." Again, it's mostly automatic from the default usage. The default MetadataBlock, the one that's used if you don't pass a parameter, looks like this:
```
            MmLevelFilter levelFilter = MmLevelFilterHelper.SelfAndChildren,
            MmActiveFilter activeFilter = MmActiveFilter.Active,
            MmSelectedFilter selectedFilter = MmSelectedFilter.All,
            MmNetworkFilter networkFilter = MmNetworkFilter.All
```

`Level` indicates whether: 
* You want you message to execute only on the Node/Responder that received it,
* You want the message to propagate on children, or
* You want the message to go upwards instead, propagating through your direct ancestors.
We provide a utility called `MmLevelFilterHelper`, that allows you to more easily get compound level filters (e.g., self + children).  

`Active` is simply you want to execute only on active GameObjects, or all.
Selected is undefined for the base `MmRelayNode`, but is used in derivations (`MmRelaySwitchNode` uses it to return the "current" responder in the responder list).
Network allows you to indicate whether you want to be executed only on the network (bypassing local executing - very helpful if you need that), only locally, or both.

So you can specify pretty much the exact thing you want to pass along, and how it gets passed along. It is fully expandable (you can change even the core routing through derivations of `MmRelayNode` if you want, or just update how you want the selected filter to be handled, for example).

The receiving side (in a `MmResponder` class - usually derived from the `MmBaseResponder`) needs to have an MmInvoke function of it's own. It should look something like this:

```
public override void MmInvoke(MmMessageType msgType, MmMessage message)
        {
            switch ((My_MmMethodsEnum)message.MmMethod)
            {
                case My_MmMethodsEnum.ChangeState:
                    ChangeMyState(message as MmMessageBool);
                    break;
                case My_MmMethodsEnum.NewPosition:
                    HandlePosition(message as MmMessageVector3);
                    break;
                default:
                    base.MmInvoke(msgType, message);
                    break;
            }
        }

public void ChangeMyState(MmMessageBool msg)
{
     bool myState = msg.value;
}
```

And that's it from a Mercury-connection perspective. The `ChangeMyState` would be defined by you (like I do above). You can even just throw the handling code in the `MmInvoke` function (it wouldn't be particularly clean!). For the base message types, I usually provide the payload in a variable called value, but you'll want to check the particular class - the whole thing is commented so it should hopefully be straightforward.

Now, technically speaking, you could even just implement the `IMmResponder` interface to make any class "respondable," but it will possibly break some things because of how Unity handles Interfaces exposed to the Editor, so we don't recommend it. If Unity changes how it handles C# Interfaces in the editor, we'll update Mercury to support auto-grabbing `IMmResponder` interface implementations automatically, in addition to derivations of the `MmResponder` class.