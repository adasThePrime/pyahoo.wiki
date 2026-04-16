# run()

Start the WebSocket streaming loop. This method can block the main thread or run in a background daemon thread.

## Signature

```python
def run(self, *, blocking: bool = True) -> None
```

## Parameters

- **blocking** *(bool, optional)*: If True (default), the method blocks the main thread. If False, the method runs the WebSocket loop in a background daemon thread.

## Example

```python
# Blocking mode
ws.run()

# Non-blocking mode
ws.run(blocking=False)
```

## See Also

- [WebSocket](WebSocket)
- [stop()](WebSocket-‐-stop())
- [wait_until_connected()](WebSocket-‐-wait_until_connected())