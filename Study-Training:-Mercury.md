# Mercury Messaging — Study Training Tutorial

This tutorial teaches the Mercury messaging concepts needed for the study tasks. Work through each section in order; each builds on the previous one.

---

## 1. Adding MmRelayNode and Wiring Routing Tables

Every GameObject that sends or receives messages needs an **MmRelayNode** component.

**Steps:**
1. Select a GameObject in the Hierarchy panel
2. In the Inspector, click **Add Component**
3. Search for **MmRelayNode** and add it

> **Critical:** The Transform hierarchy does NOT automatically create message routing. Mercury uses **explicit routing tables** that are separate from Unity's parent-child hierarchy. You must wire routing tables so nodes know about each other.

### Wiring Routing Tables

There are two ways to connect relay nodes. **You will use one of these in every task.**

#### Approach A: Inspector Wiring

1. Select the **parent** GameObject in the Hierarchy
2. In the Inspector, find the **MmRelayNode** component and its **Routing Table** section
3. Click **+** to add an entry
4. Drag a **child MmRelayNode** GameObject into the slot
5. Set the **Level Filter** to `Child`

Repeat for each child you want to connect.

#### Approach B: Code Wiring

```csharp
// In Start() or setup code:
MmRelayNode parentRelay = parentObj.GetComponent<MmRelayNode>();
MmRelayNode childRelay = childObj.GetComponent<MmRelayNode>();

// BOTH directions must be registered:
parentRelay.MmAddToRoutingTable(childRelay, MmLevelFilter.Child);
childRelay.AddParent(parentRelay);
```

> **Both directions are required.** The parent must know about the child (`MmAddToRoutingTable`) AND the child must know about the parent (`AddParent`). Missing either direction means messages cannot flow that way.

Once routing tables are wired, the message flow looks like this:

```
Parent [MmRelayNode]         ← can send DOWN to children
├── ChildA [MmRelayNode]     ← receives messages from Parent
├── ChildB [MmRelayNode]     ← receives messages from Parent
└── ChildC [MmRelayNode]     ← can send UP to Parent
```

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

### Pitfall 6: Forgetting to wire routing tables
The Transform hierarchy alone does **not** create message routing. If messages are not arriving, the most common cause is an unwired routing table. Check that:
- The parent relay has the child in its routing table (`MmAddToRoutingTable`)
- The child relay has the parent registered (`AddParent`)
- For Inspector wiring: the entry exists in the MmRelayNode's Routing Table section with the correct Level Filter

```csharp
// WRONG — objects are children in the Hierarchy, but NOT in Mercury's routing table:
// (nothing wired — BroadcastValue will reach nobody)

// CORRECT — routing table wired in code:
parentRelay.MmAddToRoutingTable(childRelay, MmLevelFilter.Child);
childRelay.AddParent(parentRelay);
```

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
6. **Wire the routing table** — this is required for messages to flow. Open `PracticeSender.cs` (step 7) and wire it in `Start()`:

```csharp
MmRelayNode senderRelay = GetComponent<MmRelayNode>();
MmRelayNode receiverRelay = receiverObj.GetComponent<MmRelayNode>();
senderRelay.MmAddToRoutingTable(receiverRelay, MmLevelFilter.Child);
receiverRelay.AddParent(senderRelay);
```

7. Create a new script `PracticeSender.cs`:

```csharp
using UnityEngine;
using MercuryMessaging;

public class PracticeSender : MonoBehaviour
{
    public GameObject receiverObj;   // drag Receiver here in Inspector
    private MmRelayNode relay;

    void Start()
    {
        relay = GetComponent<MmRelayNode>();

        // Wire the routing table — required for Mercury to route messages
        MmRelayNode receiverRelay = receiverObj.GetComponent<MmRelayNode>();
        relay.MmAddToRoutingTable(receiverRelay, MmLevelFilter.Child);
        receiverRelay.AddParent(relay);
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

8. Add `PracticeSender` to **Sender** and drag **Receiver** into the `receiverObj` field in the Inspector
9. Enter Play Mode and press Space — you should see "Received: Hello from Sender!" in the Console

**If it works, you're ready for the next exercise!**

### Spatial Filtering Practice (2 min)

Now try Mercury's spatial filtering — sending messages only to nearby objects:

1. Open the **SpatialFilteringPractice** scene (provided)
2. You'll see a **Sender** at the center and **3 Receivers** at different distances:
   - **ReceiverClose** at (2, 0, 0) — 2 meters away
   - **ReceiverMid** at (5, 0, 0) — 5 meters away
   - **ReceiverFar** at (10, 0, 0) — 10 meters away
3. The routing tables are already wired in this scene — all three Receivers are registered with Sender
4. Open `SpatialPracticeSender.cs` — it has a `radius` field set to **4 meters**
5. In the `Update()` method, add **one line** of Mercury code to send `"ping"` only to objects within the radius:

```csharp
relay.Send("ping").ToAll().Within(radius).Execute();
```

6. Enter Play Mode — you should see:
   - **ReceiverClose** logs `"Received: ping"` (2m < 4m radius)
   - **ReceiverMid** does NOT log (5m > 4m radius)
   - **ReceiverFar** does NOT log (10m > 4m radius)
7. Try changing `radius` to **6** in the Inspector and re-running — now ReceiverMid should also receive

> **Note:** `Within()` only filters among nodes that are already in the routing table. Nodes not registered in the routing table are never reachable regardless of distance.

**If both exercises work, you're ready for the study tasks!**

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
