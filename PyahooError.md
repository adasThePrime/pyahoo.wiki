# PyahooError

Base exception for all Pyahoo errors. Catch this to handle any error from the library.

```python
from pyahoo import PyahooError
# or
from pyahoo.exceptions import PyahooError
```

## Hierarchy

```
PyahooError    <- You are here
├── AuthenticationError
├── APIError
│  ├── RateLimitError
│  └── NotFoundError
└── StreamingError
```