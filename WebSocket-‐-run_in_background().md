# run_in_background()

Start the WebSocket streaming loop in a background daemon thread.

This allows the WebSocket loop to run without blocking the main thread. Returns the background thread object.

## Signature

```python
def run_in_background(self) -> threading.Thread
```

## Returns

- `threading.Thread`: The background thread running the WebSocket loop.

## Example

```python
ws.run_in_background()
# ... do work in the main thread ...
```

## See Also

- [WebSocket](WebSocket)
- [run()](WebSocket-‐-run())
- [wait_until_connected()](WebSocket-‐-wait_until_connected())