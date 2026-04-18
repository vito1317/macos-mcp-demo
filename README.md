# macOS MCP Demo

這是一個使用 **macOS Control MCP** 自動化建立並上傳到 GitHub 的示範專案。

## 功能
- 使用 `terminal_execute` 執行 git / gh 指令
- 使用 `window_focus` 切換應用程式
- 使用 `screenshot` 截圖驗證結果

## 建立流程
1. 本地建立專案資料夾
2. `git init` 初始化
3. `gh repo create` 建立遠端儲存庫
4. `git push` 上傳程式碼
