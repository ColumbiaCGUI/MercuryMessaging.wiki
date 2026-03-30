# Unity Events & Direct References — Study Training Tutorial

This tutorial teaches the Unity patterns needed for the study tasks: finding components dynamically at runtime, subscribing to C# events and UnityEvents, and calling methods directly. Work through each section in order.

---

## 1. Adding Scripts to GameObjects

In Unity, behavior is added by attaching **MonoBehaviour** scripts to GameObjects.

**Steps:**
1. Select a GameObject in the Hierarchy panel
2. In the Inspector, click **Add Component**
3. Search for your script name and add it

When a script needs to communicate with other components, it needs **references** to those components. You can find them in two ways:

1. **Dynamic discovery in code** — `GetComponentsInChildren<T>()` finds all matching components automatically. Scales to any count.
2. **Inspector wiring** — `[SerializeField] private T target;` and drag the reference in the Inspector. Works for any count but requires dragging each one.

Use whichever approach is fastest for you. The examples below focus on dynamic discovery since it scales well for the study tasks (8+ targets).

---

## 2. Finding Components Dynamically

Instead of dragging references into the Inspector one by one, you can ask Unity to find all components of a given type automatically at startup. This is the primary pattern used in the study tasks.

### GetComponentsInChildren\<T\>()

Finds **all** components of type `T` on this GameObject's children (and their children, recursively). Returns an array.

```csharp
void Start()
{
    // Find all StatusDisplay components on any child GameObject
    StatusDisplay[] displays = GetComponentsInChildren<StatusDisplay>();
}
```

**Important:** Call this once in `Start()` and store the result in a private field. Do not call it every frame — it is slow.

```csharp
public class AlertManager : MonoBehaviour
{
    private StatusDisplay[] displays;

    void Start()
    {
        // Cache the result once
        displays = GetComponentsInChildren<StatusDisplay>();
    }

    void Update()
    {
        // Use the cached array — fast!
        foreach (var d in displays)
            d.ShowStatus("OK");
    }
}
```

**Variant — search on a parent's children:**
If your script is a child in the hierarchy and you need to find siblings, search from the parent:

```csharp
displays = transform.parent.GetComponentsInChildren<StatusDisplay>();
```

**Variant — include inactive GameObjects:**
```csharp
displays = GetComponentsInChildren<StatusDisplay>(true);
```

### GetComponentInParent\<T\>()

Finds the **first** component of type `T` on this GameObject or any of its ancestors (parent, grandparent, etc.). Returns the component, or `null` if none is found.

```csharp
void Start()
{
    // Find a parent component somewhere above us in the hierarchy
    ParentController parent = GetComponentInParent<ParentController>();
}
```

```csharp
public class SubsystemController : MonoBehaviour
{
    private CentralDashboard_Events dashboard;

    void Start()
    {
        dashboard = GetComponentInParent<CentralDashboard_Events>();
    }

    public void ReportAlert(string message)
    {
        if (dashboard != null)
            dashboard.AddAlert(message);
    }
}
```

### Typical Start() Setup

Most study scripts follow this pattern in `Start()`:

```csharp
void Start()
{
    // 1. Find child components
    sensors = GetComponentsInChildren<SensorNode_Events>();

    // 2. Find parent component
    dashboard = GetComponentInParent<CentralDashboard_Events>();
}
```

> **Reminder:** You can also use `[SerializeField]` + Inspector dragging instead of `GetComponentsInChildren`. Both approaches work — use whichever is fastest for you.

---

## 3. C# Events (Action Delegates)

Infrastructure scripts in the study expose **C# events** that fire when something happens. You subscribe your handler to those events in `Start()`.

### What a C# event looks like (in infrastructure code)

```csharp
// This is already written in the infrastructure script — you don't write this:
public event System.Action<string> OnDataReady;
```

The `event` keyword means other scripts can subscribe (`+=`) and unsubscribe (`-=`) but cannot invoke the event directly.

### Subscribing to an event

```csharp
void Start()
{
    sensors = GetComponentsInChildren<ChildSensor>();

    // Subscribe your handler to each sensor's event
    foreach (var sensor in sensors)
        sensor.OnDataReady += HandleData;
}
```

### Writing the handler

The handler must match the event's signature. If the event is `Action<string>`, your handler takes one `string` parameter:

```csharp
private void HandleData(string message)
{
    // This runs every time any sensor fires OnDataReady
    Debug.Log("Received from sensor: " + message);
}
```

### Complete example

```csharp
public class SubsystemController : MonoBehaviour
{
    private ChildSensor[] sensors;
    private ParentLogger logger;

    void Start()
    {
        sensors = GetComponentsInChildren<ChildSensor>();
        logger = GetComponentInParent<ParentLogger>();

        foreach (var sensor in sensors)
            sensor.OnDataReady += HandleData;
    }

    private void HandleData(string message)
    {
        if (logger != null)
            logger.AddEntry("[Zone-A] " + message);
    }
}
```

