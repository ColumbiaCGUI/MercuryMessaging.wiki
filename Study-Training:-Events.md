# Unity Events & Direct References — Study Training Tutorial

This tutorial teaches the Unity patterns needed for the study tasks: finding components dynamically at runtime, subscribing to C# events and UnityEvents, and calling methods directly. Work through each section in order.

---

## 1. Adding Scripts to GameObjects

In Unity, behavior is added by attaching **MonoBehaviour** scripts to GameObjects.

**Steps:**
1. Select a GameObject in the Hierarchy panel
2. In the Inspector, click **Add Component**
3. Search for your script name and add it

When a script needs to communicate with other components, it needs **references** to those components. In this study, you will find them at runtime using Unity's component search methods rather than wiring them individually in the Inspector.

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
    // Find the dashboard script somewhere above us in the hierarchy
    CentralDashboard dashboard = GetComponentInParent<CentralDashboard>();
}
```

```csharp
public class SubsystemController : MonoBehaviour
{
    private CentralDashboard dashboard;

    void Start()
    {
        dashboard = GetComponentInParent<CentralDashboard>();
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
    sensors = GetComponentsInChildren<SensorNode>();

    // 2. Find parent component
    dashboard = GetComponentInParent<CentralDashboard>();
}
```

> **Note on [SerializeField]:** You could also wire individual references using `[SerializeField] private SensorNode sensor1;` and dragging in the Inspector. But when you have many targets (4 sensors, 8 indicators, etc.), dynamic discovery with `GetComponentsInChildren` is more practical and scales automatically if objects are added or removed.

---

## 3. C# Events (Action Delegates)

Infrastructure scripts in the study expose **C# events** that fire when something happens. You subscribe your handler to those events in `Start()`.

### What a C# event looks like (in infrastructure code)

```csharp
// This is already written in the infrastructure script — you don't write this:
public event System.Action<string> OnSensorMessage;
```

The `event` keyword means other scripts can subscribe (`+=`) and unsubscribe (`-=`) but cannot invoke the event directly.

### Subscribing to an event

```csharp
void Start()
{
    sensors = GetComponentsInChildren<SensorNode_Events>();

    // Subscribe your handler to each sensor's event
    foreach (var sensor in sensors)
        sensor.OnSensorMessage += HandleSensorMessage;
}
```

### Writing the handler

The handler must match the event's signature. If the event is `Action<string>`, your handler takes one `string` parameter:

```csharp
private void HandleSensorMessage(string message)
{
    // This runs every time any sensor fires OnSensorMessage
    Debug.Log("Received from sensor: " + message);
}
```

### Complete example

```csharp
public class SubsystemController : MonoBehaviour
{
    private SensorNode_Events[] sensors;
    private CentralDashboard_Events dashboard;

    void Start()
    {
        sensors = GetComponentsInChildren<SensorNode_Events>();
        dashboard = GetComponentInParent<CentralDashboard_Events>();

        foreach (var sensor in sensors)
            sensor.OnSensorMessage += HandleSensorMessage;
    }

