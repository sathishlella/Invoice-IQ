# InvoiceIQ AI — Invoice Parser & Expense Analyzer

Day 15 of the 100 Days, 100 AI Agents challenge.

## What It Does

Paste any invoice text and get instant intelligence: line-item extraction, automatic expense categorization, anomaly detection (duplicate charges, math errors, missing tax, total mismatches), and a complete expense breakdown.

## How It Works

A single agentic engine runs 6 analysis passes per invoice:

1. **Vendor Extraction** — Company name, invoice number, dates, bill-from/bill-to
2. **Line Item Parsing** — 5 format patterns: tabular, numbered, bullet, two-column, qty-based
3. **Expense Categorization** — 9 categories: services, software, travel, office, food, shipping, utilities, materials, tax
4. **Totals Computation** — Subtotal, discount, tax (rate + amount), shipping, grand total
5. **Anomaly Detection** — 9 checks: duplicates, math errors, total mismatches, missing tax, unusual rates, concentration risk, round numbers, missing invoice #, missing date
6. **Category Breakdown** — Percentage allocation across expense types

## Key Features

- Parses 5 different invoice line-item formats
- Categorizes into 9 expense types automatically
- Detects 9 types of invoice anomalies
- Verifies math (qty x unit = amount) on every line
- Flags duplicate line items
- Validates totals (computed vs stated)
- Zero API, zero uploads, zero LLM — runs entirely in-browser
- Privacy-first: your invoice data never leaves your machine

## Tech Stack

- Vanilla HTML/CSS/JS — single file, no build step
- Pure regex-based parsing engine
- Rule-based categorization and anomaly detection

## Run Locally

Open `public/index.html` in any browser. That's it.

## Deploy

```bash
vercel --prod
```