**Sequence of events:**
1. A sensor detects an alert and fires `OnDataReady`
2. Your `HandleData` method is called automatically
3. You forward the message to the logger

---

## 4. UnityEvents

Some infrastructure scripts use **UnityEvent** instead of a C# event. The syntax for subscribing is slightly different.

### What a UnityEvent looks like (in infrastructure code)

```csharp
// Already written in the infrastructure script:
public UnityEvent<string> OnBroadcast;
```

### Subscribing in code with AddListener

```csharp
void Start()
{
    var broadcaster = GetComponentInParent<SystemBroadcaster>();
    if (broadcaster != null)
        broadcaster.OnBroadcast.AddListener(OnBroadcastReceived);
}
```

### Writing the handler

Same idea — your method must accept the right parameter type:

```csharp
private void OnBroadcastReceived(string command)
{
    Debug.Log("Broadcast received: " + command);
}
```

### C# event vs UnityEvent — quick comparison

| | C# event (`event Action<T>`) | UnityEvent (`UnityEvent<T>`) |
|---|---|---|
| Subscribe in code | `source.OnX += MyHandler;` | `source.OnX.AddListener(MyHandler);` |
| Unsubscribe | `source.OnX -= MyHandler;` | `source.OnX.RemoveListener(MyHandler);` |
| Can wire in Inspector | No | Yes (also supports code) |
| Invoke fires... | All subscribers | All subscribers |

Both patterns appear in the study tasks. The infrastructure script comments will tell you which type each field is declared as.

---

## 5. Calling Methods Directly

Once you have a reference (from `GetComponentsInChildren`, `GetComponentInParent`, or an event handler), call methods directly on it:

```csharp
// Single target
if (dashboard != null)
    dashboard.AddAlert("System OK");

// Multiple targets — loop through the array
foreach (var sensor in sensors)
{
    if (sensor != null)
        sensor.HandleDiagnostic("DIAGNOSTIC");
}
```

### Null checks

Always check for `null` before calling methods on a reference obtained from `GetComponent*`. If the component doesn't exist in the hierarchy, the method returns `null`:

```csharp
logger = GetComponentInParent<ParentLogger>();
if (logger != null)
    logger.AddEntry("Ready");
```

---

## 6. Measuring Distance with Vector3.Distance

To check how far apart two objects are, use `Vector3.Distance()`:

```csharp
float distance = Vector3.Distance(
    transform.position,       // this object's world position
    target.transform.position // target's world position
);
```

### Using distance to filter which objects to notify

```csharp
void Update()
{
    foreach (var station in stations)
    {
        float dist = Vector3.Distance(
            transform.position,
            station.transform.position
        );

        if (dist <= range)
            station.Activate("boost");
        else
            station.Activate("idle");
    }
}
```

> **Note:** `Vector3.Distance` uses world-space positions. Use `transform.position` (world), not `transform.localPosition` (relative to parent).

---

## 7. Common Pitfalls

### Pitfall 1: Forgetting to subscribe to events

If you find the component but don't subscribe, your handler is never called:

```csharp
// WRONG — found sensors but never subscribed:
void Start()
{
    sensors = GetComponentsInChildren<ChildSensor>();
    // missing: foreach (var s in sensors) s.OnDataReady += HandleData;
}

// CORRECT:
void Start()
{
    sensors = GetComponentsInChildren<ChildSensor>();
    foreach (var s in sensors)
        s.OnDataReady += HandleData;
}
```

### Pitfall 2: GetComponentsInChildren returns empty array

`GetComponentsInChildren<T>()` searches the children of the GameObject this script is on. If the target components live under a *sibling* or *parent* rather than a child, the result is empty. Fix: search from the parent.

```csharp
// If your script is at the same level as the targets, go up first:
items = transform.parent.GetComponentsInChildren<MyComponent>();
```

### Pitfall 3: Calling GetComponentsInChildren every frame

This is a relatively expensive search. Call it once in `Start()` and cache the result:

```csharp
// WRONG — searches every frame:
void Update()
{
    var displays = GetComponentsInChildren<StatusDisplay>();
    // ...
}

// CORRECT — search once, cache it:
private StatusDisplay[] displays;
void Start()  { displays = GetComponentsInChildren<StatusDisplay>(); }
void Update() { /* use displays[] */ }
```

### Pitfall 4: GetComponentInParent returns null

If `GetComponentInParent<T>()` returns `null`, the component of that type does not exist on this GameObject or any of its ancestors. Check the scene hierarchy to confirm the parent has the expected script attached.

### Pitfall 5: Confusing C# event syntax with UnityEvent syntax

```csharp
// C# event — use +=
source.OnDataReady += HandleData;

// UnityEvent — use .AddListener()
broadcaster.OnBroadcast.AddListener(OnBroadcastReceived);
```

