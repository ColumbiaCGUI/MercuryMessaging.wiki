# Mercury Messaging — Study Training Tutorial

This tutorial teaches the Mercury messaging concepts needed for the study tasks. Work through each section in order; each builds on the previous one.

---

## 1. Adding MmRelayNode and Registering Routing

Mercury routes messages through its own **routing table**. The routing table typically mirrors Unity's Transform hierarchy, but connections must be **explicitly registered**. Every GameObject that sends or receives messages needs an **MmRelayNode** component.

**Steps to add MmRelayNode:**
1. Select a GameObject in the Hierarchy panel
2. In the Inspector, click **Add Component**
3. Search for **MmRelayNode** and add it

The parent-child relationships in the Hierarchy panel define the message routing topology:

```
Parent [MmRelayNode]
├── ChildA [MmRelayNode]
├── ChildB [MmRelayNode]
└── ChildC [MmRelayNode]
```

### Registering Relay Nodes (Required!)

After adding MmRelayNode components, you must **register** child relay nodes with their parent's routing table. Without this step, messages will not flow between relay nodes.

In your script's `Start()` method, add:

```csharp
void Start()
{
    var relay = GetComponent<MmRelayNode>();
    var parentRelay = transform.parent.GetComponent<MmRelayNode>();
    if (parentRelay != null)
    {
        parentRelay.MmAddToRoutingTable(relay, MmLevelFilter.Child);
        relay.AddParent(parentRelay);
    }
}
```

> **Key insight:** The routing table defines the routing topology — parent-child layout determines who can talk to whom. But you must **register** each relay node so Mercury knows the connection exists.

> **Note:** Responders on the **same** GameObject as a relay node are registered automatically. This manual step is only needed for relay-to-relay connections across different GameObjects.

---

## 2. Creating a Responder

A **responder** is a component that reacts to Mercury messages. Create one by extending `MmBaseResponder`:

```csharp
using UnityEngine;
using MercuryMessaging;

public class MyResponder : MmBaseResponder
{
    protected override void ReceivedMessage(MmMessageFloat message)
    {
        float val = message.value;  // NOTE: lowercase .value
        Debug.Log("Received float: " + val);
    }

    protected override void ReceivedMessage(MmMessageString message)
    {
        string val = message.value;  // NOTE: lowercase .value
        Debug.Log("Received string: " + val);
    }
}
```

**Important rules:**
- Use `protected override` for `ReceivedMessage` handlers
- Message types are **concrete classes**: `MmMessageFloat`, `MmMessageString`, `MmMessageInt`, `MmMessageBool` — NOT generics like `MmMessage<float>`
- The value field is always lowercase: `.value`
- Adding `MmBaseResponder` to a GameObject automatically adds `MmRelayNode` too

### Override Methods for Standard Actions

Besides typed message handlers, you can override these standard methods:

```csharp
public class MyResponder : MmBaseResponder
{
    // Called when MmMethod.SetActive is received
    public override void SetActive(bool active)
    {
        Debug.Log("Active: " + active);
    }

    // Called when MmMethod.Switch is received (e.g., mode changes)
    protected override void Switch(string modeName)
    {
        Debug.Log("Switched to: " + modeName);
    }
}
```

---

## 3. Tier 1 API: Simple One-Liners

The simplest way to send messages. These execute immediately — no `.Execute()` needed.

### Sending DOWN (to children/descendants)

```csharp
MmRelayNode relay = GetComponent<MmRelayNode>();

relay.BroadcastValue(42);              // sends int DOWN
relay.BroadcastValue(3.14f);           // sends float DOWN
relay.BroadcastValue("hello");         // sends string DOWN
relay.BroadcastValue(true);            // sends bool DOWN
relay.BroadcastSetActive(true);        // sends SetActive DOWN
relay.BroadcastSwitch("NightMode");    // sends Switch DOWN
relay.BroadcastInitialize();           // sends Initialize DOWN
```

### Sending UP (to parents/ancestors)

```csharp
relay.NotifyValue("status update");    // sends string UP to parents
relay.NotifyValue(42);                 // sends int UP to parents
relay.NotifyComplete();                // sends Complete UP to parents
```

> **Memory aid:** "Broadcast" = DOWN (like a radio tower broadcasting outward). "Notify" = UP (like notifying your supervisor).

---

## 4. Tier 2 Fluent API: Full Control

For more control over routing, use the fluent chain. **Always end with `.Execute()`.**

