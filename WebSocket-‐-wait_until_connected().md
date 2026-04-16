# wait_until_connected()

Block until the background thread establishes a connection.

This is useful for fast-failing if the initial connection cannot be established.

## Signature

```python
def wait_until_connected(self, timeout: float = 10.0) -> None
```

## Parameters

- **timeout** *(float, optional)*: Maximum time to wait in seconds.

## Raises

- `StreamingError`: If the connection cannot be established within the timeout or if an error occurs during connection.

## Example

```python
ws.run_in_background()
ws.wait_until_connected()
```

## See Also

- [WebSocket](WebSocket)
- [StreamingError](StreamingError)