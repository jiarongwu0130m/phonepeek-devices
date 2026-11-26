# PhonePeek 機型清單

PhonePeek Chrome 擴充功能的線上機型清單。擴充功能每 12 小時會讀取：

```
https://raw.githubusercontent.com/jiarongwu0130m/phonepeek-devices/main/devices.json
```

## 新增機型

1. 編輯 `devices.json`，在 `devices` 加一筆，並放進 `groups` 對應的分組
2. **把 `version` 改成當天日期**（例如 `2027-03-15`），沒改的話不會生效
3. Commit 到 `main`，12 小時內所有安裝的擴充功能都會更新（設定頁按「立即檢查」可馬上更新）

`w` / `h` 是直向的 **CSS viewport**（不是實體解析度），可查 webmobilefirst.com、screensize.io，或用實機看 `window.innerWidth`。

| 欄位 | 說明 |
|---|---|
| `platform` | `ios`、`ipad`、`android` |
| `style` | `island`（動態島）、`notch`（瀏海）、`punch`（打孔鏡頭）、`home`（Home 鍵）、`tablet`、`plain` |
| `pad` / `radius` | 外框厚度 [上,右,下,左] 與圓角，可省略 |
| `legacy` | 舊 id → 新 id，下架機型時使用者設定會自動轉移 |
| `default` / `addOrder` | 預設機型、按「＋」時依序加入的機型 |

格式有任何錯誤，擴充功能會整份拒收、繼續用上次的清單，並在設定頁顯示錯誤。
