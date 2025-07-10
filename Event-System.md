_ar-CAD_ has a simple, **blocking** event system. Its implementation is heavily based on the [Hazel engine](https://github.com/TheCherno/Hazel) events. 

# Event
In ar-CAD, an event is an object that may contain some additional data, like a position of a mouse cursor that was moved. There are various types of events, depending on the occurrence that triggered the system.
### ApplicationEvent
- `WindowClose` (`WindowCloseEvent`): holds no additional data.
- `WindowResize` (`WindowResizeEvent`): holds the new window **width** (accessed via `GetWidth()`) and **height** (via `GetHeight()`).

### KeyEvent
Every event in this category holds the keycode of the key being used. You can access it via `GetKeyCode()` member function.
- `KeyPressed` (`KeyPressedEvent`): holds the repeat state (whether the key is repeated), accessed by `IsKeyRepeated()`.
- `KeyReleased` (`KeyReleasedEvent`): holds no additional data

### MouseEvent
- `MouseMoved` (`MouseMovedEvent`): holds the X position (`GetX()`) and Y position (`GetY()`) of the cursor

The following events all hold the keycode of the button being used.
- `MouseButtonPressed` (`MouseButtonPressedEvent`): holds no additional data
- `MouseButtonReleased` (`MouseButtonReleasedEvent`): holds no additional data

# Dispatcher
`EventDispatcher` provides a small interface for calling handler functions for events of a given type. When the user calls the `Dispatch` member function, the dispatcher internally checks whether the `EventType` provided as a template argument matches the type of the event currently held by it. Its usage is straightforward:
```cpp
EventDispatcher dispatcher(event);
dispatcher.Dispatch<EventType>(BIND_EVENT_FN(Handler)));
```
Note the `BIND_EVENT_FN` macro, which is a shorthand for `std::bind`. If the function you want to use as a handler is a **free function**, then the macro is not needed. However, if the handler is a member function, you need to bind it to the current object instance (this). The macro does this for you:
```cpp
#define BIND_EVENT_FN(fn) std::bind(&ClassName::fn, this, std::placeholders::_1)
```

# Integration with layers
The event system in _ar-CAD_ is tightly integrated with the layer architecture. When an event occurs, it is propagated through all layers in reverse order (from the topmost to the bottom). The propagation process works as follows:
1. **Event dispatching**. The event is first dispatched to the application itself, which allows for application-level handling.
2. **Layer propagation**. The event is passed through the **layer stack**, from topmost to the bottommost layer.
3. **Event consumption**. Each layer can handle the event via its `OnEvent()` method. If the event is handled (consumed), the event's `m_Handled` flag is set to `true`, which causes the propagation to stop immediately.

Here is a code example:
```cpp
void Application::OnEvent(Event& e)
{
    EventDispatcher dispatcher(e);
    dispatcher.Dispatch<WindowCloseEvent>(BIND_EVENT_FN(OnWindowClose));
	
    for (auto it = m_LayerStack.end(); it != m_LayerStack.begin(); )
    {
        (*--it)->OnEvent(e);
	if (e.Handled())
	    break;
    }
}
```