    private void HandleSensorMessage(string message)
    {
        if (dashboard != null)
            dashboard.AddAlert("[HVAC] " + message);
    }
}
```

**Sequence of events:**
1. A sensor detects an alert and fires `OnSensorMessage`
2. Your `HandleSensorMessage` method is called automatically
3. You forward the message to the dashboard

---

## 4. UnityEvents

Some infrastructure scripts use **UnityEvent** instead of a C# event. The syntax for subscribing is slightly different.

### What a UnityEvent looks like (in infrastructure code)

```csharp
// Already written in the infrastructure script:
public UnityEvent<string> OnDiagnosticBroadcast;
```

### Subscribing in code with AddListener

```csharp
void Start()
{
    var broadcaster = GetComponentInParent<DiagnosticBroadcaster>();
    if (broadcaster != null)
        broadcaster.OnDiagnosticBroadcast.AddListener(OnDiagnosticCheck);
}
```

### Writing the handler

Same idea — your method must accept the right parameter type:

```csharp
private void OnDiagnosticCheck(string command)
{
    Debug.Log("Diagnostic received: " + command);
}
```

### C# event vs UnityEvent — quick comparison

| | C# event (`event Action<T>`) | UnityEvent (`UnityEvent<T>`) |
|---|---|---|
| Subscribe in code | `source.OnX += MyHandler;` | `source.OnX.AddListener(MyHandler);` |
| Unsubscribe | `source.OnX -= MyHandler;` | `source.OnX.RemoveListener(MyHandler);` |
| Can wire in Inspector | No | Yes (also supports code) |
| Invoke fires... | All subscribers | All subscribers |

Both patterns appear in the study tasks. The infrastructure comments will tell you which one to use.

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
dashboard = GetComponentInParent<CentralDashboard_Events>();
if (dashboard != null)
    dashboard.AddAlert("Ready");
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
    foreach (var indicator in indicators)
    {
        float dist = Vector3.Distance(
            workerTransform.position,
            indicator.transform.position
        );

        if (dist <= 1f)        indicator.HandleAlert("danger");
        else if (dist <= 2f)   indicator.HandleAlert("warning");
        else if (dist <= 3.5f) indicator.HandleAlert("caution");
        else                   indicator.HandleAlert("clear");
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
    sensors = GetComponentsInChildren<SensorNode_Events>();
    // missing: foreach (var s in sensors) s.OnSensorMessage += HandleSensorMessage;
}

// CORRECT:
void Start()
{
    sensors = GetComponentsInChildren<SensorNode_Events>();
    foreach (var s in sensors)
        s.OnSensorMessage += HandleSensorMessage;
}
```

### Pitfall 2: GetComponentsInChildren returns empty array

`GetComponentsInChildren<T>()` searches the children of the GameObject this script is on. If the target components live under a *sibling* or *parent* rather than a child, the result is empty. Fix: search from the parent.

```csharp
// If your script is at the same level as the indicators, go up first:
indicators = transform.parent.GetComponentsInChildren<SafetyZoneIndicator_Events>();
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
source.OnSensorMessage += HandleSensorMessage;

// UnityEvent — use .AddListener()
broadcaster.OnDiagnosticBroadcast.AddListener(OnDiagnosticCheck);
```

Using `+=` on a UnityEvent (or `AddListener` on a C# event) causes a compile error. Check the infrastructure script to see which type the field is declared as.

### Pitfall 6: Handler signature mismatch

Your handler method must accept the same parameter types as the event. If the event is `Action<string>`, your handler must be `void MyHandler(string x)` — not `void MyHandler()` or `void MyHandler(int x)`.

---

## 8. Practice Exercise

Try this before starting the study tasks.

### Part A: Dynamic Discovery (3 min)

1. Open the **DynamicDiscoveryPractice** scene (provided)
2. You'll see a **Controller** GameObject with children **Display1**, **Display2**, **Display3** — each has a `PracticeDisplay` component
3. Open `PracticeController.cs` on the **Controller** GameObject. It has an empty `Start()` and an empty `SendToAll()` method
4. In `Start()`, find all `PracticeDisplay` components using `GetComponentsInChildren`:

```csharp
private PracticeDisplay[] displays;

void Start()
{
    displays = GetComponentsInChildren<PracticeDisplay>();
    Debug.Log("Found " + displays.Length + " displays");
}
```

5. In `SendToAll()`, loop through and call `d.ShowMessage("Hello!")` on each
6. Enter Play Mode — press **Space** to call `SendToAll()`. You should see "Hello!" logged three times.

### Part B: Event Subscription (3 min)

1. The scene also has a **Sensor** GameObject (child of Controller) with a `PracticeSensor` component that exposes:
   ```csharp
   public event System.Action<string> OnAlert;
   ```
2. In `PracticeController.cs`, find the sensor in `Start()` and subscribe to its event:

```csharp
void Start()
{
    displays = GetComponentsInChildren<PracticeDisplay>();

    var sensor = GetComponentInChildren<PracticeSensor>();
    if (sensor != null)
        sensor.OnAlert += HandleAlert;
}

private void HandleAlert(string message)
{
    Debug.Log("Alert received: " + message);
}
```

3. Enter Play Mode — the sensor fires `OnAlert` every 2 seconds. You should see "Alert received: ..." in the Console.

### Part C: Proximity Filtering (2 min)

Now try distance-based filtering:

1. Open the **ProximityFilteringPractice** scene (provided)
2. You'll see a **Sender** at the center and **3 Receivers** at different distances
3. Open `ProximityPracticeSender.cs` — it has a `receivers` array (already populated by `GetComponentsInChildren` in `Start()`) and a `radius` field set to **4 meters**
4. In `Update()`, write a `foreach` loop that calls `receiver.OnPing("ping")` only for receivers within range:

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

5. Enter Play Mode:
   - **ReceiverClose** (2m) logs `"Received: ping"`
   - **ReceiverMid** (5m) does NOT log (outside 4m radius)
   - **ReceiverFar** (10m) does NOT log
6. Try changing `radius` to **6** in the Inspector — now ReceiverMid should also receive

**If all three parts work, you're ready for the study tasks!**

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
