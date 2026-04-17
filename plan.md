# 互助點擊 Telegram Bot 計畫

## Why（為什麼要做）

網路上有很多活動需要分享連結給別人點擊才算完成，例如 MOMO 每日簽到可以在分享後讓朋友協助點擊領取 MOMO 幣。但並非每個人都有足夠的朋友可以互助，因此設計這款工具，讓網路上的陌生人也能互相幫助完成需要點擊的任務。

---

## What（核心功能）

### 基本流程

```text
請求者 → 提交連結給 Bot → Bot 建立轉址連結
協助者 → 向 Bot 領取任務 → 點擊轉址連結 → 標記完成
請求者 → 確認是否真的完成 → 給予回饋
```

### 功能清單

1. **連結提交與儲存**
   - 請求者傳送原始連結給 Bot
   - Bot 產生唯一的轉址短網址（用於追蹤點擊）
   - 設定任務標題、分類、過期時間

2. **點擊追蹤（轉址機制）**
   - 協助者透過 Bot 產生的短網址點擊
   - 後端記錄：點擊時間、是否為唯一點擊（防刷）
   - 轉址後導向原始連結

3. **任務媒合**
   - 協助者主動向 Bot 索取待協助任務
   - 可依分類篩選（MOMO、蝦皮、其他平台）
   - 顯示任務描述、預計難度、所需動作說明

4. **完成標記**
   - 協助者點擊後可標記「已協助完成」
   - 請求者收到通知後可標記「確認完成」或「未完成」

5. **點數系統**
   - 新用戶獲得初始點數（10 點）
   - 提交任務扣 1 點
   - 協助他人確認完成後加 1 點
   - 點數歸零時無法提交新任務（需先協助他人賺取點數）
   - 每日簽到可獲得 1 點（未來功能）

6. **信用評分機制**
   - 每位用戶有信用分數（預設 100 分）
   - 協助後被標記「未完成」扣信用分
   - 信用分過低觸發停權（低於 60 分警告，低於 40 分暫停）
   - 申訴機制（人工審核）

7. **檢舉與防詐騙**
   - 用戶可檢舉可疑連結
   - 高檢舉數量自動下架並通知管理員
   - 黑名單域名機制（禁止已知惡意域名）

---

## How（技術設計）

### 技術選型

| 層級 | 技術 |
| ---- | ---- |
| 執行環境 | Cloudflare Workers (TypeScript) |
| Bot 框架 | grammY（支援 edge runtime） |
| 資料庫 | Cloudflare D1（SQLite 相容） |
| 快取 / 限流 | Cloudflare KV |
| 短網址服務 | Workers 路由（同一個 Worker 處理） |
| 訊息佇列 | Cloudflare Queues（非同步通知） |
| 部署 | Wrangler CLI |

**選用 Cloudflare 的理由：**

- Workers + D1 + KV 整合在同一平台，無需管理伺服器
- 免費方案足夠 MVP 使用（Workers 10 萬次/天、D1 500MB）
- 轉址服務與 Bot webhook 同一個 Worker，架構簡單
- 全球 CDN 邊緣節點，轉址延遲極低

### 資料庫設計（D1 / SQLite）