Using `+=` on a UnityEvent (or `AddListener` on a C# event) causes a compile error. Check the infrastructure script to see which type the field is declared as.

### Pitfall 6: Handler signature mismatch

Your handler method must accept the same parameter types as the event. If the event is `Action<string>`, your handler must be `void MyHandler(string x)` — not `void MyHandler()` or `void MyHandler(int x)`.

---

## 8. Practice Exercise

Complete ALL steps hands-on before starting the study tasks. All 4 steps are in `ProximityPracticeSender.cs`.

### Practice A: Dynamic Discovery, Proximity, and Event Subscription (8 min)

1. Open the **Training_Events_Starter** scene (provided)
2. You'll see a **Sender** at the center and **3 Receivers** at different distances — each has a `ProximityPracticeReceiver` component
3. Open `ProximityPracticeSender.cs` on the **Sender** GameObject — it has 4 steps to fill in

**Step 1 (Start):** Find receivers dynamically — add one line:

```csharp
receivers = GetComponentsInChildren<ProximityPracticeReceiver>();
```

> `GetComponentsInChildren<T>()` finds all components of type T on children (recursively). Call once in `Start()` and cache the result. You'll use this in every task.

**Step 2 (Update):** Write a `foreach` loop that calls `receiver.OnPing("ping")` only for receivers within range:

```csharp
foreach (var receiver in receivers)
{
    float dist = Vector3.Distance(
        transform.position,
        receiver.transform.position
    );
    if (dist <= radius)
        receiver.OnPing("ping");
}
```

> This combines distance checking (`Vector3.Distance`) with a direct method call (`receiver.OnPing`). In the study tasks, you'll use `if/else if` chains with multiple distance thresholds.

**Step 3 (Start, after Step 1):** Subscribe to each receiver's C# event. Each `ProximityPracticeReceiver` has `public event Action<string> OnPinged` — subscribe with `+=`:

```csharp
foreach (var receiver in receivers)
    receiver.OnPinged += HandlePinged;
```

> `+=` tells C# to call your handler every time `OnPinged` fires. In the study tasks, you'll subscribe to events from infrastructure components like sensors and drones.

**Step 4:** Add the handler method to your class:

```csharp
private void HandlePinged(string message)
{
    Debug.Log("Event received: " + message);
}
```

> The handler signature must match the event: `Action<string>` → `void(string)`. In the study tasks, handlers typically forward to a parent component found via `GetComponentInParent<T>()`.

4. Enter Play Mode:
   - **ReceiverClose** (2m) logs `"Received: ping"` AND your event handler fires
   - **ReceiverMid** (5m) does NOT log (outside 4m radius)
   - **ReceiverFar** (10m) does NOT log
5. Try changing `radius` to **6** in the Inspector — now ReceiverMid should also receive and trigger your event handler

### Also know: Finding a Parent Component

In the study tasks, you'll need to find components on ancestor GameObjects (dashboards, displays):

```csharp
T target = GetComponentInParent<T>();
```

This searches upward (parent, grandparent, etc.) and returns the first match, or `null`. Always null-check before calling methods on it. You'll use this in the study tasks to find dashboards and displays.

### Also know: UnityEvent Subscription

Some infrastructure scripts use `UnityEvent` instead of C# events. The syntax is different — use `.AddListener()` instead of `+=`:

```csharp
var broadcaster = GetComponentInParent<SystemBroadcaster>();
if (broadcaster != null)
    broadcaster.OnBroadcast.AddListener(HandleBroadcast);
```

You'll use this when subscribing to broadcast events from infrastructure components. See Section 4 above and the reference card for the comparison table.

### Also know: Preventing Duplicate Subscriptions

If you subscribe to an event inside a method that may be called multiple times (e.g., a button handler), unsubscribe first to prevent duplicates:

```csharp
source.OnEvent -= MyHandler;  // safe even if not subscribed
source.OnEvent += MyHandler;
```

You'll use this pattern when subscribing inside methods that may be called more than once.

**If all steps work, you're ready for the study tasks!**

---

## Validating Your Work

Each study task has a **Validate** button in the lower-right corner of the Game view. After you finish implementing, press it to run automated tests. The checker may briefly move scene objects to test different configurations — this is normal. Wait for the PASS/FAIL result to appear before proceeding. Check the Console for detailed feedback if validation fails.

---

## Quick Recap

| Concept | Example |
|---------|---------|
| Find all children of type T | `T[] items = GetComponentsInChildren<T>();` |
| Find from parent's subtree | `T[] items = transform.parent.GetComponentsInChildren<T>();` |
| Find parent of type T | `T target = GetComponentInParent<T>();` |
| Subscribe to C# event | `source.OnX += MyHandler;` |
| Subscribe to UnityEvent | `source.OnX.AddListener(MyHandler);` |
| Call a method on a reference | `target.DoSomething(value);` |
| Null safety | `if (target != null) target.DoSomething(value);` |
| Loop and call each | `foreach (var item in items) item.DoSomething(value);` |
| Check distance | `float d = Vector3.Distance(a.position, b.position);` |
| Cache in Start, use in Update | Declare field, assign in `Start()`, read in `Update()` |
