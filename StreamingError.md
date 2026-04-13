# StreamingError

Raised when WebSocket streaming error occurs. Covers connection failures, unexpected disconnections, and protobuf decoding errors.

```python
from pyahoo import StreamingError
# or
from pyahoo.exceptions import StreamingError
```

## Hierarchy

```
PyahooError
├── AuthenticationError
├── APIError
│  ├── RateLimitError
│  └── NotFoundError
└── StreamingError    <- You are here
```