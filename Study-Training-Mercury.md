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

#### Approach B: Code Wiring (individual)

```csharp
// In Start() or setup code:
MmRelayNode parentRelay = parentObj.GetComponent<MmRelayNode>();
MmRelayNode childRelay = childObj.GetComponent<MmRelayNode>();

// BOTH directions must be registered:
parentRelay.MmAddToRoutingTable(childRelay, MmLevelFilter.Child);
childRelay.AddParent(parentRelay);
```

> **Both directions are required.** The parent must know about the child (`MmAddToRoutingTable`) AND the child must know about the parent (`AddParent`). Missing either direction means messages cannot flow that way.

#### Approach C: Code Wiring (bulk with GetComponentsInChildren)

When you have many targets (8 indicators, 6 stations, etc.), use `GetComponentsInChildren` to find and wire them all in a loop:

```csharp
MmRelayNode relay = GetComponent<MmRelayNode>();

// Wire all sibling relays as children in one loop:
var childRelays = transform.parent.GetComponentsInChildren<MmRelayNode>();
foreach (var cr in childRelays)
{
    if (cr == relay) continue; // skip self
    relay.MmAddToRoutingTable(cr, MmLevelFilter.Child);
    cr.AddParent(relay);
}
```

This is the fastest approach when you have many targets — one loop handles any number of nodes.

> **All three approaches are equivalent.** Use whichever is fastest for you. Inspector wiring is visual, individual code wiring is explicit, and bulk code wiring scales to any number of targets.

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
// Send "alert" only to descendants within 5 meters of THIS relay node
relay.Send("alert").ToDescendants().Within(5f).Execute();

// Send "warning" only to descendants within 10 meters
relay.Send("warning").ToDescendants().Within(10f).Execute();
```

> **Why `.ToDescendants()` instead of `.ToAll()`?** `.ToAll()` sends bidirectionally (up AND down). When combining with `Within()`, use `.ToDescendants()` to send DOWN only — otherwise spatial alerts may also propagate UP to parent nodes like dashboards.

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

### Auto-Cascade Behavior (Important for T2)

Messages sent DOWN (`BroadcastValue`, `.ToDescendants()`) **automatically cascade** through intermediate relay nodes — no forwarding code needed. However, intermediate nodes **do receive** these cascading messages in their `ReceivedMessage` handler. The cascade continues AND your handler fires.

This means if a parent sends a command DOWN, your middle-level node will see that command in `ReceivedMessage` even though it was not the intended target. **Filter these out** so you don't accidentally forward them back UP.

Messages sent UP (`NotifyValue`) go **one level only** (direct parent).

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
- `NotifyValue()` goes **UP** (one level to direct parent)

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

### Routing + Spatial Filtering Practice (3 min)

Practice wiring routing tables AND sending spatial messages:

1. Open the **Training_Mercury_Starter** scene (provided)
2. You'll see a **Sender** at the center and **3 Receivers** at different distances:
   - **ReceiverClose** at (2, 0, 0) — 2 meters away
   - **ReceiverMid** at (5, 0, 0) — 5 meters away
   - **ReceiverFar** at (10, 0, 0) — 10 meters away
3. The routing tables are **NOT wired** — you will wire them as Step 1
4. Open `SpatialPracticeSender.cs` — it has two steps to fill in:

**Step 1 (Start):** Wire the routing table. The 3 Receivers have `MmRelayNode` but are not connected to Sender. Use `GetComponentsInChildren` to find and wire them:

```csharp
var childRelays = GetComponentsInChildren<MmRelayNode>();
foreach (var cr in childRelays)
{
    if (cr == relay) continue; // skip self
    relay.MmAddToRoutingTable(cr, MmLevelFilter.Child);
    cr.AddParent(relay);
}
```

**Step 2 (Update):** Send `"ping"` only to descendants within the configured radius:

```csharp
relay.Send("ping").ToDescendants().Within(radius).Execute();
```

5. Enter Play Mode — you should see:
   - **ReceiverClose** logs `"Received: ping"` (2m < 4m radius)
   - **ReceiverMid** does NOT log (5m > 4m radius)
   - **ReceiverFar** does NOT log (10m > 4m radius)
6. Try changing `radius` to **6** in the Inspector and re-running — now ReceiverMid should also receive

> **Note:** `Within()` only filters among nodes that are already in the routing table. If you skip Step 1, no messages will be received regardless of distance.

### Practice B: Sending Messages UP (NotifyValue)

Tasks T2 and T3 require sending messages UP to parent nodes using `NotifyValue`.

The API is simple — just one line:
```csharp
relay.NotifyValue("status OK");   // sends "status OK" UP to parent relay nodes
```

`NotifyValue` is the complement of `BroadcastValue` — it sends UP instead of DOWN. You'll use this in T2 (forwarding sensor alerts to the dashboard) and T3 (sending status reports and ACKs up).

### Practice C: Receiving and Forwarding Messages (Read-Along)

Tasks T2 and T3 require **receiving** messages from below and **forwarding** them up with a label. Here's the complete pattern:

```csharp
public class MyForwarder : MmBaseResponder
{
    private MmRelayNode relay;
    public string label = "Station-A";

    public override void Start()
    {
        base.Start();
        relay = GetComponent<MmRelayNode>();
    }

    protected override void ReceivedMessage(MmMessageString msg)
    {
        if (relay == null) return;
        relay.NotifyValue($"[{label}] {msg.value}");
    }
}
```

**How it works:**
1. Messages arrive from child nodes through the routing table
2. `ReceivedMessage(MmMessageString msg)` catches them — must be `protected override`
3. The handler adds a prefix (`[Station-A]`) and forwards UP with `relay.NotifyValue(...)`
4. The parent node receives the prefixed message

**This is the core pattern for T2** — your SubsystemAlerter receives sensor alerts, prefixes them with the subsystem name, and forwards them to the dashboard. Study this pattern before starting the tasks.

**If you understand the spatial exercise (Practice A) and both patterns above, you're ready for the study tasks!**

---

## Validating Your Work

Each study task has a **Validate** button in the lower-right corner of the Game view. After you finish implementing, press it to run automated tests. The checker may briefly move scene objects to test different configurations — this is normal. Wait for the PASS/FAIL result to appear before proceeding. Check the Console for detailed feedback if validation fails.

---

## Quick Recap

| Concept | Example |
|---------|---------|
| Send down | `relay.BroadcastValue("hello")` |
| Send up | `relay.NotifyValue("status")` |
| Fluent chain | `relay.Send("msg").ToDescendants().Within(5f).Execute()` |
| Receive messages | `protected override void ReceivedMessage(MmMessageString msg)` |
| Access value | `msg.value` (lowercase) |
| Mode changes | `protected override void Switch(string modeName)` |
