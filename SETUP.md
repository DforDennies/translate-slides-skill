# Google Slides 自動翻譯 — 環境設定 SOP

> 透過 Claude Code + Chrome DevTools MCP，自動將 Google 簡報的繁體中文文案替換為商務日文（或其他語言），保留原始排版、字體、顏色。

---

## 前置條件

| 項目 | 說明 |
|------|------|
| 作業系統 | macOS / Windows / Linux 皆可 |
| Chrome 瀏覽器 | 已安裝，版本 120+ |
| Node.js | 已安裝，版本 18+（[下載](https://nodejs.org/)） |
| Claude Code | 已安裝並可正常使用 |
| Google 帳號 | 對目標簡報有**編輯權限** |

### 確認 Node.js 已安裝

```bash
node --version   # 應顯示 v18.x 或更高
npm --version    # 應顯示 9.x 或更高
```

如果沒有，到 https://nodejs.org/ 下載 LTS 版本安裝。

---

## Step 1：設定 Chrome 遠端偵錯模式

Claude Code 需要透過 Chrome DevTools Protocol 操控瀏覽器，因此 Chrome 必須以遠端偵錯模式啟動。

### macOS

**方法 A：終端機指令（推薦）**

```bash
# 先關閉所有 Chrome 視窗，然後執行：
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
```

**方法 B：建立捷徑（方便日常使用）**

1. 打開「自動操作」(Automator)
2. 新增「應用程式」
3. 加入「執行 Shell 指令碼」，貼上：
   ```bash
   /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 &
   ```
4. 儲存到桌面，命名為「Chrome Debug」
5. 以後雙擊這個圖示就能啟動

### Windows

```powershell
# 先關閉所有 Chrome 視窗，然後在 PowerShell 執行：
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

或在桌面建立捷徑：
1. 右鍵 Chrome 捷徑 → 內容
2. 在「目標」欄位最後加上 ` --remote-debugging-port=9222`
3. 確定

### 驗證是否成功

Chrome 啟動後，在瀏覽器輸入：
```
http://localhost:9222/json
```
如果看到 JSON 資料，代表遠端偵錯模式已啟用。

> **注意**：每次使用前都要確保 Chrome 是用這個方式啟動的。如果 Chrome 已經在普通模式下運行，需要先全部關閉再用偵錯模式重新開啟。

---

## Step 2：安裝 Chrome DevTools MCP Server

在 Claude Code 的設定中加入 MCP Server。

### 方法：編輯設定檔

```bash
# 打開 Claude Code 設定
claude config
```

或直接編輯設定檔：

```bash
# 全域設定（推薦，所有專案都能用）
vim ~/.claude/settings.json
```

在 `mcpServers` 區塊中加入：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["@anthropic-ai/chrome-devtools-mcp@latest"]
    }
  }
}
```

如果檔案已有其他 MCP Server，只要在 `mcpServers` 物件內新增 `"chrome-devtools"` 那段即可。

### 驗證 MCP 連線

1. 確認 Chrome 已用偵錯模式啟動
2. 開啟 Claude Code
3. 輸入：「幫我列出目前 Chrome 開啟的分頁」
4. 如果 Claude 能回覆分頁清單，代表連線成功

---

## Step 3：確認 Google 帳號權限

### 簡報編輯權限
- 確認你的 Google 帳號對目標簡報有「編輯者」權限
- 在 Chrome 偵錯模式中登入該 Google 帳號

### Apps Script 權限（重要）
- 公司 Workspace 帳號的管理員**可能限制了 Apps Script 建立權限**
- 測試方式：打開任一 Google 簡報 → 擴充功能 → Apps Script
  - 如果能正常開啟編輯器 → OK
  - 如果出現「無法建立指令碼」錯誤 → 需請 IT 管理員開通權限

如果公司帳號無法使用 Apps Script：
1. 請簡報擁有者將簡報分享給你的**個人 Gmail**
2. 用個人 Gmail 登入 Chrome 偵錯模式
3. 再執行翻譯

---

## Step 4：執行翻譯

環境設定完成後，使用流程很簡單：

### 4.1 啟動環境
```
1. 用偵錯模式啟動 Chrome
2. 在 Chrome 中登入 Google 帳號
3. 開啟 Claude Code
```

### 4.2 下指令
把簡報 URL 貼給 Claude Code，說明翻譯需求：

```
請幫我把這份 Google 簡報的繁體中文翻譯成商務日文，保留數據和排版：
https://docs.google.com/presentation/d/xxxxx/edit
```

### 4.3 等待執行
Claude 會自動：
1. 開啟簡報
2. 掃描所有文字
3. 透過 Apps Script 執行文字替換
4. 可能跑 2-4 輪以涵蓋所有文案
5. 完成後截圖確認

### 4.4 人工校對
自動翻譯完成後，建議：
- 瀏覽每一頁確認翻譯品質
- 檢查專有名詞是否正確
- 確認排版沒有跑掉（文字過長可能溢出文字框）

---

## 常見問題

### Q: Chrome DevTools MCP 連不上？
```
A: 確認以下幾點：
   1. Chrome 確實是用 --remote-debugging-port=9222 啟動的
   2. 沒有其他 Chrome instance 佔用 profile
   3. 重啟 Claude Code 試試
   4. 執行 `pkill -f chrome-devtools-mcp` 釋放佔用
```

### Q: Apps Script 執行時要求授權？
```
A: 正常現象。Claude 會自動點擊授權流程。
   如果卡住，手動操作：
   審查權限 → 選擇帳號 → 進階 → 前往(不安全) → 允許
```

### Q: 翻譯後部分文字跑版？
```
A: 日文通常比中文長 10-20%，某些文字框可能會溢出。
   解法：手動縮小字體或調整文字框大小。
```

### Q: 想翻譯成其他語言（英文、韓文等）？
```
A: 對 Claude 說明目標語言即可，例如：
   「請翻譯成商務英文」
   流程完全一樣，只是翻譯內容不同。
```

### Q: 不想翻譯某些文字（品牌名、數據等）？
```
A: 事先告知 Claude 保護清單，例如：
   「DUO、Threads、Kolr 這些品牌名不要翻譯」
```

---

## 環境設定 Checklist

使用前逐一確認：

- [ ] Node.js 18+ 已安裝
- [ ] Chrome 已用 `--remote-debugging-port=9222` 啟動
- [ ] `localhost:9222/json` 有回應
- [ ] Claude Code settings.json 已加入 chrome-devtools MCP
- [ ] Chrome 已登入有簡報編輯權限的 Google 帳號
- [ ] 該帳號可以開啟 Apps Script（擴充功能 → Apps Script）

全部打勾即可開始使用。

---

*最後更新：2026-05-12*
