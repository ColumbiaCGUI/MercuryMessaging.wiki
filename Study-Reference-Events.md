# Unity Events & Direct References — Reference Card

## Setup

Scripts extend **MonoBehaviour**. Find components in `Start()` and cache the results in private fields.

**Two approaches for finding components:**

**Option 1 — Code (dynamic discovery, recommended for multiple targets):**
```csharp
T[] items = GetComponentsInChildren<T>();           // find all children
T target = GetComponentInParent<T>();               // find parent
```

**Option 2 — Inspector (SerializeField, works for any count):**
```csharp
[SerializeField] private T target;                  // drag in Inspector
[SerializeField] private T[] targets;               // drag multiple in Inspector
```

> Both are equivalent. Dynamic discovery scales automatically if objects are added or removed. SerializeField requires dragging each reference manually. Use whichever is fastest for you.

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
private ChildComponent[] children;
private ParentController parent;

void Start()
{
    children = GetComponentsInChildren<ChildComponent>();
    parent   = GetComponentInParent<ParentController>();
}
```

> Cache in `Start()`. Never call `GetComponentsInChildren` in `Update()` — it's slow.

---

## C# Event Subscription

Infrastructure scripts declare events like:
```csharp
public event System.Action<string> OnChildEvent;
```

Subscribe your handler with `+=`:

```csharp
void Start()
{
    foreach (var child in children)
        child.OnChildEvent += HandleChildEvent;
}

private void HandleChildEvent(string message)
{
    if (parent != null)
        parent.LogMessage("[prefix] " + message);
}
```

---

## UnityEvent Subscription

Infrastructure scripts may declare UnityEvents like:
```csharp
public UnityEvent<string> OnParentBroadcast;
```

Subscribe with `AddListener`:

```csharp
void Start()
{
    var source = GetComponentInParent<EventSource>();
    if (source != null)
        source.OnParentBroadcast.AddListener(OnParentCommand);
}

private void OnParentCommand(string command)
{
    foreach (var child in children)
        if (child != null) child.HandleCommand(command);
}
```

---

## Calling Methods Directly

```csharp
// Single target — null-safe
if (parent != null)
    parent.LogMessage("Alert message");

// Multiple targets — loop through array
foreach (var child in children)
{
    if (child != null)
        child.DoAction(command);
}

// Spatial filter — only targets within range
foreach (var target in targets)
{
    if (target == null) continue;
    float dist = Vector3.Distance(transform.position, target.transform.position);
    if (dist <= range)
        target.DoAction("signal");
}
```

---

## Distance Checking

```csharp
float dist = Vector3.Distance(
    transform.position,        // this object's world position
    target.transform.position  // target's world position
);

if (dist <= range)
    target.DoAction("signal");
```

> `Vector3.Distance` returns distance in **meters** (world-space units). Use `transform.position`, not `transform.localPosition`. Use `if/else if` chains when you need multiple distance thresholds.

---

## Preventing Duplicate Subscriptions

If you subscribe inside a method that may be called more than once (e.g., a button handler), unsubscribe first:

```csharp
// Safe pattern — prevents double-counting on repeated calls:
source.OnEvent -= Handler;  // safe even if not yet subscribed
source.OnEvent += Handler;
```

---

## Declaring and Firing Your Own C# Event (Reference Only)

> You will **not** need to declare your own events for the study tasks — the infrastructure scripts already declare all needed events.

If YOUR script needs to notify others (e.g., an acknowledgment), declare and fire a C# event:

```csharp
// Declare the event as a public field
public event System.Action<string> OnMyEvent;

// Fire it (null-check with ?. in case no one is subscribed)
OnMyEvent?.Invoke("my message");
```

Other scripts can then subscribe with `source.OnMyEvent += Handler;`.

---

## C# Event vs UnityEvent

| | C# event (`event Action<T>`) | UnityEvent (`UnityEvent<T>`) |
|---|---|---|
| Declare | `public event Action<string> OnX;` | `public UnityEvent<string> OnX;` |
| Fire | `OnX?.Invoke(value);` | `OnX.Invoke(value);` |
| Subscribe | `source.OnX += Handler;` | `source.OnX.AddListener(Handler);` |
| Unsubscribe | `source.OnX -= Handler;` | `source.OnX.RemoveListener(Handler);` |

Check the infrastructure script's field declaration to see which type it is.

---

## Pitfall Warnings

1. **Empty array from GetComponentsInChildren** — if components live under a sibling, search from `transform.parent` instead of `this`.

2. **Forgot to subscribe** — finding a component and caching it is not enough; you must also call `+=` or `AddListener` to receive its events.

3. **GetComponentsInChildren in Update** — call once in `Start()` and cache. Searching every frame causes performance issues.

4. **Wrong syntax for event type** — C# events use `+=`; UnityEvents use `.AddListener()`. Mixing them causes a compile error.

5. **Null from GetComponentInParent** — if the parent doesn't have the expected component, you get `null`. Always null-check before calling methods on the result.

6. **Handler signature mismatch** — your handler must accept the same parameter type(s) as the event declaration (`Action<string>` → `void Handler(string x)`).
