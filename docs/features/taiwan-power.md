# taiwan-power

台電今日系統供需狀況（目前用電、預估尖峰、備轉容量率、供電燈號）。免金鑰。

- 來源：https://service.taipower.com.tw/data/opendata/apply/file/d006020/001.json（2026-12-31 重新驗證，4 個 records；主站 www 會 403，務必走 service 主機）
- records 4 段：目前用電/使用率、今日預估（含燈號）、昨日實績、即時尖峰
- 實測（115.12.31 19:10）：目前用電 2,885.0 萬瓩、使用率 85%、預估尖峰 3,048.1 萬瓩、備轉率 31.35% 綠燈；值會更新，回答時仍以現抓資料為準。
- 燈號：G 綠 ≥10% / Y 黃 6-10% / O 橘 <6% / R 紅 / B 黑；單位萬瓩（=10 MW）
- success 是字串；publish_time 民國年、real_hr_peak_time 西元並存

完整步驟請看 [SKILL.md](../../taiwan-power/SKILL.md)。

回功能表：[README](../../README.md)
