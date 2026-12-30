# postal-address

台灣 3 碼郵遞區號查詢與地址英譯（漢語拼音對照）。免登入、免 API 金鑰。來源是中華郵政官網下載區。

- 官方下載頁：https://subservices.post.gov.tw/post/internet/Download/index.jsp?ID=220306（2026-12-30 重新檢視）。3 碼郵遞區號一覽表（各鄉鎮市區）仍為 103/12 版，官方列示更新日 104/01/22；另有經緯度 XML。
- 地址英譯三層對照：縣市鄉鎮（XML，109/06/12）、村里文字巷（TXT，113/01/02）、路街（TXT，115/01/16）。下載檔已於 2026-12-30 重新驗證可讀：分別有 371 筆、8,369 列與 30,031 列。
- TXT 檔是 Big5 編碼，處理前先 `iconv -f big5 -t utf-8`；XML 檔（縣市鄉鎮）是 UTF-8 直接讀，不要 iconv。
- 完整 3+3 六碼投遞區段目前只有 Windows 版應用程式（115/09/30）或註冊 Web Service，無免登入機讀全表；需要六碼時導到官方查詢頁，不要自行猜後三碼。

完整指令與錯誤處理請看 [SKILL.md](../../postal-address/SKILL.md)。

回功能表：[README](../../README.md)
