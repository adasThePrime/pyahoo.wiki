# StreamingQuoteType

Quote type codes used in WebSocket [PricingData](PricingData) messages.

These are **integer** codes used by the protobuf stream, different from the string-based [QuoteType](QuoteType) used by REST endpoints.

```python
from pyahoo import StreamingQuoteType
# or
from pyahoo.enums import StreamingQuoteType
```

## Members

- **NONE**: `0` - No quote type.
- **ALTSYMBOL**: `5` - Alternative symbol.
- **HEARTBEAT**: `7` - Heartbeat message.
- **EQUITY**: `8` - Equity quote.
- **INDEX**: `9` - Index quote.
- **MUTUALFUND**: `11` - Mutual fund quote.
- **MONEYMARKET**: `12` - Money market quote.
- **OPTION**: `13` - Option quote.
- **CURRENCY**: `14` - Currency quote.
- **WARRANT**: `15` - Warrant quote.
- **BOND**: `17` - Bond quote.
- **FUTURE**: `18` - Future quote.
- **ETF**: `20` - Exchange-traded fund quote.
- **COMMODITY**: `23` - Commodity quote.
- **ECNQUOTE**: `28` - ECN quote.
- **CRYPTOCURRENCY**: `41` - Cryptocurrency quote.
- **INDICATOR**: `42` - Indicator quote.
- **INDUSTRY**: `1000` - Industry quote.