# APIError

Raised when the Yahoo Finance API returns an error in the response body, or when the [HTTP status code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) indicates a failure (>= 400).

```python
from pyahoo import APIError
# or
from pyahoo.exceptions import APIError
```

## Hierarchy

```
PyahooError
├── AuthenticationError
├── APIError    <- You are here
│  ├── RateLimitError
│  └── NotFoundError
└── StreamingError
```

## Attributes

- **status_code** *(`int`)*: HTTP status code.
- **response_body** *(`dict`, optional)*: Raw response body.