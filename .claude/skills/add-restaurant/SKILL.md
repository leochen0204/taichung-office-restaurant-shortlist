---
name: add-restaurant
description: 新增餐廳到口袋名單。使用者給店名（可多間）時，用 Google Maps 查正式店名，依類別寫進 README.md。
---

1. 用 playwriter 新建 session，開 https://www.google.com/maps?hl=zh-TW。
2. 用搜尋框（`input[name="q"]`）輸入「店名 台中」按 Enter，不要用 goto 換網址（分頁會被關掉）。
3. 若出現結果列表，點第一筆；讀 `h1.DUwDvf` 當正式店名。
4. 依 README 現有類別放進對應的 `##` 標題；沒有合適類別就先問使用者。
5. 連結格式：`https://www.google.com/maps/search/?api=1&query=<正式店名>`。
6. 做完刪掉自己開的 session。只讀取，不登入、不留評論。
