---
title: 簡介
---

# 使用 Docusaurus 作為 Cursor AI 規則的單一真實來源

本知識庫展示如何使用 **Docusaurus** 作為 **架構決策記錄 (ADR)** 和 **Cursor AI 規則** 的中央管理中心，透過 **Cursor Config Sync** 擴充套件自動同步。

## 概要

| 項目 | 說明 |
|------|------|
| **Docusaurus 知識庫** | 集中管理 ADR 和規則的文檔網站 |
| **Cursor Config Sync** | 自動從 Git 同步規則的 VS Code 擴充套件 |
| **基於角色的配置** | 根據開發者角色自動分配不同的規則 |

## 解決的問題

- 規則分散在各個儲存庫 → 不一致且難以維護
- 手動同步規則 → 規則容易過時
- 無版本控制 → 無法追蹤規則變更
- 缺乏標準化 → 新員工不知道期望是什麼

## 設定步驟

1. **複製此儲存庫** 並根據需要調整規則
2. **寫入 ADR**: 在 `docs/01-adr/` 下記錄架構決策
3. **新增規則**: 在 `cursor-configs/[role]/rules/` 下建立 `.mdc` 檔案
4. **調整帳號與角色對應**: 編輯 `assignments.json` 分配規則給使用者
5. **安裝擴充套件**: 團隊成員安裝 [Cursor Config Sync](https://open-vsx.org/extension/KushalCodes/cursor-config-sync) 來自動同步規則

## 規則格式

使用最新的 `.mdc` frontmatter 格式：

```markdown
---
description: "規則的簡短說明"
alwaysApply: false
adr: ADR 的真實連結
---

# 規則標題

規則內容...
```

## 更多資訊

- [Cursor Rules 文檔](https://cursor.com/docs/rules)
- [Cursor Config Sync 文檔](https://open-vsx.org/extension/KushalCodes/cursor-config-sync)
