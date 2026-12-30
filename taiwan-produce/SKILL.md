---
name: taiwan-produce
description: 農產品批發市場行情查詢——全台 24 個批發市場蔬果的上價中價下價平均價與交易量。菜價、水果價格、高麗菜多少錢、香蕉行情、菜很貴的問題適用。免 API 金鑰、免登入。零售價（全聯、菜市場攤販實售價）不適用——這是批發行情。
license: MIT
metadata:
  category: agriculture
  locale: zh-TW
---

# taiwan-produce

> 實測日：2026-12-30（官方近期資料重新下載；以 $top/$skip 分頁完整核對）

抓農業部開放資料的「農產品交易行情」CSV，查全台果菜批發市場的即時行情。不需要 API 金鑰或登入。

## 基本流程

1. 下載近四個日曆日 CSV，必須用 `$top`/`$skip` 分頁；單次未指定分頁的回應可能不完整。
2. 依作物名稱與市場篩選
3. 回報時註明交易日期與「這是批發價」，並區分上/中/下/平均價

### 1. 下載 CSV

```python
from urllib.request import Request, urlopen
from urllib.parse import urlencode
import csv, io

base = "https://data.moa.gov.tw/Service/OpenData/FromM/FarmTransData.aspx"
top = 5000
skip = 0
rows = []
header = None
while True:
    params = {"FOTT": "CSV", "IsTransData": "1", "UnitId": "037", "$top": str(top), "$skip": str(skip)}
    req = Request(base + "?" + urlencode(params), headers={"User-Agent": "Mozilla/5.0"})
    with urlopen(req, timeout=40) as response:
        page = list(csv.reader(io.StringIO(response.read().decode("utf-8-sig"))))
    if not page:
        break
    if header is None:
        header = page[0]
    batch = page[1:]
    rows.extend(row for row in batch if len(row) >= 11)
    if len(batch) < top:
        break
    skip += top
with open("/tmp/produce.csv", "w", encoding="utf-8-sig", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(header)
    writer.writerows(rows)
```

2026-12-30 19:49 台灣時間完整分頁實測：HTTP 200、3 頁（5,000 + 5,000 + 1,063 列）、704,700 bytes（未分頁回應只給 9,999 列，會漏資料）。完整合計 11,063 列、4 個日曆日期（115.12.27-30）、24 個市場名稱、1,060 種作物；12/30 當日截至量測時有 3,517 列、21 個市場，當日資料仍可能續增。

### 2. 篩選範例

```python
import csv, io
raw = open('/tmp/produce.csv', 'rb').read().decode('utf-8-sig')   # BOM 要處理
rows = [r for r in csv.reader(io.StringIO(raw)) if len(r) >= 11]
latest = max(r[0] for r in rows[1:])
for r in rows[1:]:
    if r[0] == latest and r[3] == '香蕉' and r[5] == '台北二':
        print(f'{r[5]} {r[3]} 上{r[6]} 中{r[7]} 下{r[8]} 均{r[9]} 量{r[10]}kg')
```

2026-12-30 實測範例：115.12.30 台北二市場椰子，上價 13.4、中價 11.4、下價 9.7、平均 11.5 元/公斤，交易量 751 公斤。

### 3. 回報範式

「9/18 台北二市場香蕉批發行情：平均價每公斤 29.8 元（上價 52.2／下價 16.4）。」跨市場比較或趨勢問題可對同作物多市場、多日列點。**零售價會明顯高於批發價**，用戶拿超市價格對比時要說明這是批發行情。

## 錯誤與失敗時的處理

- **UTF-8 BOM**：首欄會黏 \ufeff，用 utf-8-sig 解碼。
- **民國年日期**：115.12.30 = 2026-12-30；跨日比較先換算或用字串排序（格式固定沒問題）。
- **分頁不能省略**：官方 037 資料集的回覆說未指定資料日期時預設近四個日曆日，並建議以 top/skip 分頁；2026-12-30 單次 CSV 回應只有 9,999 列，按 5,000 列分頁才得到 11,063 列。用上述迴圈取得完整回應。
- **當日資料可能不完整**：交易日資料會邊交易邊上傳，當天的量與價格可能還在變；回報當日數字時註明「資料持續更新中」。
- **作物名要精確**：1,060 種作物名各異（常見俗名可能不同於資料庫名稱），查不到時先列出相近名稱讓用戶確認，不要自行當成同一種。
- **缺列或欄位不足**：偶發短列（len<11）直接跳過。
- **海外/機房 IP 連線逾時（HTTP 000）**：data.moa.gov.tw 依來源 IP 攔連線——2026-10-28 自兩個海外網路實測 TCP 連線逾時；同一端點 2026-09-19 從台灣網路實測 200、資料集仍在 data.gov.tw 8066 上架。逾時時換台灣網路重試，不要當成資料集下架。
- **curl 失敗/空檔**：重試一次；持續失敗回報資料源異常，不要用印象中的菜價回答。

## English summary

Taiwan wholesale produce prices, keyless. Rechecked the official MOA CSV 2026-12-30 19:49 Taiwan time using `$top=5000` and `$skip` pagination. Three pages contained 11,063 rows across four calendar dates (ROC 115.12.27-30), 24 market labels and 1,060 crop names; the current date had 3,517 rows from 21 markets at that snapshot and may still update. A request without pagination returned only 9,999 rows, so keep the loop in the workflow to avoid omissions. Sample: Taipei-2 coconut on 115.12.30 averaged NT$11.5/kg (high 13.4, mid 11.4, low 9.7; 751kg).
