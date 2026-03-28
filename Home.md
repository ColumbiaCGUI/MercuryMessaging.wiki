# MercuryMessaging

**Version 4.0.0** - A hierarchical message routing framework for Unity

MercuryMessaging enables loosely-coupled communication between GameObjects through a message-based architecture, eliminating the need for direct component references.

## What's New in 4.0.0

- **Fluent DSL API** - Modern chainable API with 77% code reduction
- **FishNet Integration** - Primary networking backend (replaces PUN2)
- **Photon Fusion 2 Support** - Alternative networking option
- **14 Comprehensive Tutorials** - Step-by-step learning path
- **Performance Optimizations** - 2-2.2x frame time improvement

## Unity Compatibility

| Version | Unity Support |
|---------|---------------|
| **4.0.0** | Built and tested on Unity 6.3.1 LTS |
| **3.0.0** | Compatible with Unity 2021, 2022, and 2023 |

If you need support for earlier Unity versions, use [v3.0.0 release](https://github.com/ColumbiaCGUI/MercuryMessaging/releases/tag/v3.0.0).

## Installation

### Option 1: Unity Package (Recommended)
1. Download `MercuryMessaging-4.0.0.unitypackage` from [Releases](https://github.com/ColumbiaCGUI/MercuryMessaging/releases)
2. Import into your Unity project (see compatibility table above)

### Option 2: Clone from GitHub
```bash
git clone https://github.com/ColumbiaCGUI/MercuryMessaging.git
```
Copy the `Assets/MercuryMessaging/` folder into your project's Assets folder.

## Getting Started

Start with the tutorials in the sidebar:

1. [[Tutorial 1: Introduction|Tutorial-1:-Introduction]] - Basic concepts
2. [[Tutorial 2: Basic Routing|Tutorial-2:-Basic-Routing]] - Message direction and filtering
3. [[Tutorial 3: Custom Responders|Tutorial-3:-Custom-Responders]] - Create message handlers
4. [[Tutorial 4: Custom Messages|Tutorial-4:-Custom-Messages]] - Define custom message types
5. [[Tutorial 5: Fluent DSL API|Tutorial-5:-Fluent-DSL-API]] - Modern API (recommended)

## Documentation

- [API Documentation](https://columbiacgui.github.io/MercuryMessaging/) - Doxygen-generated reference
- [GitHub Repository](https://github.com/ColumbiaCGUI/MercuryMessaging) - Source code and issues

## Quick Example

```csharp
using MercuryMessaging;

public class MyResponder : MmBaseResponder
{
    void Start()
    {
        // Fluent DSL - send message to all children
        GetComponent<MmRelayNode>()
            .Send("Hello")
            .ToChildren()
            .Execute();
    }

    protected override void ReceivedMessage(MmMessageString msg)
    {
        Debug.Log($"Received: {msg.value}");
    }
}
```

## Support

- [GitHub Issues](https://github.com/ColumbiaCGUI/MercuryMessaging/issues) - Bug reports and feature requests
- [Columbia CGUI Lab](https://graphics.cs.columbia.edu/home/home/) - Research group
