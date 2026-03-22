# Unity Events & Direct References — Reference Card

## Setup

Scripts extend **MonoBehaviour**. Communication requires explicit **references** between components, wired in the Inspector.

---

## Declaring References

```csharp
[SerializeField] private TargetType fieldName;
```

### Examples

```csharp
[SerializeField] private StatusDisplay display;
[SerializeField] private Transform targetTransform;
[SerializeField] private Renderer indicatorRenderer;
[SerializeField] private CentralDashboard dashboard;
```

> `[SerializeField]` makes the field visible in the Inspector. `private` keeps it hidden from other scripts.

---

## Inspector Wiring

1. Select the GameObject with your script
2. Find the script component in the Inspector
3. Drag the target GameObject from the Hierarchy into the empty slot
4. Unity auto-finds the matching component type

**Each reference must be dragged individually.** If you have 4 fields, you make 4 drag-and-drop assignments.

---

## Calling Methods

```csharp
// Simple method call
display.ShowMessage("Alert!");

// Null-safe call (recommended)
if (display != null)
    display.ShowMessage("Alert!");

// Multiple targets — call each one
if (display1 != null) display1.ShowMessage(msg);
if (display2 != null) display2.ShowMessage(msg);
if (display3 != null) display3.ShowMessage(msg);
if (display4 != null) display4.ShowMessage(msg);
```

---

## Distance Checking

```csharp
float dist = Vector3.Distance(
    transform.position,        // this object's world position
    target.transform.position  // target's world position
);

if (dist <= 1f)
    // very close
else if (dist <= 2f)
    // nearby
else
    // far away
```

> `Vector3.Distance` returns distance in **meters** (world-space units).

---

## UnityEvent Pattern

For Inspector-configurable callbacks:

### Declaration

```csharp
using UnityEngine.Events;

public class AlertSource : MonoBehaviour
{
    public UnityEvent<string, int> OnAlertGenerated;

    void RaiseAlert()
    {
        OnAlertGenerated?.Invoke("Temperature high", 3);
    }
}
```

### Wiring

1. In Inspector, find the UnityEvent field
2. Click **+** to add a listener
3. Drag the target GameObject into the object slot
4. Select the target component and method from the dropdown

---

## Multiple Sources to One Target

When 4 subsystems all report to 1 dashboard:

```csharp
// On EACH of the 4 source objects:
public class SubsystemReporter : MonoBehaviour
{
    [SerializeField] private CentralDashboard dashboard;

    public void Report(string message)
    {
        if (dashboard != null)
            dashboard.AddAlert(message);
    }
}
```

All 4 drag the **same** dashboard into their `dashboard` slot.

---

## Common Patterns

### One-to-Many (1 sender → N receivers)

```csharp
// Declare N references
[SerializeField] private Receiver recv1;
[SerializeField] private Receiver recv2;
[SerializeField] private Receiver recv3;

// Call each one
void SendToAll(string msg)
{
    if (recv1 != null) recv1.HandleMessage(msg);
    if (recv2 != null) recv2.HandleMessage(msg);
    if (recv3 != null) recv3.HandleMessage(msg);
}
```

### Many-to-One (N senders → 1 receiver)

```csharp
// Each sender holds a reference to the SAME target
[SerializeField] private Dashboard dashboard;

void SendAlert(string msg)
{
    if (dashboard != null) dashboard.AddAlert(msg);
}
```

### Proximity Check in Update

```csharp
void Update()
{
    float dist = Vector3.Distance(
        workerTransform.position,
        indicator.transform.position
    );

    if (dist <= threshold)
        indicator.Activate();
    else
        indicator.Deactivate();
}
```

---

## Pitfall Warnings

1. **Null references** — If a `[SerializeField]` slot is empty in the Inspector, the field is `null` at runtime. You'll get `NullReferenceException`. Always check Inspector slots.

2. **Forgetting `[SerializeField]`** — Without it, private fields don't appear in the Inspector and can't be assigned. The code compiles fine but the reference stays null.

3. **Code compiles but nothing happens** — Most likely an unwired reference. Check every `[SerializeField]` slot in the Inspector.

4. **Wrong component type** — If you drag a GameObject that doesn't have the expected component, the slot stays empty with no error. Verify the target has the correct script attached.

5. **Adding references after writing code** — When you add a new `[SerializeField]` to an existing script, you must go back to the Inspector and drag the reference. Code compilation does NOT wire references.
