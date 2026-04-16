# on_error()

Register a callback invoked on errors.

This can be used as a decorator or as a method. If no callback is provided, the method returns a decorator that can be used to register a callback.

## Signature

```python
def on_error(
    self,
    callback: ErrorCallback | None = None,
    *,
    exceptions: type[Exception] | list[type[Exception]] | str | list[str] | None = None
    ) -> ErrorCallback | Callable[[ErrorCallback], ErrorCallback]
```

## Parameters

- **callback** *(ErrorCallback, optional)*: Callback function to register.
- **exceptions** *(type[Exception] | list[type[Exception]] | str | list[str], optional)*: Exception types to filter by. Accepts a single exception class, a list of exception classes, a single class name as a string, or a list of class name strings. If None (default), the callback receives **all** exceptions.

## Returns

- `ErrorCallback`: The registered callback function if `callback` is provided.
- `Callable[[ErrorCallback], ErrorCallback]`: A decorator that can be used to register a callback function if `callback` is not provided.

## Example

```python
# Decorator usage
@ws.on_error
def handle_all(error): ...

@ws.on_error(exceptions=ConnectionError)
def handle_connection(error): ...

@ws.on_error(exceptions=[ConnectionError, TimeoutError])
def handle_network(error): ...

@ws.on_error(exceptions="StreamingError")
def handle_streaming(error): ...

@ws.on_error(exceptions=["StreamingError", "ConnectionError"])
def handle_specific(error): ...

# Direct registration
def handle_all(error): ...
ws.on_error(handle_all)
```

## See Also

- [WebSocket](WebSocket)
- [ErrorCallback](ErrorCallback)