```csharp
relay.Send("hello").ToChildren().Execute();
relay.Send(42f).ToParents().Execute();
relay.Send("alert").ToAll().Execute();
```

### Direction Methods

| Method | Where messages go |
|--------|-------------------|
| `.ToChildren()` | Direct children only |
| `.ToParents()` | Direct parents only |
| `.ToDescendants()` | All descendants (children, grandchildren, ...) |
| `.ToAncestors()` | All ancestors (parents, grandparents, ...) |
| `.ToAll()` | Both up AND down (bidirectional) |
| `.ToSiblings()` | Same-level nodes |

### Spatial Filtering

Mercury can filter messages by **distance** — only objects within a radius receive the message:

```csharp
// Send "warning" only to objects within 2 meters of THIS relay node
relay.Send("warning").ToAll().Within(2f).Execute();

// Send "emergency" only to objects within 1 meter
relay.Send("emergency").ToAll().Within(1f).Execute();
```

> **Important:** `Within(radius)` measures distance from the **relay node calling `.Send()`** to each potential receiver. The relay node's Transform position is the center point.

---

## 5. Direction Summary

```
      Ancestors ↑
          |
    ┌─────┴─────┐
    │ This Node  │  ← ToAll() = up + down
    └─────┬─────┘
          |
    Descendants ↓
```

| If you want to send... | Use... |
|-------------------------|--------|
| Down to children | `relay.BroadcastValue(x)` or `.ToChildren()` |
| Down to ALL descendants | `.ToDescendants()` |
| Up to parents | `relay.NotifyValue(x)` or `.ToParents()` |
| Up to ALL ancestors | `.ToAncestors()` |
| Both directions | `.ToAll()` |

---

## 6. Common Pitfalls

### Pitfall 1: Generic message types don't exist
```csharp
// WRONG — will NOT compile:
MmMessage<float> msg;

// CORRECT — use the concrete type:
MmMessageFloat msg;
```

### Pitfall 2: Value field is lowercase
```csharp
// WRONG:
float val = message.Value;   // uppercase V — does NOT exist

// CORRECT:
float val = message.value;   // lowercase v
```

### Pitfall 3: Within() measures from the relay node
`Within(2f)` measures 2 meters from the relay node's `transform.position`, not from some other object. Make sure the relay node is positioned where you want the distance measured from.

### Pitfall 4: ReceivedMessage must be protected override
```csharp
// WRONG:
public void ReceivedMessage(MmMessageFloat msg) { }           // not an override
void ReceivedMessage(MmMessageFloat msg) { }                  // not an override

// CORRECT:
protected override void ReceivedMessage(MmMessageFloat msg) { }
```

### Pitfall 5: Direction matters
- `BroadcastValue()` goes **DOWN** (to descendants)
- `NotifyValue()` goes **UP** (to ancestors)

Using the wrong direction means no object receives the message.

---

## 7. Practice Exercise

Try this before starting the study tasks:

1. Create two empty GameObjects: **Sender** and **Receiver**
2. Make **Receiver** a child of **Sender** in the Hierarchy
3. Add `MmRelayNode` to **Sender**
4. Create a new script `PracticeReceiver.cs`:

```csharp
using UnityEngine;
using MercuryMessaging;

public class PracticeReceiver : MmBaseResponder
{
    protected override void ReceivedMessage(MmMessageString message)
    {
        Debug.Log("Received: " + message.value);
    }
}
```

5. Add `PracticeReceiver` to **Receiver** (this auto-adds MmRelayNode)
6. Create a new script `PracticeSender.cs`:

```csharp
using UnityEngine;
using MercuryMessaging;

public class PracticeSender : MonoBehaviour
{
    private MmRelayNode relay;

    void Start()
    {
        relay = GetComponent<MmRelayNode>();
    }

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space))
        {
            relay.BroadcastValue("Hello from Sender!");
        }
    }
}
```

7. Add `PracticeSender` to **Sender**
8. Enter Play Mode and press Space — you should see "Received: Hello from Sender!" in the Console

**If it works, you're ready for the study tasks!**

---

## Quick Recap

| Concept | Example |
|---------|---------|
| Send down | `relay.BroadcastValue("hello")` |
| Send up | `relay.NotifyValue("status")` |
| Fluent chain | `relay.Send("msg").ToAll().Within(2f).Execute()` |
| Receive messages | `protected override void ReceivedMessage(MmMessageString msg)` |
| Access value | `msg.value` (lowercase) |
| Mode changes | `protected override void Switch(string modeName)` |
