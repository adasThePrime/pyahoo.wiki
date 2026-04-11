# YahooFinance

Synchronous client for the Yahoo Finance REST API. Use as a context manager for automatic session management.

```python
from pyahoo import YahooFinance
# or
from pyahoo.client import YahooFinance
```

## Constructor

```python
YahooFinance(
    *,
    base_url: str = BASE_URL,
    lang: str = "en-US",
    region: str = "US",
    timeout: float = DEFAULT_TIMEOUT,
    proxy: str | None = None
)
```

## Parameters

- **base_url** *(`str`, optional)*: Base API URL, by default `"https://query1.finance.yahoo.com"`.
- **lang** *(`str`, optional)*: Language code, by default `"en-US"`.
- **region** *(`str`, optional)*: Region code, by default `"US"`.
- **timeout** *(`float`, optional)*: Request timeout in seconds, by default `30.0`.
- **proxy** *(`str`, optional)*: Proxy URL (HTTP or SOCKS5).