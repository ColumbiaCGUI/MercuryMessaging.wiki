# Unity Events & Direct References — Study Training Tutorial

This tutorial teaches the Unity patterns needed for the study tasks: declaring references, wiring them in the Inspector, and calling methods directly. Work through each section in order.

---

## 1. Adding Scripts to GameObjects

In Unity, behavior is added by attaching **MonoBehaviour** scripts to GameObjects.

**Steps:**
1. Select a GameObject in the Hierarchy panel
2. In the Inspector, click **Add Component**
3. Search for your script name and add it

When a script needs to communicate with another component, it needs a **reference** to that component — you must tell it exactly which object to talk to.

---

## 2. Declaring References with [SerializeField]

To reference another component from your script, declare a `[SerializeField]` private field:

```csharp
using UnityEngine;

public class MyController : MonoBehaviour
{
    [SerializeField] private Light targetLight;
    [SerializeField] private AudioSource audioSource;
}
```

**Why `[SerializeField] private`?**
- `[SerializeField]` makes the field visible in the Inspector so you can assign it
- `private` keeps the field hidden from other scripts (good practice)
- You could also use `public`, but `[SerializeField] private` is preferred

**What types can you reference?**
- Any `MonoBehaviour` script (your own scripts)
- Unity built-in components (`Transform`, `Renderer`, `Light`, etc.)
- `GameObject` itself

---

## 3. Wiring References in the Inspector

After declaring a `[SerializeField]` field, you must **assign it** in the Inspector:

**Steps:**
1. Select the GameObject that has your script
2. In the Inspector, find your script component
3. You'll see empty slots for each `[SerializeField]` field
4. **Drag and drop** the target GameObject (or component) from the Hierarchy panel into the slot
5. Unity automatically finds the correct component type on that GameObject

```
Inspector for "MyController":
┌──────────────────────────────────────┐
│ My Controller (Script)               │
│                                      │
│ Target Light:  [ PointLight     ▼ ]  │  ← drag from Hierarchy
│ Audio Source:  [ BackgroundSFX  ▼ ]  │  ← drag from Hierarchy
└──────────────────────────────────────┘
```

> **Critical:** If you forget to drag a reference, the field will be `null` at runtime and your code will throw a `NullReferenceException`. Always check the Inspector after writing your code.

---

## 4. Calling Methods on Referenced Components

Once a reference is wired, call methods directly:

```csharp
public class AlertController : MonoBehaviour
{
    [SerializeField] private StatusDisplay display;

    public void SendAlert(string message)
    {
        if (display != null)
            display.ShowMessage(message);
    }
}
```

### Calling Multiple Components

When you need to communicate with multiple objects, declare one field per target:

```csharp
public class BroadcastController : MonoBehaviour
{
    [SerializeField] private StatusDisplay display1;
    [SerializeField] private StatusDisplay display2;
    [SerializeField] private StatusDisplay display3;
    [SerializeField] private StatusDisplay display4;

    public void SendToAll(string message)
    {
        if (display1 != null) display1.ShowMessage(message);
        if (display2 != null) display2.ShowMessage(message);
        if (display3 != null) display3.ShowMessage(message);
        if (display4 != null) display4.ShowMessage(message);
    }
}
```

Each `[SerializeField]` field must be separately dragged in the Inspector.

---

## 5. Measuring Distance with Vector3.Distance

To check how far apart two objects are, use `Vector3.Distance()`:

```csharp
float distance = Vector3.Distance(
    objectA.transform.position,
    objectB.transform.position
);
```

### Using Distance for Proximity Checks

```csharp
public class ProximityChecker : MonoBehaviour
{
    [SerializeField] private Transform target;
    [SerializeField] private Renderer indicator;

    void Update()
    {
        float dist = Vector3.Distance(
            transform.position,
            target.position
        );

        if (dist <= 1f)
            indicator.material.color = Color.red;      // very close
        else if (dist <= 2f)
            indicator.material.color = Color.yellow;   // nearby
        else
            indicator.material.color = Color.green;    // far away
    }
}
```

> **Note:** `Vector3.Distance` uses world-space positions. Make sure you're comparing `transform.position` (world), not `transform.localPosition` (relative to parent).

---

## 6. Common Pitfalls

### Pitfall 1: Null reference from unwired field
```
NullReferenceException: Object reference not set to an instance of an object
```
**Cause:** You declared `[SerializeField]` but forgot to drag a reference in the Inspector.
**Fix:** Select the GameObject, find the empty slot in the Inspector, drag the target into it.

### Pitfall 2: Forgetting [SerializeField]
```csharp
// WRONG — field won't appear in Inspector:
private Light targetLight;

// CORRECT — field appears in Inspector:
[SerializeField] private Light targetLight;
```
Without `[SerializeField]`, private fields are invisible in the Inspector and you can't assign them.

### Pitfall 3: Code compiles but nothing happens
If your code compiles but nothing happens at runtime, check:
1. Is the reference wired in the Inspector? (not null)
2. Is the target GameObject active in the scene?
3. Is the script component enabled? (checkbox checked)

### Pitfall 4: Wrong component type in the slot
If you drag a GameObject into a field that expects a specific component type (e.g., `StatusDisplay`), Unity automatically finds that component on the GameObject. If the component doesn't exist, the slot stays empty — no error message.

### Pitfall 5: Multiple sources referencing one target
When 4 objects all need to send data to 1 dashboard, each of the 4 objects needs its own `[SerializeField]` reference pointing to the SAME dashboard:
```csharp
// On each of the 4 source objects:
[SerializeField] private CentralDashboard dashboard;
// All 4 drag the SAME dashboard GameObject into this slot
```

---

## 7. Practice Exercise

Try this before starting the study tasks:

1. Create two GameObjects: **Sender** and **Receiver**
2. Create a script `PracticeDisplay.cs` and add it to **Receiver**:

```csharp
using UnityEngine;

public class PracticeDisplay : MonoBehaviour
{
    public void ShowMessage(string text)
    {
        Debug.Log("Display received: " + text);
    }
}
```

3. Create a script `PracticeTrigger.cs` and add it to **Sender**:

```csharp
using UnityEngine;

public class PracticeTrigger : MonoBehaviour
{
    [SerializeField] private PracticeDisplay display;

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space))
        {
            if (display != null)
                display.ShowMessage("Hello from Sender!");
        }
    }
}
```

4. Select **Sender** in the Hierarchy
5. In the Inspector, find the **Practice Trigger** component
6. Drag **Receiver** from the Hierarchy into the "Display" slot
7. Enter Play Mode and press Space — you should see "Display received: Hello from Sender!" in the Console

**If it works, you're ready for the study tasks!**

---

## Quick Recap

| Concept | Example |
|---------|---------|
| Declare a reference | `[SerializeField] private MyComponent target;` |
| Wire in Inspector | Drag target GameObject into the slot |
| Call a method | `target.DoSomething(value);` |
| Null safety | `if (target != null) target.DoSomething(value);` |
| Check distance | `Vector3.Distance(transform.position, target.position)` |
| Multiple targets | One `[SerializeField]` per target, each dragged separately |
