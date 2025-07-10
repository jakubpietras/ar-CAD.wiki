_ar-CAD_ has a simple, **blocking** event system. Its implementation is heavily based on the [Hazel engine](https://github.com/TheCherno/Hazel) events. 

## Event
In ar-CAD, an event is an object that may contain some additional data, like a position of a mouse cursor that was moved. There are various types of events, depending on the occurrence that triggered the system.
- `WindowClose`, `WindowResize`
- `KeyPressed`, `KeyReleased`, `KeyTyped`
- `MouseButtonPressed`, `MouseButtonReleased`, `MouseMoved`, `MouseScrolled`
