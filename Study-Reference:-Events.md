# Unity Events & Direct References — Reference Card

## Setup

Scripts extend **MonoBehaviour**. Find components dynamically in `Start()` using `GetComponentsInChildren` and `GetComponentInParent`, then cache the results in private fields.

---

## Finding Components Dynamically

```csharp
// All components of type T on children (and their children)
T[] items = GetComponentsInChildren<T>();

// Same, but searched from parent's subtree (for siblings)
T[] items = transform.parent.GetComponentsInChildren<T>();

// First component of type T on any ancestor (parent, grandparent, ...)
T target = GetComponentInParent<T>();
```

### Typical Start() Pattern

```csharp
private SensorNode_Events[] sensors;
private CentralDashboard_Events dashboard;

void Start()
{
    sensors   = GetComponentsInChildren<SensorNode_Events>();
    dashboard = GetComponentInParent<CentralDashboard_Events>();
}
```

> Cache in `Start()`. Never call `GetComponentsInChildren` in `Update()` — it's slow.

---

## C# Event Subscription

Infrastructure scripts declare events like:
```csharp
public event System.Action<string> OnSensorMessage;
```

Subscribe your handler with `+=`:

```csharp
void Start()
{
    foreach (var sensor in sensors)
        sensor.OnSensorMessage += HandleSensorMessage;
}

private void HandleSensorMessage(string message)
{
    if (dashboard != null)
        dashboard.AddAlert("[HVAC] " + message);
}
```

---

## UnityEvent Subscription

Infrastructure scripts may declare UnityEvents like:
```csharp
public UnityEvent<string> OnDiagnosticBroadcast;
```

Subscribe with `AddListener`:

```csharp
void Start()
{
    var broadcaster = GetComponentInParent<DiagnosticBroadcaster>();
    if (broadcaster != null)
        broadcaster.OnDiagnosticBroadcast.AddListener(OnDiagnosticCheck);
}

private void OnDiagnosticCheck(string command)
{
    foreach (var sensor in sensors)
        if (sensor != null) sensor.HandleDiagnostic(command);
}
```

---

## Calling Methods Directly

```csharp
// Single target — null-safe
if (dashboard != null)
    dashboard.AddAlert("Alert message");

// Multiple targets — loop through array
foreach (var sensor in sensors)
{
    if (sensor != null)
        sensor.HandleDiagnostic(command);
}

// Spatial filter — only targets within range
foreach (var station in stations)
{
    if (station == null) continue;
    float dist = Vector3.Distance(transform.position, station.transform.position);
    if (dist <= 10f)
    {
        station.ActivateAlarm("ALARM");
        station.OnAcknowledge += HandleStationAck;
    }
}
```

---

## Distance Checking

```csharp
float dist = Vector3.Distance(
    transform.position,        // this object's world position
    target.transform.position  // target's world position
);

if (dist <= 1f)        // very close
else if (dist <= 2f)   // nearby
else                   // far away
```

> `Vector3.Distance` returns distance in **meters** (world-space units). Use `transform.position`, not `transform.localPosition`.

---

## C# Event vs UnityEvent

| | C# event (`event Action<T>`) | UnityEvent (`UnityEvent<T>`) |
|---|---|---|
| Subscribe | `source.OnX += Handler;` | `source.OnX.AddListener(Handler);` |
| Unsubscribe | `source.OnX -= Handler;` | `source.OnX.RemoveListener(Handler);` |

Check the infrastructure script's field declaration to see which type it is.

---

## Common Task Patterns

### Pattern: Fan-out to children (T1, T3)

```csharp
private IndicatorType[] items;

void Start()
{
    items = transform.parent.GetComponentsInChildren<IndicatorType>();
}

void Update()
{
    foreach (var item in items)
    {
        float dist = Vector3.Distance(workerTransform.position, item.transform.position);
        if (dist <= threshold)
            item.HandleAlert("danger");
        else
            item.HandleAlert("clear");
    }
}
```

### Pattern: Report up, listen down (T2)

```csharp
private SensorNode_Events[] sensors;
private CentralDashboard_Events dashboard;

void Start()
{
    sensors   = GetComponentsInChildren<SensorNode_Events>();
    dashboard = GetComponentInParent<CentralDashboard_Events>();

    // Listen to child events
    foreach (var sensor in sensors)
        sensor.OnSensorMessage += HandleSensorMessage;

    // Listen to parent events
    var broadcaster = GetComponentInParent<DiagnosticBroadcaster>();
    if (broadcaster != null)
        broadcaster.OnDiagnosticBroadcast.AddListener(OnDiagnosticCheck);
}

private void HandleSensorMessage(string message)
{
    if (dashboard != null) dashboard.AddAlert("[Name] " + message);
}

private void OnDiagnosticCheck(string command)
{
    foreach (var sensor in sensors)
        if (sensor != null) sensor.HandleDiagnostic(command);
    if (dashboard != null) dashboard.AddAlert("[Name] OK");
}
```

### Pattern: Multi-mechanism (T3)

```csharp
void Start()
{
    stations  = transform.parent.GetComponentsInChildren<AlarmStation_Events>();
    lights    = transform.parent.GetComponentsInChildren<WarningLight_Events>();
    dashboard = GetComponentInParent<CentralDashboard_Events>();
}

public void TriggerEmergency()
{
    foreach (var s in stations)
    {
        if (s == null) continue;
        if (Vector3.Distance(transform.position, s.transform.position) <= 10f)
        {
            s.ActivateAlarm("ALARM");
            s.OnAcknowledge += HandleStationAck;
        }
    }
    foreach (var l in lights)
        if (l != null) l.Flash("FLASH");
    if (dashboard != null)
        dashboard.AddAlert("EMERGENCY at " + transform.position);
}

private void HandleStationAck(string ack)
{
    if (dashboard != null) dashboard.AddAlert(ack);
}
```

---

## Pitfall Warnings

1. **Empty array from GetComponentsInChildren** — if components live under a sibling, search from `transform.parent` instead of `this`.

2. **Forgot to subscribe** — finding a component and caching it is not enough; you must also call `+=` or `AddListener` to receive its events.

3. **GetComponentsInChildren in Update** — call once in `Start()` and cache. Searching every frame causes performance issues.

4. **Wrong syntax for event type** — C# events use `+=`; UnityEvents use `.AddListener()`. Mixing them causes a compile error.

5. **Null from GetComponentInParent** — if the parent doesn't have the expected component, you get `null`. Always null-check before calling methods on the result.

6. **Handler signature mismatch** — your handler must accept the same parameter type(s) as the event declaration (`Action<string>` → `void Handler(string x)`).
