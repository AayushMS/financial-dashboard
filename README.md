# EcoPly Financial Dashboard

A single-page, static HTML dashboard (Chart.js) that visualizes a financial model for EcoPly, covering historical years (2021/22–2023/24) and projected years (2024/25–2027/28).

## Contents

- `ecoply_financial_dashboard.html` — the dashboard itself. All chart data is hardcoded in a `<script>` block, manually transcribed from the spreadsheet below — it does not read the `.xlsx` file or fetch data at runtime. Updating a figure means editing the numbers in the HTML by hand.
- `Copy of EcoPly Financial Modeling Updated 2 .xlsx` — the source financial model the dashboard's numbers were transcribed from. Each chart section links back to specific cells in this workbook (see "Cell References" below).

## Features

- **Financial Overview**: Revenue and profit trend charts covering 2021/22 to 2027/28, with key metrics including EPS, Book Value Per Share, and Dividend Per Share
- **Dividend Ratios**: Dividend yield and payout ratio analysis
- **Market Valuation**: P/E ratio, P/B ratio, and other market valuation metrics
- **Activity Ratios**: Asset turnover and efficiency metrics
- **Cell References**: For each chart/ratio, the source cell range(s) in the `.xlsx` model that the displayed numbers come from

## Tech Stack

- Plain HTML/CSS/JavaScript (no build step required)
- [Chart.js](https://www.chartjs.org/) for interactive charts, loaded from a CDN (`cdn.jsdelivr.net`) — an internet connection is required for the charts to render
- Responsive design with print support

## Usage

Open `ecoply_financial_dashboard.html` directly in a browser. No server required.

## Current State

This is a static snapshot generated once from the accompanying Excel model, not a live or interactive financial tool — there's no way to re-run it against updated figures without manually editing the data arrays in the HTML.
