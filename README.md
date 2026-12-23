# Pulse

Rex 所有網站的私人即時數據報表。

- 網址：https://rexxy666.github.io/pulse/
- 數據：AgentCNS-hub（Supabase）的 `web_events`，網站經由 `web_ingest()` 寫入
- 權限：只有 `web_admins` 名單裡的帳號登入後讀得到；沒登入或別的帳號一筆都拿不到
- 統計：`web_dashboard(site, from, to)` 一次回傳所有數字；新事件用 Supabase Realtime 即時推送

## 接一個新網站

1. 在 AgentCNS-hub 的 `web_sites` 新增一列（id、名稱、網域、寫入金鑰的 sha256）
2. 把瘋狂賣客官網的 `src/lib/analytics.ts` 和 `src/pages/api/track.ts` 複製過去，`ANALYTICS_SITE` 設成新網站的 id
3. 報表上方就能切換到新網站

## 小虎評估作答

「瘋狂賣客網站」的「小虎評估作答」卡片直接讀 `web_events` 的 `eval_progress`（官網 `src/lib/eval-progress.ts` 送的），同一個 `run` 以最後一筆為準。預設藏起國外和來過 6 次以上的訪客。題目名稱在 `EVAL_FIELDS`，官網加題目時跟著加。
