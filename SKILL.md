---
name: translate-slides
description: "Google Slides 自動翻譯 — 環境檢查 + 掃描原文 + LLM 翻譯 + GAS 替換 + 驗證迴圈。保留排版/字體/顏色。"
argument-hint: "<Google Slides URL> [--lang ja|en|ko] [--dry-run]"
version: "1.0.0"
user-invocable: true
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, ToolSearch, Agent, mcp__chrome-devtools__list_pages, mcp__chrome-devtools__select_page, mcp__chrome-devtools__navigate_page, mcp__chrome-devtools__take_screenshot, mcp__chrome-devtools__take_snapshot, mcp__chrome-devtools__evaluate_script, mcp__chrome-devtools__click, mcp__chrome-devtools__press_key, mcp__chrome-devtools__fill, mcp__chrome-devtools__wait_for
---

# /translate-slides — Google Slides 自動翻譯

## 觸發條件

- `/translate-slides <URL>` — 翻譯整份簡報（預設繁中→商務日文）
- `/translate-slides <URL> --lang en` — 翻譯成英文
- `/translate-slides <URL> --dry-run` — 只掃描預覽，不執行替換

## 支援語言

| 代碼 | 目標語言 | 語氣 |
|------|---------|------|
| `ja` | 日文（預設） | 商務敬體 |
| `en` | 英文 | Professional business |
| `ko` | 韓文 | 비즈니스 존댓말 |
| `zh-cn` | 簡體中文 | 商務書面語 |

---

## Phase 0：環境預檢（Preflight）

**在做任何事之前，必須依序完成以下檢查。任一項失敗就停下來幫用戶解決。**

### Check 0：偵測執行環境

先判斷用戶是在哪個環境使用 Claude Code：

```
檢查方式：
1. 嘗試呼叫 mcp__chrome-devtools__list_pages
2. 如果 tool 存在 → CLI 環境（有 MCP），跳到 Check 1
3. 如果 tool 不存在 → 可能是 Cowork / Web 環境，進入 Check 0a
```

### Check 0a：Cowork 環境 — 引導安裝 Claude in Chrome

如果在 Cowork（claude.ai/code）環境且沒有 Chrome DevTools MCP：

```
你目前在 Cowork 環境，需要安裝「Claude in Chrome」擴充功能才能操作 Google Slides。

請依序操作：

1️⃣ 安裝 Claude in Chrome 擴充功能
   → Chrome Web Store 搜尋「Claude in Chrome」或到 https://chromewebstore.google.com 搜尋安裝
   → 安裝後 Chrome 右上角會出現 Claude 圖示

2️⃣ 啟用 Chrome 遠端偵錯
   → 關閉所有 Chrome 視窗
   → macOS：終端機執行
     /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
   → Windows：PowerShell 執行
     & "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

3️⃣ 確認連線
   → 在 Chrome 網址列輸入 http://localhost:9222/json
   → 看到 JSON 資料就表示成功

完成後告訴我，我會繼續檢查。
```

**驗證 Claude in Chrome 是否就緒：**
- 嘗試呼叫 `mcp__chrome-devtools__list_pages`
- **成功** → 繼續 Check 1
- **仍然失敗** → 再次確認：
  ```
  請確認以下幾點：
  1. Chrome 是否用 --remote-debugging-port=9222 啟動？
  2. Claude in Chrome 擴充功能是否已安裝並啟用？
  3. 試試重啟 Chrome 和 Claude Code
  
  如果公司網路限制安裝擴充功能，請改用 Claude Code CLI（終端機版本）。
  安裝方式：npm install -g @anthropic-ai/claude-code
  ```

### Check 1：Chrome DevTools MCP 是否可用

```
嘗試呼叫 mcp__chrome-devtools__list_pages
```

