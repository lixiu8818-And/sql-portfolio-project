# 員工薪資結構 與 電商訂單客戶分析（SQL 專案）

## 專案背景

企業內部常同時需要管理「人力資源資料」與「業務端交易資料」，
本專案模擬一間公司的員工、部門、顧客、訂單、產品五張資料表，
使用 SQL 進階查詢技巧，回答管理層與業務團隊實際會問的問題。

## 使用工具
- SQLite（可用 [DB Browser for SQLite](https://sqlitebrowser.org/dl/) 開啟執行）
- 核心技巧：CTE、Window Function（RANK / ROW_NUMBER / NTILE）、
  GROUP BY + HAVING

## 資料表關聯（ERD 簡述）

```
departments (1) ──< (N) employees
customers   (1) ──< (N) orders
products    （獨立表，供價格分級分析用）
```

## 回答的商業問題

| # | 問題 | 商業用途 | 使用技巧 |
|---|---|---|---|
| Q1 | 各部門薪資最高的員工是誰？ | 辨識關鍵人才，作為留才決策參考 | `RANK() OVER (PARTITION BY...)` |
| Q2 | 各部門平均薪資 vs 全公司平均？ | 檢視部門間薪資結構是否失衡 | Window Function 雙重聚合 |
| Q3 | 每位顧客消費前三高訂單？ | 描繪 VIP 客戶消費輪廓 | `ROW_NUMBER() OVER (PARTITION BY...)` |
| Q4 | 哪些顧客下單頻率 > 2 筆？ | 篩選高頻客戶做忠誠度計畫名單 | CTE + `HAVING` |
| Q5 | 產品依價格分四級距？ | 作為定價/促銷分眾基礎 | `NTILE(4)` |

## 學到的重點 / 踩過的坑

- **SQLite 的 `ALTER TABLE` 不支援事後新增 FOREIGN KEY 約束**，
  這點與 MySQL / PostgreSQL 不同；外鍵必須在 `CREATE TABLE` 當下就宣告好。
- 新增 `NOT NULL` 欄位到已有資料的表格時，必須搭配 `DEFAULT` 值，
  否則既有資料列會因為違反約束而報錯。
- Window Function 中 `PARTITION BY` 的核心概念是「**不壓縮明細列**」，
  這點跟 Power BI 中用 `CALCULATE` + `ALLEXCEPT` 做出來的計算欄位邏輯相通：
  兩者都是保留每一列原始資料，同時額外算一欄分組彙總值貼上去，
  跟一般樞紐表（GROUP BY）會把資料「壓縮成彙總列」的邏輯不同。
- Window Function 若要進一步篩選結果（例如只留排名第一），
  必須搭配 CTE 或子查詢，因為 `WHERE` 子句執行順序在 Window Function 計算之前，
  無法直接對 Window Function 算出來的欄位做篩選。

## 如何執行

1. 下載並安裝 [DB Browser for SQLite](https://sqlitebrowser.org/dl/)
2. 開啟 `Execute SQL` 分頁
3. 貼上 `employee_order_analysis.sql` 全部內容並執行（Ctrl+Enter）
4. 或使用 `File → Import → Database from SQL file` 直接匯入整份腳本
