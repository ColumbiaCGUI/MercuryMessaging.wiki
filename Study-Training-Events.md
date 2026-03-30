# Unity Events & Direct References — Study Training

> **Quick Reference** — The 4 things you need for every task:
>
> | Pattern | Code |
> |---------|------|
> | Find children | `T[] items = GetComponentsInChildren<T>();` |
> | Find siblings | `T[] items = transform.parent.GetComponentsInChildren<T>();` |
> | Find parent | `T target = GetComponentInParent<T>();` |
> | Subscribe to C# event | `source.OnX += MyHandler;` |
> | Subscribe to UnityEvent | `source.OnX.AddListener(MyHandler);` |
> | Call method on target | `target.DoSomething(value);` |

---

## Hands-On Exercise (fill in `ProximityPracticeSender.cs`)

Open the **Training_Events_Starter** scene. You'll see a **Sender** and **3 Receivers** at different distances, each with a `ProximityPracticeReceiver` component.

Open `ProximityPracticeSender.cs` on the Sender — it has **4 steps** to complete:

### Step 1: Find Receivers Dynamically

The 3 Receivers are children of Sender. Use `GetComponentsInChildren` to find them all in one line:
```csharp
receivers = GetComponentsInChildren<ProximityPracticeReceiver>();
```

> **Cache in `Start()`**, use in `Update()`. Never call `GetComponentsInChildren` every frame.

### Step 2: Proximity Filtering

In `Update()`, loop through receivers. For each one, check distance. If within range, call `OnPing`:
```csharp
foreach (var r in receivers)
{
    float dist = Vector3.Distance(transform.position, r.transform.position);
    if (dist <= radius)
        r.OnPing("ping");
}
```

### Step 3: Subscribe to C# Events

Each receiver has `event Action<string> OnPinged` that fires when pinged. In `Start()`, subscribe:
```csharp
foreach (var r in receivers)
    r.OnPinged += HandlePinged;
```

### Step 4: Write the Event Handler

```csharp
private void HandlePinged(string message)
{
    Debug.Log("Event received: " + message + " from a receiver");
}
```

### Verify

Enter Play Mode — **ReceiverClose** (2m) logs `"Received: ping"` AND your event handler fires. **ReceiverMid** (5m) and **ReceiverFar** (10m) do NOT (outside 4m radius). Try changing `radius` to **6** — now ReceiverMid should also receive.

---

## Reference Sections

Use these sections to look up patterns during the exercise or tasks. You don't need to read them all upfront.

### 1. Finding Components Dynamically

| Method | What it does | Example |
|--------|-------------|---------|
| `GetComponentsInChildren<T>()` | All `T` on children (recursive), returns array | `sensors = GetComponentsInChildren<SensorNode_Events>();` |
| `transform.parent.GetComponentsInChildren<T>()` | All `T` on siblings (search from parent) | `indicators = transform.parent.GetComponentsInChildren<Indicator>();` |
| `GetComponentInParent<T>()` | First `T` on ancestors (parent, grandparent...) | `dashboard = GetComponentInParent<CentralDashboard_Events>();` |

**Typical `Start()` setup:**
```csharp
void Start()
{
    sensors = GetComponentsInChildren<SensorNode_Events>();   // find children
    dashboard = GetComponentInParent<CentralDashboard_Events>(); // find parent
}
```

### 2. C# Events (`event Action<T>`)

Infrastructure scripts declare **events** — notifications that fire when something happens. The `event` keyword means you can subscribe (`+=`) to be notified, but you can't invoke the event yourself. `Action<string>` means "a function that takes one string parameter."

Subscribe in `Start()`:

```csharp
// Subscribe
foreach (var sensor in sensors)
    sensor.OnSensorMessage += HandleSensorMessage;

// Handler — must match the event signature (Action<string> → one string param)
private void HandleSensorMessage(string message)
{
    dashboard.AddAlert("[Zone-A] " + message);
}
```

**Sequence:** sensor fires event → your handler called automatically → you forward/process.

### 3. UnityEvents (`UnityEvent<T>`)

Some infrastructure uses UnityEvent instead. The only difference is subscription syntax:

```csharp
// UnityEvent — use .AddListener (NOT +=)
var broadcaster = GetComponentInParent<DiagnosticBroadcaster>();
broadcaster.OnDiagnosticBroadcast.AddListener(OnDiagnosticCheck);
```

| | C# event | UnityEvent |
|---|---|---|
| Subscribe | `source.OnX += Handler;` | `source.OnX.AddListener(Handler);` |
| Unsubscribe | `source.OnX -= Handler;` | `source.OnX.RemoveListener(Handler);` |

> Check the infrastructure script comments to see which type each field is.

### 4. Calling Methods Directly

Once you have a reference, call methods on it:

```csharp
// Single target
if (dashboard != null)
    dashboard.AddAlert("System OK");

// Multiple targets
foreach (var sensor in sensors)
    sensor.HandleDiagnostic("DIAGNOSTIC");
```

> Always null-check references from `GetComponent*` before calling methods.

### 5. Distance Checking

```csharp
float dist = Vector3.Distance(transform.position, target.transform.position);
if (dist <= threshold)
    target.DoSomething();
```

Use `transform.position` (world space), not `transform.localPosition`.

### 6. Complete Pattern: Find + Subscribe + Forward (T2)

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

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| `GetComponentsInChildren` returns empty | Targets are siblings, not children — use `transform.parent.GetComponentsInChildren` |
| Handler never called | Did you subscribe? (`+= MyHandler` or `.AddListener(MyHandler)`) |
| `+=` on UnityEvent (or `.AddListener` on C# event) | Check which type the field is — use matching syntax |
| Handler signature mismatch | `Action<string>` event → handler must be `void MyHandler(string x)` |
| `GetComponentInParent` returns null | Component not on any ancestor — check scene hierarchy |
| Calling `GetComponentsInChildren` every frame | Call once in `Start()`, cache in a field |

---

## Validating Your Work

Each task has a **Validate** button (lower-right of Game View). Press it after implementing to run automated tests. Check Console for detailed PASS/FAIL feedback.
