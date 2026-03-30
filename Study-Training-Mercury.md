# Mercury Messaging — Study Training

> **Quick Reference** — The 4 things you need for every task:
>
> | Pattern | Code |
> |---------|------|
> | Wire routing (code) | `relay.MmAddToRoutingTable(child, MmLevelFilter.Child);` + `child.AddParent(relay);` |
> | Wire routing (Inspector) | MmRelayNode Inspector → Routing Table → **+** → drag child → set Level to `Child` |
> | Send DOWN | `relay.BroadcastValue("hello")` or `relay.Send("msg").ToDescendants().Within(5f).Execute()` |
> | Send UP | `relay.NotifyValue("status")` |
> | Receive messages | `protected override void ReceivedMessage(MmMessageString msg) { msg.value ... }` |

---

## Hands-On Exercise (fill in `SpatialPracticeSender.cs`)

Open the **Training_Mercury_Starter** scene. You'll see a **Sender** and **3 Receivers** at different distances. The routing tables are **NOT wired** — you will wire them.

Open `SpatialPracticeSender.cs` on the Sender — it has **4 steps** to complete:

### Step 1: Wire the Routing Table

The 3 Receivers have `MmRelayNode` but are NOT connected to Sender. Mercury routing is **separate** from the Unity hierarchy — you must wire it explicitly.

**Option A — Code:** Find all child relays with `GetComponentsInChildren<MmRelayNode>()`, skip self, and wire each:
```csharp
relay.MmAddToRoutingTable(cr, MmLevelFilter.Child);  // parent registers child
cr.AddParent(relay);                                   // child registers parent
```

**Option B — Inspector:** Select Sender → MmRelayNode → Routing Table → click **+** → drag a Receiver → set Level to `Child`. Repeat for each.

> **Both directions are required.** The parent must know about the child AND the child must know about the parent. Missing either = no message flow.

### Step 2: Send Spatial Messages DOWN

Send `"ping"` to all descendants within the configured radius (1 line):
```csharp
relay.Send("ping").ToDescendants().Within(radius).Execute();
```

### Step 3: Send DOWN and UP (one-liners)

```csharp
relay.BroadcastValue("ping");     // sends DOWN to all children
relay.NotifyValue("sent");        // sends UP to parent
```

### Step 4: Override ReceivedMessage

Catch incoming messages from the routing hierarchy:
```csharp
protected override void ReceivedMessage(MmMessageString msg)
{
    Debug.Log("Received: " + msg.value);
}
```

### Verify

Enter Play Mode — **ReceiverClose** (2m) should log `"Received: ping"`, while **ReceiverMid** (5m) and **ReceiverFar** (10m) should NOT (outside 4m radius). Try changing `radius` to **6** — now ReceiverMid should also log.

---

## Reference Sections

Use these sections to look up patterns during the exercise or tasks. You don't need to read them all upfront.

### 1. Routing Tables

Every GameObject that sends or receives messages needs an **MmRelayNode**. The Transform hierarchy does **NOT** create routing — you must wire routing tables explicitly.

**Three equivalent approaches:**

| Approach | When to use |
|----------|-------------|
| Inspector wiring | Visual, good for a few connections |
| Code (individual) | Explicit, one connection at a time |
| Code (bulk loop) | Scales to any number of targets |

**Bulk wiring (most common in tasks):**
```csharp
var childRelays = GetComponentsInChildren<MmRelayNode>();
foreach (var cr in childRelays)
{
    if (cr == relay) continue; // skip self
    relay.MmAddToRoutingTable(cr, MmLevelFilter.Child);
    cr.AddParent(relay);
}
```

**Routing diagram:**
```
Parent [MmRelayNode]         ← can send DOWN to children
├── ChildA [MmRelayNode]     ← receives from Parent, can send UP
├── ChildB [MmRelayNode]
└── ChildC [MmRelayNode]
```

### 2. Sending Messages

**Tier 1 — Simple one-liners** (execute immediately):

| Direction | Code | Used in... |
|-----------|------|------------|
| DOWN | `relay.BroadcastValue("hello")` | T1, T3 |
| DOWN | `relay.BroadcastValue(42)` | — |
| UP | `relay.NotifyValue("status")` | T1, T2, T3 |
| UP | `relay.NotifyComplete()` | — |

**Tier 2 — Fluent chain** (end with `.Execute()`):

| Direction | Code | Used in... |
|-----------|------|------------|
| DOWN + spatial | `relay.Send("alert").ToDescendants().Within(5f).Execute()` | T1 |
| DOWN only | `relay.Send("cmd").ToChildren().Execute()` | — |
| UP | `relay.Send("status").ToParents().Execute()` | — |

> **Memory aid:** `Broadcast` = DOWN (radio tower). `Notify` = UP (notify supervisor).

> **`Within(radius)`** measures distance from THIS relay node's position to each receiver. Only receivers within the radius get the message.

### 3. Receiving Messages

Your script must extend `MmBaseResponder` (not `MonoBehaviour`) and import:
```csharp
using MercuryMessaging;
```

Override `ReceivedMessage` with the correct message type:

```csharp
public class MyResponder : MmBaseResponder
{
    protected override void ReceivedMessage(MmMessageString msg)
    {
        string val = msg.value;  // lowercase .value
    }

    protected override void ReceivedMessage(MmMessageFloat msg)
    {
        float val = msg.value;
    }
}
```

**Rules:**
- Must be `protected override` (not `public`, not a new method)
- Message types are concrete: `MmMessageFloat`, `MmMessageString`, `MmMessageInt`, `MmMessageBool`
- Value is always lowercase: `.value`

### 4. Auto-Cascade Behavior (Important for T2)

Messages sent DOWN (`BroadcastValue`, `.ToDescendants()`) **cascade automatically** through intermediate relay nodes — no forwarding code needed. For example, if the dashboard sends `"DIAGNOSTIC"` down, it passes through your SubsystemAlerter and reaches the sensors automatically.

**The catch:** Your intermediate node's `ReceivedMessage` handler **ALSO fires** for these cascading messages. If you forward them back UP with `NotifyValue`, you create duplicates on the dashboard. **Solution:** check the message value and `return` early for commands you don't want to echo (e.g., `if (msg.value == "DIAGNOSTIC") return;`).

Messages sent UP (`NotifyValue`) go **one level only** (direct parent).

### 5. Receive + Forward Pattern (T2 and T3)

```csharp
protected override void ReceivedMessage(MmMessageString msg)
{
    if (relay == null) return;
    if (msg.value == "DIAGNOSTIC") return;     // don't echo commands back up
    relay.NotifyValue($"[{label}] {msg.value}"); // prefix and forward UP
}
```

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Generic types (`MmMessage<float>`) | Use `MmMessageFloat` (concrete) |
| Uppercase `.Value` | Use lowercase `.value` |
| `Within()` not working | Wire routing tables first — `Within()` only filters already-routed nodes |
| `ReceivedMessage` not called | Must be `protected override`, not `public void` |
| Wrong direction | `BroadcastValue` = DOWN, `NotifyValue` = UP |
| Messages not arriving | Check routing table is wired (both directions) |

---

## Validating Your Work

Each task has a **Validate** button (lower-right of Game View). Press it after implementing to run automated tests. Check Console for detailed PASS/FAIL feedback.
