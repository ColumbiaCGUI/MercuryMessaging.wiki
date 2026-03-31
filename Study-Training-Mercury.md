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

> **Always initialize and guard your relay reference:**
> ```csharp
> private MmRelayNode relay;
> void Start() { relay = GetComponent<MmRelayNode>(); }
> void Update() { if (relay == null) return; /* ... */ }
> ```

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

### Auto-Cascade Behavior

Messages sent DOWN (`BroadcastValue`, `.ToDescendants()`) **automatically cascade** through intermediate relay nodes — no forwarding code needed. However, intermediate nodes **do receive** these cascading messages in their `ReceivedMessage` handler. The cascade continues AND your handler fires.

This means if a parent sends a command DOWN, your middle-level node will see that command in `ReceivedMessage` even though it was not the intended target. **Filter these out** so you don't accidentally forward them back UP.

Messages sent UP (`NotifyValue`) go **one hop up only** (all direct parents, not grandparents). If you need to reach a grandparent, each node in the chain calls `NotifyValue` — the middle node receives the message in `ReceivedMessage` and re-notifies:

```
Grandparent    ← receives "[Station-A] Alert from Sensor1"
    ↑ NotifyValue
MiddleNode     ← ReceivedMessage fires, prefixes, calls NotifyValue
    ↑ NotifyValue
Leaf           ← sends "Alert from Sensor1"
```

This is the exact pattern used in hierarchical aggregation tasks (e.g., sensor → subsystem alerter → dashboard).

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
- `BroadcastValue()` goes **DOWN** (cascades through all descendants)
- `NotifyValue()` goes **UP** (one hop to direct parents only — does not cascade further)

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

Complete ALL steps hands-on before starting the study tasks. All 3 steps are in `SpatialPracticeSender.cs`.

### Practice A: Routing, Spatial Filtering, and Message Handling (8 min)

1. Open the **Training_Mercury_Starter** scene (provided)
2. You'll see a **Sender** at the center and **3 Receivers** at different distances — each has an `MmRelayNode` component
3. Open `SpatialPracticeSender.cs` on the **Sender** GameObject — it has 3 steps to fill in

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

> Routing tables are separate from the Transform hierarchy — you must wire them explicitly. `MmAddToRoutingTable` registers the child with the parent, and `AddParent` registers the parent with the child. You'll use this in every task.

**Step 2 (Update):** Send `"ping"` only to descendants within the configured radius:

```csharp
relay.Send("ping").ToDescendants().Within(radius).Execute();
```

> This combines the fluent API (`relay.Send(...).ToDescendants().Within(radius).Execute()`) with spatial filtering. In the study tasks, you'll use `Within()` with multiple distance thresholds.

**Step 3:** Override `ReceivedMessage` to catch incoming messages. Must be `protected override`:

```csharp
protected override void ReceivedMessage(MmMessageString msg)
{
    Debug.Log($"[{gameObject.name}] Received: {msg.value}");
}
```

> The handler signature must match the message type: `MmMessageString` → `void(MmMessageString)`. In the study tasks, handlers typically forward to a parent component found via `GetComponentInParent<T>()` or via `relay.NotifyValue(...)`.

4. Enter Play Mode:
   - **ReceiverClose** (2m) logs `"Received: ping"` (within 4m radius)
   - **ReceiverMid** (5m) does NOT log (outside 4m radius)
   - **ReceiverFar** (10m) does NOT log
5. Try changing `radius` to **6** in the Inspector — now ReceiverMid should also receive

### Also know: Sending Messages UP (NotifyValue)

In the study tasks, you'll need to send messages UP to parent nodes using `NotifyValue`:

```csharp
relay.NotifyValue("status OK");   // sends "status OK" UP to parent relay nodes
```

`NotifyValue` goes one hop up only (direct parents, not grandparents). If you need to reach a grandparent, each node in the chain calls `NotifyValue` — the middle node receives the message in `ReceivedMessage` and re-notifies. You'll use this in tasks that involve hierarchical aggregation.

### Also know: Receiving and Forwarding Messages

In the study tasks, you'll need to receive messages from below and forward them up with a label prefix:

```csharp
protected override void ReceivedMessage(MmMessageString msg)
{
    if (relay == null) return;
    relay.NotifyValue($"[{label}] {msg.value}");
}
```

This is the core pattern for hierarchical aggregation — your middle-level node receives sensor alerts, prefixes them with a subsystem name, and forwards them to the dashboard. See the reference card for the full comparison table.

**If all steps work, you're ready for the study tasks!**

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
