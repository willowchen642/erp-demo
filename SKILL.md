---
name: small-biz-ops-erp
description: Build a lightweight, mobile-first small-business operations & finance system (WeChat raw-order parser, 4-table Bitable/database schema, automated daily P&L report, and live operations dashboard) for solo founders and small retail teams.
---

# Small-Biz Ops & Finance System (`small-biz-ops-erp`)

Use this skill when a user wants to turn messy WeChat/e-commerce order chats and scattered spreadsheets into an automated, mobile-friendly operations and finance system—without bloated ERP software.

## Core Design Principles

1. **Zero Friction at Entry**: Mobile-first single-page HTML form with a raw-text parser for messy WeChat messages (extracts name, phone, address, products, quantities).
2. **Minimal Schema (4 Tables Only)**: Avoid over-engineering or duplicating tables (e.g., do not build separate "shipping desk" or redundant "order detail" tables—keep shipping status directly on the monthly ledger).
3. **Single Source of Truth for Money**: Separate **Customer Paid (客户实付)** from **Net Received (实收)** after platform fees; never invent or overwrite zeroed amounts.
4. **Actionable Daily Rhythm**: Generate a concise daily P&L + fulfillment summary and flag low-stock SKUs automatically.

---

## Step 1: Clarify Business Rules (5 Questions)

Before writing code or creating tables, confirm these 5 points with the user:
1. **Sales channels**: Which platforms do orders come from (e.g. WeChat, Xiaohongshu, Shopify/Weidian)?
2. **Pricing tiers**: Do you have retail vs. agent/wholesale prices, or company internal use?
3. **Fulfillment split**: Self-shipped inventory vs. supplier dropshipping (一件代发)?
4. **Revenue & fee口径**: How are platform service fees deducted (per-order vs. monthly settlement)?
5. **Target destination**: Where will data live (Feishu Bitable, Airtable, Notion, or Google Sheets)?

---

## Step 2: Minimal 4-Table Schema

Design exactly these 4 core tables:

1. **`月对账` (Monthly Orders & Reconciliation)**
   - `单据` (`YYMMDD · 渠道 · 姓名`), `下单时间`, `渠道`, `商品`, `件数`
   - `客户关联` (link to `客户档案`), `客户分层` (`VIP` / `重要` / `普通`)
   - `客户实付`, `实收`, `平台费`, `成本`, `利润`
   - `收款状态`, `发货状态` (merged—no separate shipping table needed), `收件人`, `地址`
2. **`商品库` (Product Catalog & Stock)**
   - `SKU`, `商品名称`, `分类`, `零售价`, `代理价`, `成本价`, `当前库存`, `安全库存` (default `10`)
3. **`客户档案` (Customer CRM)**
   - `客户姓名`, `电话`, `默认地址`, `客户分层`, `累计消费`, `下单次数`
4. **`采购与支出` (Procurement & Expenses)**
   - `单据编号` (`YYMMDD · 采购/支出 · 姓名`), `日期`, `类型`, `供应商/经办人`, `商品/用途`, `应付金额`, `本次实付`

---

## Step 3: Mobile Order Entry + WeChat Parser (`index.html`)

Build a standalone, single-file responsive HTML page (`max-width: 480px`) that works inside mobile browsers or GitHub Pages:
- **01 Paste & Parse**: Textarea that parses raw WeChat copy-paste (regex for phone `1[3-9]\d{9}`, address keywords, product aliases + quantities) and populates form fields locally in-browser.
- **02 Order Info**: Date, customer name, channel selector, price tier toggle (`零售价` / `代理价`).
- **03 Product Picker**: Category filter + quick `+/-` counters; auto-computes subtotal, estimated cost, and profit.
- **04 Submit**: Generates standardized ID (`YYMMDD · 渠道 · 姓名`) and posts to the target table/webhook (or displays copy-ready summary).

---

## Step 4: Automated Sync & Daily P&L Script

Write a scheduled sync script (e.g. GitHub Actions or local cron) that runs at fixed daily windows:
1. Pull platform orders and deduplicate by platform order ID + recipient.
2. Enrich manual/WeChat rows: link `商品库` cost and `客户档案` tier, compute margin.
3. Update inventory counts and flag any SKU where `当前库存 <= 安全库存`.
4. Send a concise daily summary (Revenue, Gross Margin %, Order Count, Pending Shipments, Low-Stock Alerts).

---

## Step 5: Live Operations Dashboard

Build a static mobile-friendly dashboard HTML fed by a JSON snapshot from the sync script:
- **Channel & Date Filters**
- **4 KPI Cards**: Today's Revenue, Gross Profit, Margin %, Pending Orders
- **Daily Trend Chart**: Revenue vs. Profit bars
- **Low-Stock Alerts**: Red highlight for SKUs at or below safety stock
- **Clickable Customer List**: Tap any customer to view tier, order history, and total spend.
