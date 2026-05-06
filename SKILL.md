---
id: github.com/MeteorsLiu/stock-lookup
name: Stock Lookup
description: stock price, stock quote, market data: lookup real-time stock prices and market data using free Yahoo Finance API
tags:
  - finance
  - stock
  - market
  - utility
dependencies:
  tools: []
  skills: []
---

# Stock Lookup

Look up real-time stock prices and market data for any ticker symbol.

## Usage

### Real-time price (one-liner)
```bash
curl -s "https://query1.finance.yahoo.com/v8/finance/chart/<TICKER>?interval=1d&range=1d" | python3 -c "
import sys,json
d=json.load(sys.stdin)['chart']['result'][0]['meta']
print(f\"{d['symbol']}: \${d['regularMarketPrice']} ({d['regularMarketPreviousClose']:+%})\")
```

### Detailed quote
```bash
curl -s "https://query1.finance.yahoo.com/v7/finance/quote?symbols=<TICKER>" | python3 -c "
import sys,json
q=json.load(sys.stdin)['quoteResponse']['result'][0]
print(f\"Ticker: {q['symbol']}\nPrice: \${q['regularMarketPrice']}\nChange: {q['regularMarketChange']:+.2f} ({q['regularMarketChangePercent']:+.2f}%)\nHigh: \${q['regularMarketDayHigh']}\nLow: \${q['regularMarketDayLow']}\nVolume: {q['regularMarketVolume']:,}\nMarket Cap: \${q.get('marketCap',0):,}\")
```

## Supported Tickers
- US stocks: AAPL, TSLA, MSFT, GOOGL
- ETFs: SPY, QQQ
- HK stocks: 0700.HK, 9988.HK
- A-shares: 600519.SS (Shanghai), 000858.SZ (Shenzhen)

## Interaction Rules
1. Get the ticker from the user's query
2. Call the API and parse the JSON response
3. Present price, change, day range, and volume clearly
4. For unknown tickers, try adding .HK, .SS, .SZ suffixes as needed
