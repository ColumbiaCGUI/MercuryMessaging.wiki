# Mercury Messaging — Reference Card

## Setup

Every messaging node needs an **MmRelayNode** component. Responders extend **MmBaseResponder** (auto-adds MmRelayNode). Mercury uses its own **routing table** for message routing. Connections are registered via `MmAddToRoutingTable()` + `AddParent()`.

### Routing Table Registration (Required)

Child relay nodes must be registered with their parent's routing table:

Without this, messages will not flow between relay nodes.

---

## Tier 1: Auto-Execute Methods

No `.Execute()` needed — these fire immediately.

### Send DOWN (to children/descendants)

```csharp
relay.BroadcastValue(42);              // int
relay.BroadcastValue(3.14f);           // float
relay.BroadcastValue("hello");         // string
relay.BroadcastValue(true);            // bool
relay.BroadcastSetActive(true);        // SetActive
relay.BroadcastSwitch("NightMode");    // Switch (mode/state)
relay.BroadcastInitialize();           // Initialize
relay.BroadcastRefresh();              // Refresh
```

### Send UP (to parents/ancestors)

```csharp
relay.NotifyValue(42);                 // int
relay.NotifyValue("status");           // string
relay.NotifyValue(3.14f);              // float
relay.NotifyValue(true);               // bool
relay.NotifyComplete();                // Complete
```

---

## Tier 2: Fluent Chain (requires .Execute())

```csharp
relay.Send(value).ToDirection().Filter().Execute();
```

### Direction Methods

| Method | Target |
|--------|--------|
| `.ToChildren()` | Direct children |
| `.ToParents()` | Direct parents |
| `.ToDescendants()` | All descendants recursively |
| `.ToAncestors()` | All ancestors recursively |
| `.ToAll()` | Bidirectional (up + down) |
| `.ToSiblings()` | Same-level nodes |

### Spatial Filters

```csharp
.Within(float radius)                              // distance from relay node
.InCone(Vector3 direction, float angle, float range) // cone check
.InBounds(Bounds bounds)                           // axis-aligned box
```

### Other Filters

```csharp
.Active()              // only active GameObjects (default)
.IncludeInactive()     // include inactive GameObjects
.WithTag(MmTag.Tag0)   // match tag
.LocalOnly()           // local only (no network)
.NetworkOnly()         // network only
.OverNetwork()         // both local and network
```

---

## Receiving Messages

```csharp
public class MyResponder : MmBaseResponder
{
    // Typed message handlers
    protected override void ReceivedMessage(MmMessageFloat msg)
    {
        float val = msg.value;
    }
    protected override void ReceivedMessage(MmMessageString msg)
    {
        string val = msg.value;
    }

    // Standard method handlers
    public override void SetActive(bool active) { }
    public override void Initialize() { }
    protected override void Switch(string modeName) { }
    protected override void Complete(bool result) { }
}
```

---

## Message Types

| Type | Value Field | C# Type |
|------|-------------|---------|
| `MmMessageBool` | `.value` | `bool` |
| `MmMessageInt` | `.value` | `int` |
| `MmMessageFloat` | `.value` | `float` |
| `MmMessageString` | `.value` | `string` |
| `MmMessageVector3` | `.value` | `Vector3` |
| `MmMessageVector4` | `.value` | `Vector4` |
| `MmMessageQuaternion` | `.value` | `Quaternion` |
| `MmMessageGameObject` | `.value` | `GameObject` |

---

## Pitfall Warnings

1. **Concrete types only** — Use `MmMessageFloat`, NOT `MmMessage<float>`. Generics don't exist.

2. **Lowercase `.value`** — Always `msg.value`, never `msg.Value`.

3. **`Within()` measures from relay node** — Distance is calculated from the relay node calling `.Send()`, not from any other object.

4. **Direction matters** — `BroadcastValue` = DOWN, `NotifyValue` = UP. Wrong direction = message goes nowhere.

5. **`protected override` required** — ReceivedMessage handlers must be `protected override void ReceivedMessage(MmMessageXxx msg)`. Missing `override` means the handler is never called.
