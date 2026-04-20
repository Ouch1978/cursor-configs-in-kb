---
title: 不得把帳密寫死
description: 禁止寫死帳密、API 金鑰、私鑰、完整連線字串；一律改用環境變數或 IConfiguration
author: Ouch
---

* **狀態**: 已批准
* **日期**: 2026-04-01
* **決策者**: 架構團隊

## 摘要

全面禁止在程式碼、版控檔案（如 appsettings.json 的非加密節點）中寫死任何帳號密碼、API 金鑰、私鑰或完整連線字串。

## 背景

在過去的專案迭代中，部分服務為了快速開發與除錯，將敏感憑證（如資料庫密碼、第三方服務 API 密鑰）直接寫入原始碼中。這導致了下列問題：

1. **洩漏風險**: GitHub / GitLab 掃描工具發現洩漏，安全事件上報
2. **日誌暴露**: 應用程式異常時，Stack Trace 可能暴露敏感訊息
3. **難以輪換**: 需要更換密鑰時，必須修改程式碼並重新部署
4. **審計不佳**: 無法追蹤誰在何時存取或使用了這些憑證

## 決定

所有環境敏感配置（密碼、金鑰、連線字串等）必須從以下來源取得：

**開發環境**:
* 使用 `.env` 檔案（不要 commit）
* 不同開發者可有不同的本地設定

**測試/預發佈環境**:
* 使用環境變數
* 使用密鑰管理服務（Azure Key Vault、AWS Secrets Manager、HashiCorp Vault 等）

**正式環境**:
* 必須使用密鑰管理服務
* 嚴格控制存取權限
* 定期輪換密鑰

## 後果

**正面**:
* 提升安全性，降低洩漏風險
* 便於密鑰輪換，無需修改程式碼
* 審計跟蹤更清楚

**負面**:
* 初始設置較複雜
* 開發環境需要多一個設定步驟
* 新人上手門檻稍提高

本規則所對應的 Cursor AI Rule 如下：

import CodeBlock from '@theme/CodeBlock';

import MyRule from '!!raw-loader!/cursor-configs/shared/rules/no-hardcoded-secrets.mdc';

<CodeBlock language="yaml" title="global-api-contract.mdc">
  {MyRule}
</CodeBlock>
