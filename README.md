# Cursor AI 規則知識庫

以 Docusaurus 知識庫作為 Cursor AI 規則的單一真實來源的範例，可與 [Cursor Config Sync](https://open-vsx.org/extension/KushalCodes/cursor-config-sync) 擴充套件配合使用。

## 快速開始

**前置需求**: Node.js 20+ 或更新版本

```bash
# 安裝依賴
yarn install

# 啟動開發伺服器
yarn start
```

## 專案結構

```
├── cursor-configs/              # Cursor AI 規則
│   ├── shared/rules/            # 所有開發者共享的規則
│   ├── backend/rules/           # 後端開發規則
│   └── frontend/rules/          # 前端開發規則
├── docs/                        # ADR 文檔
│   └── 01-adr/
│       ├── 00-shared/           # 共享架構決策
│       ├── 01-backend/          # 後端架構決策
│       └── 02-frontend/         # 前端架構決策
├── assignments.json             # 使用者到角色的映射
├── manifest.json                # Cursor Config Sync 設定
└── package.json
```

## 新增規則

1. 在 `cursor-configs/[role]/rules/` 下建立 `.mdc` 檔案（使用最新的 frontmatter 格式）
2. 在 `docs/01-adr/[category]/` 下建立對應的 ADR 文檔
3. 更新 `assignments.json` 以分配規則給使用者

## 角色結構

| 角色 | 路徑 | 用途 |
|------|------|------|
| `shared` | `cursor-configs/shared` | 所有開發者的規則 |
| `backend` | `cursor-configs/backend` | 後端專用規則 |
| `frontend` | `cursor-configs/frontend` | 前端專用規則 |

## 相關資源

- [Cursor Config Sync 文檔](https://open-vsx.org/extension/KushalCodes/cursor-config-sync)
- [Cursor Rules 文檔](https://cursor.com/docs/rules)