```sql
-- 用戶表
CREATE TABLE users (
  id           INTEGER PRIMARY KEY,  -- Telegram user_id
  username     TEXT,
  points       INTEGER DEFAULT 10,
  credit_score INTEGER DEFAULT 100,
  is_banned    INTEGER DEFAULT 0,    -- SQLite 無 BOOLEAN，用 0/1
  created_at   TEXT DEFAULT (datetime('now'))
);

-- 任務表
CREATE TABLE tasks (
  id           TEXT PRIMARY KEY,     -- nanoid 產生的短 ID
  requester_id INTEGER REFERENCES users(id),
  title        TEXT NOT NULL,
  original_url TEXT NOT NULL,
  short_code   TEXT UNIQUE NOT NULL, -- 轉址用的短碼
  category     TEXT,                 -- momo, shopee, other
  description  TEXT,
  need_login   INTEGER DEFAULT 0,    -- 是否需要登入帳號才能協助
  status       TEXT DEFAULT 'open',  -- open, completed, expired, removed
  expires_at   TEXT,
  created_at   TEXT DEFAULT (datetime('now'))
);

-- 協助記錄表
CREATE TABLE help_records (
  id             TEXT PRIMARY KEY,
  task_id        TEXT REFERENCES tasks(id),
  helper_id      INTEGER REFERENCES users(id),
  clicked_at     TEXT,
  marked_done_at TEXT,
  confirmed_at   TEXT,
  status         TEXT DEFAULT 'pending', -- pending, confirmed, rejected
  ip_hash        TEXT                    -- 防刷，hash 後儲存
);

-- 點數交易記錄
CREATE TABLE point_transactions (
  id         TEXT PRIMARY KEY,
  user_id    INTEGER REFERENCES users(id),
  delta      INTEGER,   -- 正數加點，負數扣點
  reason     TEXT,      -- submit_task | help_confirmed | daily_bonus | refund
  ref_id     TEXT,      -- 關聯的 task id 或 help_record id
  created_at TEXT DEFAULT (datetime('now'))
);

-- 檢舉記錄
CREATE TABLE reports (
  id          TEXT PRIMARY KEY,
  reporter_id INTEGER REFERENCES users(id),
  task_id     TEXT REFERENCES tasks(id),
  reason      TEXT,
  created_at  TEXT DEFAULT (datetime('now'))
);

-- 黑名單域名
CREATE TABLE blocked_domains (
  domain     TEXT PRIMARY KEY,
  added_by   INTEGER,
  added_at   TEXT DEFAULT (datetime('now'))
);
```

### Bot 指令設計

| 指令 | 說明 |
| ---- | ---- |
| `/start` | 註冊並顯示歡迎訊息、目前點數 |
| `/submit` | 提交新的協助請求（進入引導流程） |
| `/gethelp` | 領取一個待協助的任務 |
| `/mytasks` | 查看自己提交的任務狀態 |
| `/myhelps` | 查看自己協助過的記錄 |
| `/points` | 查看點數餘額與交易記錄 |
| `/credit` | 查看信用評分 |
| `/report` | 檢舉可疑任務 |
| `/leaderboard` | 查看協助排行榜 |

### 任務提交流程（grammY Conversation）

```text
1. 用戶輸入 /submit
2. 檢查點數是否 ≥ 1，不足則提示先協助他人
3. Bot 詢問：請貼上需要協助點擊的連結
4. 驗證 URL 格式 + 黑名單域名檢查
5. Bot 詢問：請簡短描述這個活動（例如：MOMO 每日簽到）
6. Bot 詢問：選擇分類 [MOMO / 蝦皮 / 其他]
7. Bot 詢問：是否需要登入帳號才能協助？[是 / 否]
8. Bot 確認：扣除 1 點，確認提交？
9. 扣點 → 建立任務 → 產生 short_code → 回傳確認訊息
```

### 轉址短網址機制

```http
GET /r/{short_code}
  → 從 D1 查詢 short_code 對應的 task
  → 以 IP + UA hash 檢查 KV 是否 24 小時內重複點擊
  → 寫入 click log 到 D1
  → 302 redirect 到 original_url
```

### 點數流向

```text
提交任務：請求者 -1 點
                ↓ 任務過期未完成 → 退還 1 點
協助完成後請求者確認：協助者 +1 點
協助完成後請求者標記未完成：信用分 -5 分（協助者），不退點給請求者
```

---

## 待決策事項

| 問題 | 決策 |
| ---- | ---- |
| 點數初始值 | 10 點 |
| 提交消耗點數 | -1 點（固定） |
| 協助確認獲得點數 | +1 點（固定） |
| 是否需要登入帳號的任務 | 支援，提交時標記，協助者可自行判斷是否接單 |
| 廣告增點 | 初期不做，先驗證需求 |
| 是否開放群組使用 | 初期僅私聊 |

---

## 開發里程碑

### Phase 1 — MVP（核心功能）

- [ ] 用戶註冊（`/start`）
- [ ] 提交任務（`/submit`）
- [ ] 領取並點擊任務（`/gethelp` + 轉址）
- [ ] 標記完成（雙方確認）
- [ ] 點數扣給邏輯
- [ ] D1 資料庫 schema 建立與 migration

### Phase 2 — 完善機制

- [ ] 信用評分系統
- [ ] 停權機制
- [ ] 檢舉功能
- [ ] 黑名單域名過濾（SSRF 防護）
- [ ] 任務過期自動退點（Cloudflare Cron Triggers）

