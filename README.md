<div align="center">

# MTG Holding Business Intelligence Dashboard

### Revenue up 41.5%, and six of ten projects behind. One dashboard to read both.

**A five-page Power BI-style dashboard for a diversified Egyptian group: group performance, business units, revenue mix, operations and people, budget and projects, FY2024 to FY2025.**

</div>

<p align="center">
  <img src="assets/01-overview.png" alt="Executive Overview page of the MTG Holding dashboard with revenue, gross profit, EBITDA and net profit cards, a revenue trend and a gross profit bridge" width="92%" />
</p>

<p align="center">
  <a href="https://momahmoud02.github.io/MTG/"><strong>▶ Open the live dashboard</strong></a><br />
  <sub>Runs in the browser, no install. Built on a sample dataset, as noted below.</sub>
</p>

---

## About the project

I built this as a portfolio case study. I wanted to see what a decision maker learns when growth, profitability, operations and delivery sit in one place instead of in separate reports.

The headline is easy: revenue grew 41.5%. The interesting part is that revenue still landed 0.8% under plan and six of ten projects are delayed or at risk. No single metric explains both, so I split the work into five pages, each answering one business question.

> **Data note:** the figures come from a **sample dataset** I prepared for this case study. They are not reported results of any real company.

## The problem

A single growth number hides a lot. Strong revenue can sit next to missed plans, rising costs per unit and slipping project delivery. I wanted one model where every page ties back to the same numbers.

## How I solved it

1. **Excel.** I started from the source workbook (11 business units, 24 months, revenue, expense, operations, headcount, budget and project tables) and checked row counts, keys and totals before building anything.
2. **Star Schema.** Clean fact and dimension tables for date, business unit, product, customer and country, so each page filters and totals the same way.
3. **DAX-style measures.** Growth, margins, variance to plan, on-time rate, attrition and burn versus progress, each defined once and reused on every page.
4. **Dashboard.** Five pages in the Power BI look, with hover details on every chart and a consistent layout across pages.

## What the dashboard shows

| Page | Question it answers |
| :--- | :--- |
| **Executive Overview** | How did revenue, gross profit, EBITDA and net profit move, and what changed gross profit? |
| **Business Units** | Which units carry the revenue, how fast is each growing, and how do they land against plan? |
| **Revenue & Mix** | Where does revenue come from by market, customer type and channel? |
| **Operations & People** | How reliable is service, how is capacity used, and what is attrition doing? |
| **Budget & Projects** | How far is revenue from plan, and how are the ten projects progressing against spend? |

## Key numbers (FY2025, sample data)

| Metric | Value |
| :--- | :--- |
| Revenue | EGP 39.6 bn, +41.5% |
| Gross profit | EGP 8.49 bn, +45.3%, growing faster than revenue |
| Gross margin | 21.4%, up 0.6 pts |
| EBITDA | EGP 4.83 bn, +60.4% |
| Revenue against plan | 0.8% under |
| Projects delayed or at risk | 6 of 10 |
| On-time delivery | 91.5%, quality 96.9% |
| Egypt share of revenue | 70.0%, online channel 36.7% |

## What I learned

The growth is real and profitability moved the right way, but the risk sits in delivery, not demand. The numbers show how profitability changed. They don't isolate how much came from prices, volumes or sales mix, so I kept that out of the conclusions.

## Pages

| Executive Overview | Business Units |
| :---: | :---: |
| ![Executive Overview](assets/01-overview.png) | ![Business Units](assets/02-business-units.png) |

| Revenue & Mix | Operations & People |
| :---: | :---: |
| ![Revenue and Mix](assets/03-revenue-mix.png) | ![Operations and People](assets/04-operations-people.png) |

| Budget & Projects |
| :---: |
| ![Budget and Projects](assets/05-budget-projects.png) |

## Repository contents

| File / folder | Purpose |
| :--- | :--- |
| [`index.html`](index.html) | The interactive dashboard, a single self-contained page. |
| [`assets/`](assets/) | Screenshots of the five pages at 1920 x 1080. |
| `README.md` | This file. |

---

## الملخص بالعربي

مشروع داشبورد بشكل Power BI لمجموعة MTG Holding المصرية، على داتا **تجريبية** (مش نتايج منشورة لأي شركة حقيقية)، السنة المالية 2024 و2025، على 11 وحدة أعمال.

- **٥ صفحات:** نظرة عامة، وحدات الأعمال، الإيراد والتوزيع، التشغيل والموظفين، الميزانية والمشاريع.
- **أهم الأرقام:** الإيراد 39.6 مليار جنيه (+41.5%)، مجمل الربح +45.3% يعني زاد أسرع من الإيراد، هامش مجمل الربح 21.4%، وEBITDA +60.4%.
- **الملاحظة الأهم:** الإيراد جه أقل من الخطة بـ0.8% و6 مشاريع من 10 متأخرة أو في خطر، يعني الخطر في التنفيذ مش في الطلب.
- **اللي اتعلمته:** الأرقام مش بتفصل دور السعر عن الكمية عن التنوع، فمحطتش استنتاج في ده.
