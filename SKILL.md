---
id: github.com/MeteorsLiu/stock-lookup
name: Stock Lookup
description: "stock quote, market data, share price, 股票查询, A股, 港股, 美股, 上证指数, 深证成指, 沪深300, 股价 — real-time stock prices and indices via Sina Finance API"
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

查询全球股票实时行情和指数。

## API

使用新浪财经免费 API（无需 API Key），返回 GBK 编码：

```bash
curl -s "http://hq.sinajs.cn/list=<LIST>" | iconv -f gbk -t utf-8
```

`<LIST>` 用逗号分隔多个代码。

## 代码格式

| 市场 | 格式 | 示例 |
|------|------|------|
| 上证 | shXXXXXX | sh600519 (茅台) |
| 深证 | szXXXXXX | sz000858 (五粮液) |
| 科创/创业 | sh688XXX / sz300XXX | sh688256 (寒武纪) |
| B股 | sh900XXX / sz200XXX | |
| 上证指数 | s_sh000001 | |
| 深证成指 | s_sz399001 | |
| 沪深300 | s_sh000300 | |
| 恒生指数 | r_hkHSI | |
| 美股 | gb_XXXX | gb_aapl (Apple) |

## 常见股票代码速查

| 名称 | 代码 |
|------|------|
| 茅台 | sh600519 |
| 寒武纪 | sh688256 |
| 比亚迪 | sz002594 |
| 宁德时代 | sz300750 |
| 中芯国际 | sh688981 |
| 腾讯 | r_hk00700 |
| 阿里巴巴 | r_hk09988 |
| Apple | gb_aapl |
| Tesla | gb_tsla |

## 输出解析

返回格式：`var hq_str_<CODE>="名称,今开,昨收,现价,最高,最低,买一,卖一,成交量(手),成交额(万),买1量,...,日期,时间,...";`

字段含义（逗号分隔）：
- [0] 名称, [1] 今开, [2] 昨收, [3] 现价, [4] 最高, [5] 最低
- [8] 成交量(手), [9] 成交额(万)
- 涨跌幅需自行计算: (现价-昨收)/昨收 × 100

## Python 解析脚本

```python
import subprocess, sys

code = sys.argv[1] if len(sys.argv) > 1 else "s_sh000001"
result = subprocess.run(
    ["curl", "-s", f"http://hq.sinajs.cn/list={code}"],
    capture_output=True, text=True
)
line = result.stdout.strip()
if not line:
    print("Error: no data returned")
    sys.exit(1)

# Extract values between quotes
start = line.index('"') + 1
end = line.index('";')
vals = line[start:end].split(",")

name = vals[0]
price = float(vals[3])
prev_close = float(vals[2])
change = price - prev_close
change_pct = (change / prev_close) * 100 if prev_close != 0 else 0

print(f"{name}: ¥{price:.2f}  {change:+.2f} ({change_pct:+.2f}%)")
print(f"Open: ¥{vals[1]}  High: ¥{vals[4]}  Low: ¥{vals[5]}")
if price > prev_close:
    print("📈")
elif price < prev_close:
    print("📉")
else:
    print("📊")
```

## 交互规则

1. 用户说名称时，从速查表匹配代码；找不到则用名称拼音或英文在搜索引擎搜一下 ticker
2. 用户说"大盘""上证"查 s_sh000001，"深证"查 s_sz399001
3. 将结果自然地转述给用户
