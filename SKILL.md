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

查询全球股票实时行情和指数，使用新浪财经免费 API。

## 调用命令

```bash
curl -s -H "Referer: https://finance.sina.com.cn" "http://hq.sinajs.cn/list=CODE1,CODE2" | iconv -f gbk -t utf-8
```

## 股票代码

| 名称 | 代码 | 常用名 |
|------|------|--------|
| 上证指数 | s_sh000001 | 大盘、上证 |
| 深证成指 | s_sz399001 | 深证 |
| 沪深300 | s_sh000300 | |
| 贵州茅台 | sh600519 | 茅台 |
| 寒武纪 | sh688256 | |
| 比亚迪 | sz002594 | |
| 宁德时代 | sz300750 | |
| 中芯国际 | sh688981 | |
| 腾讯 | hk00700 | |
| 阿里巴巴 | hk09988 | |
| Apple | gb_aapl | |
| Tesla | gb_tsla | |
| NVIDIA | gb_nvda | |

格式：`sh`=上证, `sz`=深证, `s_sh`=上证指数, `s_sz`=深证指数, `hk`=港股, `gb_`=美股

## 解析脚本

保存为 `stock.py`，执行 `python3 stock.py CODE1 CODE2 ...`

```python
import subprocess, sys

codes = sys.argv[1:] if len(sys.argv) > 1 else ["s_sh000001"]
url = "http://hq.sinajs.cn/list=" + ",".join(codes)

result = subprocess.run(
    ["curl", "-s", "-H", "Referer: https://finance.sina.com.cn", url],
    capture_output=True
)
r = subprocess.run(["iconv", "-f", "gbk", "-t", "utf-8"],
    input=result.stdout, capture_output=True)

for line in r.stdout.decode("utf-8").strip().split("\n"):
    if not line.startswith("var hq_str_"):
        continue
    code = line.split("=")[0].replace("var hq_str_", "")
    vals = line.split('"')[1].split(",")
    name = vals[0]

    if code.startswith("s_"):
        # 指数格式: 名称,现价,涨跌额,涨跌幅%,成交量(手),成交额(万)
        price = float(vals[1])
        change = float(vals[2])
        pct = float(vals[3])
        vol = vals[4]
        amt = vals[5]
        print(f"{name}: {price:.2f}  {change:+.2f} ({pct:+.2f}%)  成{vol}手 额{amt}万")
    else:
        # 股票格式: 名称,今开,昨收,现价,最高,最低,买一,卖一,成交量,成交额,...
        open_p = float(vals[1]) if vals[1] else 0
        prev = float(vals[2]) if vals[2] else 0
        price = float(vals[3]) if vals[3] else 0
        high = float(vals[4]) if vals[4] else 0
        low = float(vals[5]) if vals[5] else 0
        volume = int(vals[8]) if vals[8] else 0
        amount = float(vals[9]) if vals[9] else 0
        change = price - prev
        pct = (change / prev * 100) if prev else 0
        print(f"{name}: ¥{price:.2f}  {change:+.2f} ({pct:+.2f}%)")
        print(f"  今开:{open_p:.2f}  最高:{high:.2f}  最低:{low:.2f}  量:{volume//100}手")
```

## 交互规则

1. 从速查表匹配代码；找不到则尝试用搜索引擎搜 `股票代码 XXXX`
2. 问"大盘""上证"用 `s_sh000001`，"深证"用 `s_sz399001`
3. 将脚本保存为临时文件执行，解析输出后用自然语言转述给用户
