# stop()

Stop the streaming loop and close the WebSocket connection.

## Signature

```python
def stop(self) -> None
```

## Example

```python
ws.run_in_background()
# ... do work ...
ws.stop()
```