# on_connect()

Register a callback invoked when the WebSocket successfully connects or reconnects.

This can be used as a decorator or as a method. If no callback is provided, the method returns a decorator that can be used to register a callback.

> [!NOTE]
> The registered callback may be invoked multiple times during the lifespan of the WebSocket client.

## Signature

```python
def on_connect(
    self, callback: LifecycleCallback | None = None    
) -> LifecycleCallback | Callable[[LifecycleCallback], LifecycleCallback]
```

## Parameters

- **callback** *(LifecycleCallback, optional)*: The callback function to register. If not provided, the method returns a decorator that can be used to register a callback.

## Returns

- `LifecycleCallback`: The registered callback function if `callback` is provided.
- `Callable[[LifecycleCallback], LifecycleCallback]`: A decorator that can be used to register a callback function if `callback` is not provided.

## Example

```python
# Decorator usage
@ws.on_connect
def on_connect():
    print("Connected to WebSocket!")

# Direct registration
def on_connect():
    print("Connected to WebSocket!")
ws.on_connect(on_connect)
```

## See Also

- [WebSocket](../WebSocket)
- [LifecycleCallback](../LifecycleCallback)
- [on_disconnect()](../WebSocket-‐-on_disconnect())