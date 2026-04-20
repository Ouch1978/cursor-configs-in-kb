---
title: REST API 合約標準
description: 強制執行一致的 API 設計、版本管理和回應格式
author: Ouch
---

* **狀態**: 已批准
* **日期**: 2026-04-01
* **決策者**: 架構團隊

## 摘要

定義統一的 REST API 合約標準，包括版本管理、回應格式、狀態碼和文檔化要求。

## 背景

不同後端服務使用不同的 API 設計模式，導致客戶端集成困難。為確保一致性，需要統一的 API 合約標準。

## 決定

所有 REST API 必須遵循以下標準：

**版本管理**:

* 使用路徑式版本管理：`/api/v1/resource`
* 永不修改已發佈的版本化端點
* 記錄舊版本的棄用時間表

**回應格式**:

* 所有回應必須遵循統一結構
* 成功響應包含 `success`, `data`, `meta`, `error` 欄位
* 錯誤響應包含 `code`, `message`, `statusCode`

**HTTP 狀態碼**:

* 200: OK (成功的 GET、PUT、PATCH)
* 201: Created (成功的 POST)
* 204: No Content (成功的 DELETE)
* 400: Bad Request (驗證錯誤)
* 401: Unauthorized (認證失敗)
* 403: Forbidden (無權限)
* 404: Not Found
* 500: Internal Server Error

## 後果

**正面**:

* 統一的客戶端集成體驗
* 減少集成時間和錯誤
* 便於跨團隊溝通

**負面**:

* 需要時間遵守統一標準
* 現有 API 需要遷移時間

本規則所對應的 Cursor AI Rule 如下：

import CodeBlock from '@theme/CodeBlock';

import ApiRule from '!!raw-loader!/cursor-configs/backend/rules/api-contract.mdc';

<CodeBlock language="yaml" title="api-contract.mdc">
  {ApiRule}
</CodeBlock>