### Phase 3 — 體驗優化

- [ ] 分類篩選
- [ ] 排行榜
- [ ] 每日簽到點數
- [ ] 管理員指令（下架任務、解除停權）

---

## 注意事項與邊界情況

- 協助者標記完成 ≠ 實際完成（活動可能需要登入帳號）
- 請求者標記未完成 ≠ 實際未完成（可能誤操作）
- 設計上秉持正向信任原則，以雙方標記為準做紀錄
- 技術上無法驗證點擊是否真正完成活動，僅能追蹤連結是否被點擊
- 轉址服務需防止 SSRF（禁止 localhost、內網 IP、file:// 等 scheme）
- D1 不支援原生 UUID，改用 nanoid 在應用層產生短 ID
- 不做相同 URL 的重複提交偵測：同一個 URL 可能因登入狀態不同而行為不同，且連結本身常帶有請求者的個人 token，URL 相同不等於任務重複


---

## 設計決策記錄

### 是否只先針對 MOMO 簽到實作？

**決策：技術做通用版，行銷從 MOMO 切入。**

分析：

- 通用架構與 MOMO 專版在技術上幾乎相同，差別只在分類標籤與域名辨識規則
- 專做 MOMO 的風險：若 MOMO 改變分享機制，整個 Bot 就失去意義
- 建議策略：預設分類包含 MOMO、蝦皮、其他；初期在 MOMO 相關社群推廣，取得第一批種子用戶；架構上不綁死任何平台

### 自動辨識分享文字中的 URL

**決策：支援，這是核心 UX 優化，列入 MVP。**

分析：

- 用戶的自然行為是「複製整段分享訊息再貼給 Bot」，強迫逐步輸入是不必要的摩擦
- Bot 收到訊息後自動提取 URL、將其餘文字作為預設描述、根據域名推斷分類
- 省略多個步驟，流程從 9 步簡化為 3 步

更新後的提交流程：

```text
1. 用戶直接貼上整段分享文字（或純 URL）
2. Bot 自動提取 URL，辨識域名推斷分類（momoshop → MOMO）
3. Bot 詢問：是否需要登入帳號才能協助？[是 / 否]
4. Bot 預覽確認：顯示描述、分類、扣 1 點，確認提交？
5. 扣點 → 建立任務 → 回傳確認訊息
```

域名分類對應規則（初版）：

| 域名關鍵字 | 自動分類 |
| --------- | -------- |
| `momoshop.com.tw` | MOMO |
| `shopee.tw` / `shp.ee` | 蝦皮 |
| 其他 | 其他 |

### 新任務通知

**決策：Phase 2 加入，採用「認領鎖定」機制，通知為可選。**

分析：

- 若廣播通知所有人，多人同時接受同一任務會造成重複點擊浪費，且點數/信用分計算複雜
- 解法：任務被領取後進入「鎖定中」狀態（例如 30 分鐘），期間其他人無法接取同一任務；逾時未完成則自動釋放回 `open`
- 通知機制設計為 opt-in（用戶主動開啟），並加入分類篩選（只接收 MOMO 相關任務通知），避免騷擾

任務狀態補充：

```text
open → claimed（被領取，鎖定 30 分鐘）→ helper_done（協助者標記完成）→ confirmed / rejected
                ↓ 逾時未處理
              open（重新釋放）
```

### TMA（Telegram Mini App）

**決策：不在 MVP 範圍，列入 Phase 3 評估。**

分析：

- Bot 指令足以完成 MVP 的核心流程（提交、領取、確認）
- TMA 適合「瀏覽所有任務」、「視覺化管理」等體驗提升場景
- Cloudflare Pages 可以托管 TMA 靜態頁面，技術上與現有架構整合容易
- 待 MVP 驗證有足夠用戶後再投入開發

### 是否保留點數系統

**決策：保留，這是維持供需平衡的核心機制。**

分析：

- 沒有點數約束，用戶的理性選擇是「只提交、不協助」——對個人成本為零
- 點數讓協助行為產生實質回報，形成正向循環（協助 → 賺點 → 可提交）
- 初始 10 點讓新用戶立刻體驗到提交功能，降低第一步的門檻
- 若未來用戶規模夠大、社群文化建立後，可以考慮調整點數比例，但機制本身應保留
