---
title: 前端元件架構
description: 強制執行 React 元件最佳實踐、hooks 使用和效能最佳化
author: Ouch
---

* **狀態**: 已批准
* **日期**: 2026-04-01
* **決策者**: 架構團隊

## 摘要

定義統一的 React 元件架構標準，包括文件結構、Props 定義、狀態管理和效能最佳化。

## 背景

前端元件結構不一致，導致代碼難以維護和理解。需要明確的架構標準以提高代碼品質。

## 決定

所有 React 元件必須遵循以下標準：

**元件結構**:

* 一個檔案一個元件
* 使用展示型（啞）和容器型（聰慧）元件模式
* 保持元件在 300 行以下
* 使用 PascalCase 命名（例如：UserProfile.tsx）

**Props 定義**:

* 明確定義 Props interface
* 對所有 props 使用 TypeScript
* 用 JSDoc 註解記錄複雜 props
* 優先選擇多個 props 而不是傳遞大物件

**狀態管理**:

* 本地狀態使用 React hooks
* 多個元件需要時提升狀態
* Context API 用於跨領域需求
* 複雜全域狀態使用 Redux 或 Zustand
* 避免 prop drilling

**效能**:

* 使用 React.memo 優化不必要渲染
* useCallback 最佳化回調函數
* useMemo 最佳化計算結果

## 後果

**正面**:

* 提高代碼一致性和可維護性
* 降低新開發者上手成本
* 提升應用效能

**負面**:

* 初期需要時間適應新標準
* 現有代碼需要重構

本規則所對應的 Cursor AI Rule 如下：

import CodeBlock from '@theme/CodeBlock';

import ComponentRule from '!!raw-loader!/cursor-configs/frontend/rules/component-structure.mdc';

<CodeBlock language="yaml" title="component-structure.mdc">
  {ComponentRule}
</CodeBlock>
