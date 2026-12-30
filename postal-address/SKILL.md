---
name: postal-address
description: 台灣郵遞區號與地址英譯——3 碼郵遞區號查詢、縣市鄉鎮/村里/路街的中英對照（漢語拼音）。郵遞區號、地址英文怎麼寫、路名拼音、巷弄英譯的問題適用。免 API 金鑰、免登入。完整 3+3 投遞區段查詢不適用（見限制一節）。
license: MIT
metadata:
  category: government
  locale: zh-TW
---

# postal-address

> 實測日：2026-12-30（中華郵政下載目錄與原始檔重新核對）

用中華郵政官網下載區的公開對照表查郵遞區號（前 3 碼）與地址英譯。不需要 API 金鑰或登入。官方下載頁：https://subservices.post.gov.tw/post/internet/Download/index.jsp?ID=220306（2026-12-30 重新檢視）。3 碼郵遞區號表仍是 103/12 版（官方列示更新日 104/01/22）；英譯檔依檔案有各自版本日期。TXT 檔以 Big5 iconv 轉 UTF-8；XML 檔是 UTF-8，**不要**過 iconv，會轉壞。

## 1. 3 碼郵遞區號（各鄉鎮市區）

```bash
curl -sm 30 'https://www.post.gov.tw/post/download/103.12.25-%E8%87%BA%E7%81%A3%E5%9C%B0%E5%8D%80%E9%83%B5%E9%81%9E%E5%8D%80%E8%99%9F%E5%89%8D3%E7%A2%BC%E4%B8%80%E8%A6%BD%E8%A1%A8.txt' | iconv -f big5 -t utf-8 > /tmp/zip3.txt
grep '大安' /tmp/zip3.txt
```

2026-12-30 重新下載核對：3 碼郵遞區號 TXT 為 5,133 bytes、67 行非空文字，仍可查到台北市大安區 106；經緯度 XML 171,869 bytes/371 筆。

## 2. 地址英譯對照（漢語拼音，三層）

```bash
# 縣市鄉鎮中英對照（XML，54KB，UTF-8 編碼，直接讀取即可）
curl -sm 30 -o /tmp/county.xml 'https://www.post.gov.tw/post/download/County_h_10906.xml'
# 村里文字巷中英對照（TXT，約 222KB）
curl -sm 30 'https://www.post.gov.tw/post/download/%E6%9D%91%E9%87%8C%E6%96%87%E5%AD%97%E5%B7%B7%E4%B8%AD%E8%8B%B1%E5%B0%8D%E7%85%A7.TXT' | iconv -f big5 -t utf-8 > /tmp/village.txt
# 路街中英對照（TXT，約 743KB，115/01/16 更新）
curl -sm 30 'https://www.post.gov.tw/post/download/%E4%B8%AD%E8%8B%B1%E6%96%87%E8%A1%97%E8%B7%AF%E5%90%8D%E7%A8%B1%E5%B0%8D%E7%85%A7%E6%AA%941130401.TXT' | iconv -f big5 -t utf-8 > /tmp/roads.txt
```

2026-12-30 重新下載核對：縣市鄉鎮 XML 55,902 bytes/371 筆（官方標示 109/06/12）；村里文字巷 TXT 227,259 bytes/8,369 行（官方標示 113/01/02）；路街 TXT 743,570 bytes/30,031 列（官方標示 115/01/16）。三個檔均 HTTP 200；路街檔為兩欄 CSV，村里檔是引號格式。組英文地址時順序反轉（英文由小到大）：路街拼音 + 鄉鎮拼音 + 縣市拼音 + 郵遞區號 + Taiwan (R.O.C.)。

```bash
grep '^中正路,' /tmp/roads.txt | head -5
# 村里檔是引號 CSV 格式（"中文名,""English Name"""），且不含縣市/鄉鎮前綴，用村里名本身查：
grep '^"大安里,"' /tmp/village.txt | head -3
```

## 資料特性（2026-09-12 全檔掃描）

- 路街檔 30,031 列、村里檔 8,369 列，格式皆良好（無缺譯、無亂碼）。
- 路街檔中文路名不含縣市前綴；本次重掃 30,031 列，重名路街有 21 組。村里檔 8,369 列，其中 220 列英文譯名用彎撇號（U+2019，如 San’an Vil.）；路街檔有 12 列英文欄含全形數字。

## 限制（要對使用者誠實說明）

- **完整 3+3 六碼投遞區段**：官方下載頁 2026-12-30 仍只列 Windows 版 3+3 郵遞區號應用系統（RAR，更新 115/09/30）與需申請的 Web Service；介面規格書列示更新 115/01/14，使用規範 115/04/14。沒有免登入的機讀全表；需要六碼時，導使用者到官方查詢頁 https://www.post.gov.tw 的「郵遞區號查詢」，本技能不要自己猜後三碼。
- 前 3 碼表是 103/12 版本；官方下載頁截至 2026-12-30 未列更新版，行政區整併後的邊界個案仍以官方查詢頁為準。
- 拼音是漢語拼音；護照用的威妥瑪或自訂拼法不在此表。

## 錯誤與失敗時的處理

- **亂碼**：TXT 檔忘了 iconv（Big5→UTF-8）；或反過來把 UTF-8 的 XML 檔也過了 iconv 轉壞。分工：.TXT/.txt=Big5 要轉，.xml=UTF-8 直接讀。
- **下載 404**：中華郵政改版時檔名會帶日期更新（如路街檔的 `1130401`）。回下載區總頁找最新檔名替換。
- **找不到的路名**：先查村里檔再查路街檔；都沒有就引導到官方中英對照查詢頁，不要翻譯充數。

## English summary

Taiwan postal codes (3-digit) and Chinese-to-English address transliteration (Hanyu Pinyin), keyless, from Chunghwa Post. Rechecked official download index and files 2026-12-30: the 3-digit table remains the 103/12 version (5,133 bytes, 67 nonempty lines; official listing date 104/01/22); coordinate XML has 371 entries. County/town XML has 371 entries, village TXT 8,369 rows (220 with U+2019 apostrophes), and road TXT 30,031 rows (21 repeated-name groups, 12 with full-width digits); their official listing dates are 109/06/12, 113/01/02 and 115/01/16. TXT files convert with `iconv -f big5 -t utf-8`; XML is UTF-8. The current download index lists a Windows 3+3 application updated 115/09/30 and a registered Web Service, but no free machine-readable full six-digit table. Use the official address query for six-digit codes; never guess.
