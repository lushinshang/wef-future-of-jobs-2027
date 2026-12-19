# WEF《2027 年未來就業報告》深度導讀

- **線上導讀**：https://lushinshang.github.io/wef-future-of-jobs-2027/
- **繁中核心譯文**：https://lushinshang.github.io/wef-future-of-jobs-2027/translation-zh.html
- **官方報告主頁**：https://www.weforum.org/publications/the-future-of-jobs-report-2027/
- **官方完整 PDF**：https://reports.weforum.org/docs/WEF_Future_of_Jobs_Report_2027.pdf

## 製作說明與模型分工

本導讀與譯文由 AI 模型協作完成，不是人類分析，也沒有經過人工逐句校稿：

- **主控統籌與互動設計**：統籌全文架構、撰寫導讀與譯文、製作 3 組動態 SVG 與互動式轉型路徑探索器。
- **Codex CLI**：查核外部媒體（經濟日報、TechNice）與平行研究（OECD、ILO、Brookings），執行總編輯事實審校並撰寫 2 則 LINE 分享文。
- **Claude Code（Opus）**：決定 `annual-report` 風格 preset 與 `ai-mentor-agents`／`is-mentor` 雙透鏡策略，執行總編輯去 AI 味與圖文審校並撰寫 3 則 LINE 分享文。
- **研究子代理（Flash）**：多工精讀 345 頁 PDF 第 1–6 章與附錄方法論，交叉核對數據並確認全書不含台灣單獨統計。
- **Image Generator**：繪製 16:9 社論年報風格 Hero 封面圖。

## 查證與推論邊界

1. 報告數據反映全球 55 個經濟體、28 個產業、1,568 家員額 500 人以上大型雇主對 2027–2032 年的預期，不含中小企業與非正式經濟。
2. 8,900 萬淨增為五大趨勢家族（約 +7,000 萬）與未歸因項目（+1,900 萬）加總結果；生成式與代理式 AI 單項僅淨增約 40 萬（+1,900 萬 vs -1,800 萬）。
3. 全書 345 頁檢索 `Taiwan`、`Taipei` 均為 0 筆，文中東亞區域數據（p.232）僅供鄰近區域參考，不能直接當成台灣現況。
