# on_tick()

Register a callback for price ticks.

This can be used as a decorator or as a method. If no callback is provided, the method returns a decorator that can be used to register a callback.

## Signature

```python
def on_tick(
    self,
    callback: TickCallback | None = None,
    *,
    symbols: list[str] | str | None = None
) -> TickCallback | Callable[[TickCallback], TickCallback]
```

## Parameters

- **callback** *(TickCallback, optional)*: Callback function to register.
- **symbols** *(list[str] | str, optional)*: Symbols to filter ticks by. If None, all ticks are processed.

## Returns

- `TickCallback`: The registered callback function if `callback` is provided.
- `Callable[[TickCallback], TickCallback]`: A decorator that can be used to register a callback function if `callback` is not provided.

## Example

```python
# Decorator usage
@ws.on_tick
def handle_all(tick: PricingData): ...

@ws.on_tick(symbols=["AAPL", "NVDA"])
def handle_indices(tick: PricingData): ...

@ws.on_tick(symbols="AAPL")
def handle_aapl(tick: PricingData): ...

def handle_all(tick: PricingData): ...
ws.on_tick(handle_all)
```

## See Also

- [WebSocket](WebSocket)
- [PricingData](PricingData)