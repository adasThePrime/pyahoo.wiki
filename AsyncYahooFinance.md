# AsyncYahooFinance

Asynchronous client for the Yahoo Finance REST API. Identical API surface to [YahooFinance](YahooFinance). Add `async` and `await` keywords to use.

```python
from pyahoo import AsyncYahooFinance
# or
from pyahoo.async_client import AsyncYahooFinance
```

## Constructor

```python
AsyncYahooFinance(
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