- **成功** → 繼續 Check 2
- **失敗（tool not found）** → 進入 [Fix A: 安裝 MCP](#fix-a-安裝-mcp)
- **失敗（connection error）** → 進入 [Fix B: 啟動 Chrome](#fix-b-啟動-chrome)

#### Fix A: 安裝 MCP

```
Chrome DevTools MCP 未安裝。

CLI 用戶：請在 Claude Code settings.json 加入：
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["@anthropic-ai/chrome-devtools-mcp@latest"]
    }
  }
}

Cowork 用戶：請先完成 Check 0a 的步驟。

設定完成後重啟 Claude Code。
```

#### Fix B: 啟動 Chrome

```
Chrome 未以遠端偵錯模式啟動。

請先關閉所有 Chrome 視窗，然後：
  macOS：  /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222
  Windows：& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222

啟動後告訴我。
```

### Check 2：Chrome 是否可連線

```
呼叫 mcp__chrome-devtools__list_pages，確認回傳頁面列表
```

- **成功（有頁面列表）** → 繼續 Check 3
- **失敗（browser not running）** → 進入 [Fix B: 啟動 Chrome](#fix-b-啟動-chrome)

### Check 3：Google 帳號是否已登入

```
1. navigate_page 到目標簡報 URL
2. take_screenshot 確認是否顯示簡報內容（而非登入頁面）
```

- **看到簡報內容** → 繼續 Check 4
- **看到登入頁面** → 告知用戶：「請在 Chrome 中登入有簡報編輯權限的 Google 帳號，登入後告訴我。」
- **看到「需要存取權」** → 告知用戶：「你的帳號沒有這份簡報的編輯權限，請請簡報擁有者分享編輯權限給你。」

### Check 4：Apps Script 是否可用

```
1. 在簡報中點擊「擴充功能」→「Apps Script」
2. 等待 Apps Script 編輯器開啟
3. take_screenshot 確認
```

- **成功開啟編輯器** → 環境就緒，進入 Phase 1
- **出現「無法建立指令碼」錯誤** → 告知用戶：
  ```
  你的 Google Workspace 帳號限制了 Apps Script 建立權限。
  解法：
  1. 請 IT 管理員為你開通 Apps Script 權限
  2. 或把簡報分享（編輯權限）給個人 Gmail 帳號，用個人帳號操作
  ```

### 預檢通過後的訊息

```
環境檢查全部通過：
  執行環境：CLI / Cowork ✓
  Chrome DevTools MCP ✓
  Chrome 遠端偵錯 ✓
  Google 帳號已登入 ✓
  Apps Script 可用 ✓

開始翻譯：[簡報標題]
目標語言：商務日文
共 N 頁投影片
```

---

## Phase 1：掃描（Scan）

### 1.1 注入掃描腳本

透過 Apps Script 編輯器注入並執行以下 GAS 腳本：

```javascript
// scanAllText() — 取出所有含文字的元素
function scanAllText() {
  var presentation = SlidesApp.getActivePresentation();
  var slides = presentation.getSlides();
  var results = [];
  
  slides.forEach(function(slide, index) {
    var pageElements = slide.getPageElements();
    pageElements.forEach(function(element) {
      var type = element.getPageElementType();
      var texts = [];
      
      if (type === SlidesApp.PageElementType.SHAPE) {
        try { texts.push(element.asShape().getText().asString()); } catch(e) {}
      } else if (type === SlidesApp.PageElementType.TABLE) {
        var table = element.asTable();
        for (var r = 0; r < table.getNumRows(); r++) {
          for (var c = 0; c < table.getNumColumns(); c++) {
            try { texts.push(table.getCell(r, c).getText().asString()); } catch(e) {}
          }
        }
      } else if (type === SlidesApp.PageElementType.GROUP) {
        element.asGroup().getChildren().forEach(function(child) {
          if (child.getPageElementType() === SlidesApp.PageElementType.SHAPE) {
            try { texts.push(child.asShape().getText().asString()); } catch(e) {}
          }
        });
      }
      
      texts.forEach(function(t) {
        if (t.trim().length > 0) {
          results.push({slide: index + 1, text: t.trim()});
        }
      });
    });
  });
  
  Logger.log(JSON.stringify(results));
}
```

### 1.2 解析掃描結果

從 Apps Script 執行記錄中取得 JSON，過濾出需要翻譯的文字：

**判斷規則：含有源語言字元的文字才需要翻譯**

| 源語言 | 正規表達式 |
|--------|-----------|
| 繁體中文 | `/[\u4e00-\u9fff]/` |
| 日文 | `/[\u3040-\u309f\u30a0-\u30ff]/` |
| 韓文 | `/[\uac00-\ud7af]/` |

**保護清單（不翻譯）：**
- 純數字、日期、百分比
- 品牌名（Kolr, DUO, Threads 等）
- 已經是目標語言的文字
- emoji

### 1.3 輸出掃描摘要

```
掃描完成：
  總文字區塊：45 個
  需要翻譯：32 個
  已是目標語言：8 個
  純數據/符號：5 個

按投影片分布：
  Slide 1: 2 個區塊
  Slide 2: 8 個區塊
  ...
```

如果是 `--dry-run` 模式，到此結束，顯示所有待翻譯文字的預覽。

---

## Phase 2：翻譯（Translate）

### 2.1 建立翻譯對照表

用掃描結果的**精確原文**當 key（避免空白/字元不匹配問題）。

**分類處理：**

| 文字長度 | 處理方式 |
|---------|---------|
| > 50 字（長段落） | 整段翻譯，指令：保留數字/emoji/品牌名 |
| 5-50 字（中短語） | 批次翻譯，每批 10-15 條 |
| < 5 字（術語） | 先查 glossary，沒有才翻譯 |

**翻譯指令模板：**

```
你是專業的商務{目標語言}翻譯。請將以下文案翻譯成{目標語言}。

規則：
1. 使用商務{敬體/正式}語氣
2. 保留所有數字、百分比、日期原樣
3. 保留品牌名不翻譯：{保護清單}
4. 保留 emoji 原樣
5. 翻譯後長度盡量接近原文（避免文字框溢出）
6. 回傳 JSON array：[["原文1", "譯文1"], ["原文2", "譯文2"], ...]

待翻譯文案：
{texts}
```

### 2.2 Glossary 機制

檢查是否存在 glossary 檔案：

```
${CLAUDE_SKILL_DIR}/glossary/zh-ja.yaml   # 繁中→日文
${CLAUDE_SKILL_DIR}/glossary/zh-en.yaml   # 繁中→英文
${CLAUDE_SKILL_DIR}/glossary/zh-ko.yaml   # 繁中→韓文
```

Glossary 格式：
```yaml
# 術語對照表 — 優先使用這些翻譯
爆文: バズ投稿
開箱文: レビュー投稿
議題文: 議題型投稿
轉發: 転送
分享: シェア
按讚: いいね
點閱: インプレッション
留言: コメント
貼文: 投稿
```

用戶可以自行擴充。Glossary 中的術語會被直接套用，不再送 LLM 翻譯。

### 2.3 衝突檢測

翻譯對照表建立後，執行衝突檢測：

1. **子字串衝突**：如果 key A 是 key B 的子字串，確認 B 排在 A 前面（longest-first）
2. **交叉污染**：如果 value A 包含 key B 的子字串，標記警告
3. **日文「的」保護**：如果源文含「效果的」「積極的」「自發的」等 `X的` 結構，確保不會被「的」→「の」的短替換破壞

### 2.4 排序

```
所有 pairs 按 key 長度降序排列（longest-first）
```

---

## Phase 3：執行（Apply）

### 3.1 生成 GAS 替換腳本

將翻譯對照表轉成 GAS 腳本：

```javascript
function translateSlides() {
  var presentation = SlidesApp.getActivePresentation();
  var slides = presentation.getSlides();
  
  // pairs 已按 key 長度降序排列
  var pairs = [
    ["最長的原文...", "翻譯結果..."],
    ["較短的原文", "翻譯結果"],
    // ...
  ];

  function replaceInText(textRange) {
    var text = textRange.asString();
    for (var i = 0; i < pairs.length; i++) {
      if (text.indexOf(pairs[i][0]) !== -1) {
        textRange.replaceAllText(pairs[i][0], pairs[i][1]);
        text = textRange.asString(); // refresh
      }
    }
  }

  slides.forEach(function(slide, index) {
    Logger.log("Processing slide " + (index + 1) + "...");
    var pageElements = slide.getPageElements();
    pageElements.forEach(function(element) {
      var type = element.getPageElementType();
      if (type === SlidesApp.PageElementType.SHAPE) {
        try { replaceInText(element.asShape().getText()); } catch(e) {}
      } else if (type === SlidesApp.PageElementType.TABLE) {
        var table = element.asTable();
        for (var r = 0; r < table.getNumRows(); r++) {
          for (var c = 0; c < table.getNumColumns(); c++) {
            try { replaceInText(table.getCell(r, c).getText()); } catch(e) {}
          }
        }
      } else if (type === SlidesApp.PageElementType.GROUP) {
        element.asGroup().getChildren().forEach(function(child) {
          if (child.getPageElementType() === SlidesApp.PageElementType.SHAPE) {
            try { replaceInText(child.asShape().getText()); } catch(e) {}
          }
        });
      }
    });
  });
  Logger.log("Translation complete!");
}
```

### 3.2 注入並執行

透過 Chrome DevTools MCP 操作 Apps Script 編輯器：

1. 用 `evaluate_script` + Monaco API 設定代碼（`window.monaco.editor.getModels()[0].setValue(code)`）
2. 點擊「儲存」按鈕
3. 確認函式名稱已出現在下拉選單
4. 點擊「執行」
5. 如果出現授權對話框 → 點擊「審查權限」→ 完成授權流程
6. 等待執行記錄顯示「Translation complete!」

### 3.3 GAS 代碼長度限制

如果翻譯對照表過大（>100 pairs），分批執行：
- 每批最多 80 pairs
- 按 slide 分組，減少遍歷次數

---

## Phase 4：驗證（Verify）

### 4.1 重新掃描

執行完 Apply 後，再跑一次 Phase 1 的掃描腳本，取得當前所有文字。

### 4.2 計算殘留

過濾出仍包含源語言字元的文字區塊。

### 4.3 判斷是否需要再跑

| 殘留數量 | 動作 |
|---------|------|
| 0 | 完成！進入 Phase 5 |
| 1-10 | 自動生成補丁 pairs，再跑一輪 Apply（最多迴圈 5 次） |
| > 10 | 分析殘留模式，重新翻譯未匹配的文字，再跑一輪 |

### 4.4 補丁生成

對每個殘留文字區塊：
1. 用掃描結果的精確文字當 key
2. 送 LLM 翻譯（包含上下文：slide 編號、周圍已翻譯的文字）
3. 加入補丁 pairs

### 4.5 常見殘留模式及修復

| 模式 | 原因 | 修復 |
|------|------|------|
| `効果のに` | 「的」→「の」破壞了「効果的に」 | 加入修正 pair：`効果のに` → `効果的に` |
| 半翻半中 | 長句空白不匹配 | 用殘留的精確文字重新建 pair |
| 圖表內文字 | 圖表是圖片，非文字 | 跳過，告知用戶需手動處理 |

---

## Phase 5：完成報告

### 5.1 截圖關鍵頁面

對每頁投影片 take_screenshot，快速瀏覽確認。

### 5.2 輸出報告

```
翻譯完成！

簡報：[標題]
語言：繁體中文 → 商務日文
頁數：15 頁
翻譯區塊：32 / 32（100%）
執行輪次：3 輪

各頁狀態：
  Slide 1: ✓ 全日文
  Slide 2: ✓ 全日文（Agenda）
  Slide 3: ✓ 全日文（プロジェクト概要）
  ...
  Slide 9: ⚠ 1 個圖片內文字無法替換

建議人工校對：
  - 檢查專有名詞翻譯是否正確
  - 確認文字框是否溢出（日文通常比中文長 10-20%）
  - 圖片/圖表內的文字需手動處理
```

---

## GAS 操作標準流程

每次需要在 Apps Script 中執行腳本時，遵循以下固定流程：

```
1. 從簡報點擊「擴充功能」→「Apps Script」（或直接 navigate 到已知的 script URL）
2. 等待 Apps Script 編輯器載入
3. evaluate_script 用 Monaco API 設定代碼
4. take_snapshot 找到「儲存」按鈕 → click
5. 等待「已儲存到雲端硬碟」出現
6. take_snapshot 確認函式名稱在下拉選單中
7. 找到「執行所選函式」按鈕 → click
8. 等待執行記錄顯示完成
9. 如果出現授權對話框 → evaluate_script 嘗試點擊，或提示用戶手動授權
```

**注意：**
- GAS 的 Shape 沒有 `getHasText()` 方法，一律用 `getPageElements()` + `asShape().getText()` + try-catch
- `replaceAllText` 保留原始格式（粗體、顏色、字體大小）
- 每次 `replaceAllText` 後要 `text = textRange.asString()` 刷新文字狀態
- Apps Script 分頁可能被用戶關閉，要能處理重新開啟的情況

---

## 錯誤處理

| 錯誤 | 處理 |
|------|------|
| MCP tool not found | 引導安裝：`設定 settings.json 加入 chrome-devtools MCP` |
| Chrome 連不上 | 引導啟動：`用 --remote-debugging-port=9222 啟動 Chrome` |
| 簡報無權限 | 請用戶分享編輯權限或用有權限的帳號 |
| Apps Script 被鎖 | 建議改用個人 Gmail |
| GAS 執行超時 | 分批處理（每批 5 頁） |
| 授權彈窗卡住 | 提示用戶手動完成授權 |
| Monaco API 不可用 | 等待頁面完全載入後重試 |
