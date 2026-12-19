---
layout: assignment
title: "Spending Habits Analysis Project"
permalink: /assignments/08-spending-habits-analysis-project/
---

# Course Project - Spending Habit Analysis

- **Points:** 150
- **Due:** Sunday, 11:59 PM ET
- **Tool:** Microsoft Excel

## 🎯 Project Overview

Use your own spending records to discover patterns in your financial habits, forecast future spending, and compare cash rewards cards. Explain what you learn about yourself and how the evidence could inform your budget.

## 📝 Project Workflow

### 1. Collect and prepare your data

- Collect at least **100 genuine transactions** over **at least three consecutive months**, including at least **two months of the semester**. Purchases should make up most of your data. If you have fewer than 100 eligible transactions, extend your collection period backward into earlier months until you have enough.
- Combine records from credit or debit cards, bank statements, payment apps (e.g., Venmo), and cash receipts or spending logs. You may also include **income, refunds, and reimbursements** to better understand your financial habits. Label each transaction by type; exclude duplicates, internal transfers, and credit-card payments that duplicate recorded purchases.
- Use actual merchant names unless they reveal sensitive personal information. Organize purchases into at least **five My Spending Categories** that make sense for your personal analysis. You can use or change the original categories assigned by your bank or payment provider.
- Keep a sanitized **Raw Transactions** worksheet and a separate cleaned **Transactions** table. Include dates, merchant/source, amount, record ID, transaction type, and category (cleaned data). Record exclusions and reconcile original, excluded, and included record counts. Explain two or three preparation decisions, including one challenging categorization.
- Include a short data source declaration (source, collection method, and dates) and one small, redacted source sample per month.

### 2. Analyze your spending

- Use a **PivotTable** to summarize purchase spending by both month and category. Rank your **Top 5 Merchants** by purchase spending and include purchase counts. Keep income separate; if you include refunds or reimbursements, show them separately and optionally calculate net personal spending after related offsets. Your main analysis should remain focused on spending.
- Include at least **five meaningful charts or tables** across the project (monthly/category summary, merchant ranking, and card-strategy comparison included). Use at least **two distinct chart types** and justify their selection.
- Trace one chart or summary finding back to its underlying transactions. Verify totals and one month/category subtotal.

### 3. Compare credit card rewards

- Research **at least three cash rewards cards**, cite issuer terms and the date checked, and compare each card individually plus at least one combination of two or more cards.
- Forecast **12 months** of spending using your historical monthly purchase averages, explain adjustments (including any returned purchases), and use the same forecast in every scenario. Do not treat income or reimbursements as purchases or rewards; account for refunds on returned purchases according to issuer terms.
- Match your purchases to each issuer’s **Card Reward Categories**, which may differ from your own spending categories. Use exact-match **VLOOKUP** to retrieve reward rates and working formulas to calculate rewards, including caps and fees. Count each dollar once per scenario; count each annual fee once per strategy.
- Show cards used, total spending, gross rewards, annual fees, net savings, and extra savings over the best single card. Check one reward calculation by hand. Assume balances are paid in full and exclude one-time sign-up bonuses.

### 4. Reflect on your discoveries

Use evidence from your workbook to respond to these prompts:

| Reflection | Question |
| --- | --- |
| Expectation | What did you expect your biggest spending categories or merchants to be? |
| Discovery | What surprised you most? Cite a specific chart, figure, or transaction. |
| Explanation | What routine, event, or decision explains an unusual week or month? |
| Action | What realistic spending change could you make, what would its estimated monthly and annual impact be, and what would be difficult to change? |

Explain the best single card, the combination tested, and whether its extra savings justify managing multiple cards.

## 🌱 Authentic Work and Responsible AI Use

This is an opportunity to discover something about your own habits, not simply to produce a polished workbook.

- **Use real data.** Fabricated, AI-generated, simulated, or borrowed transactions do not satisfy the assignment. Keep the original dates and amounts accurate.
- **Protect your privacy.** Redact financial account information, card numbers, balances, addresses, credentials, and sensitive details before sharing. You may consistently anonymize sensitive merchants or omit private purchases while meeting the minimum. Do not submit full statements or record a bank login.
- **Use AI responsibly.** You may use AI to learn Excel, troubleshoot formulas, or clarify your writing. Keep your analysis and personal reflections your own. Verify assistance and briefly disclose how you used it (or state that none was used). Never upload private financial records to AI tools.

The instructor may ask for a brief follow-up walkthrough to understand your work. Contact the instructor if you have privacy or access concerns.

## 🎥 Video Demonstration

Record a **3–5 minute** walkthrough using [Microsoft Clipchamp](https://is251-course-guides.dobinyim.chatgpt.site/clipchamp-recording). Think of it as explaining your analysis to a colleague:

- Show your face, actively navigate your workbook using your mouse, touchpad, keyboard, or an accessible equivalent, and speak in your own words. Brief notes are welcome; avoid reading a script.
- Show how you acquired the data using a sanitized export, receipts, or redacted source screen. Demonstrate raw-to-cleaned preparation and reconciliation.
- Show your PivotTable, Top 5 Merchants, two chart choices, and a drill-down to individual transactions.
- Demonstrate VLOOKUP, reward calculations, scenario comparison, and one accuracy check.
- Explain a personal discovery and a realistic spending change.

Natural pauses, corrections, and informal explanations are welcome. Understanding matters more than presentation polish. If an accessibility need affects your recording, discuss an equivalent approach with the instructor.

## 📤 Submission

Submit these three items through Moodle:

1. **Excel workbook (.xlsx)** — raw and cleaned records, source declaration and redacted monthly samples, reconciliation, working formulas, card rates and sources, reward estimates, scenarios, charts and tables, AI-use disclosure, and any reflection responses not covered by the form.
2. **[Microsoft Form write-up](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=jwquMN88_USvNCeL9jm4XZxxOpXwxOZDse9j-9iVSRdUQzBOQk5VOVMwUko2MENBTVhDQkdUT1VXUy4u)** — findings and reflection.
3. **Video (.mp4 or .webm)** — 3–5 minute guided walkthrough.

Name your files clearly, preserve working formulas, and confirm that no sensitive information is visible.

## 💻 Tutorials and Examples

Open a guide for quick help.

<details class="assignment-guide" markdown="1">
<summary>Data preparation and reconciliation example</summary>

Keep the same record ID in Raw Transactions and Transactions. Preserve original amounts in the raw data; in the cleaned table, use a consistent amount convention (e.g., positive magnitudes with a Type column). Match refunds or reimbursements to purchases when possible.

| Record | Source | Amount | Type / decision |
| --- | --- | ---: | --- |
| T01 | Grocery Store A | $42.50 | Purchase — include |
| T02 | Card payment | $200.00 | Exclude — duplicate payment |
| T03 | Coffee Shop B | $5.75 | Purchase — include |
| T04 | Grocery Store A | $10.00 | Refund (T01) — include |
| T05 | Friend | $5.00 | Reimbursement (T01) — include |
| T06 | Employer | $100.00 | Income — include |

**Fictional example:** 6 records − 1 excluded = 5 included transactions (2 purchases). Gross spending = $48.25; net personal spending = $33.25 after the related refund and reimbursement. Income is separate. For rewards, consider eligible purchases less applicable returns; a reimbursement is not itself a purchase or reward.

</details>

<details class="assignment-guide" markdown="1">
<summary>Choosing charts and ranking merchants</summary>

- **Pie:** show category shares of total spending.
- **Bar:** compare merchants or categories; sort rankings largest to smallest.
- **Line:** show weekly or monthly trends in time order.

Fictional examples:

![Pie chart of fictional spending category shares]({{ site.baseurl }}/assets/spending-examples/category-pie.svg)

![Bar chart comparing the five highest-spending fictional merchants]({{ site.baseurl }}/assets/spending-examples/merchant-bar.svg)

![Line chart of fictional weekly spending totals]({{ site.baseurl }}/assets/spending-examples/weekly-line.svg)

| Top 5 Merchants | Spending | Purchases |
| --- | ---: | ---: |
| Amazon | $245 | 8 |
| Target | $182 | 5 |
| Whole Foods | $156 | 4 |
| Chipotle | $124 | 9 |
| Starbucks | $87 | 12 |

Amazon ranks first by spending; Starbucks ranks first by frequency.

</details>

<details class="assignment-guide" markdown="1">
<summary>Excel quick reference — PivotTables, VLOOKUP and formulas</summary>

**Prepare and summarize**

1. Select cleaned transactions → Insert → Table. Name it `Transactions`. Use Type to distinguish Purchase, Refund, Reimbursement and Income; add Month with `=TEXT([@Date],"yyyy-mm")`.
2. Insert → PivotTable. Set **Rows: Category; Columns: Month; Values: Sum of Amount; Filter: Type = Purchase**. Format as currency; double-click a subtotal to see its records.
3. Create another PivotTable: **Rows: Merchant; Values: Sum and Count of Amount; Filter: Type = Purchase**. Sort by spending, largest first; Value Filters → Top 10 → change to 5.
4. Select summary data → Insert → a suitable chart. Refresh PivotTables when data changes.

**Formula reference** (adjust table/range names to match your workbook):

| Task | Example formula |
| --- | --- |
| Check gross spending total | `=SUMIFS(Transactions[Amount],Transactions[Type],"Purchase")` |
| Forecast annual category spending | Category total ÷ months covered × 12 (include zero-spending months) |
| Fetch rate | `=VLOOKUP([@[Card/Rate Key]],CardRates[[Key]:[Reward Rate]],2,FALSE)` |
| Calculate allocation rewards | `=[@[Projected Spend]]*[@[Reward Rate]]` |
| Total rewards per scenario | `=SUMIFS(RewardEstimates[Estimated Rewards],RewardEstimates[Scenario],[@Scenario])` |
| Net savings | `=[@[Gross Rewards]]-[@[Annual Fees]]` |
| Best single-card savings | `=MAX(E2:E4)` (if E2:E4 are single-card net savings) |
| Extra savings | Net savings − best single-card savings |

Put Key and Reward Rate in the first two columns of the `CardRates` table. Use `Card A | Restaurants | Standard` as an example key; match the issuer's reward category. Correct unmatched keys (#N/A). Use SUMIFS on Projected Spend to check every scenario uses the same forecast.

</details>

<details class="assignment-guide" markdown="1">
<summary>Credit card comparison — forecast, categories and rewards</summary>

- **My Spending Categories** are for your analysis; **Card Reward Categories** are defined by each issuer. Your Coffee and Dining Out categories might both map to a card's Restaurants category. Split projected spending if different rates apply.
- **Card Rates:** record card, reward category, rate tier, rate, caps/reset periods, annual fee, source URL and date checked.
- **Reward Estimates:** record scenario, month, personal category, reward category, card/rate key, projected spending, rate, and estimated rewards.
- **Scenarios:** compare three individual cards and at least one combination. Count every forecast dollar once per scenario. Apply caps before totals (split spending above the cap; use 0% for ineligible spending), count each annual fee once, and calculate extra savings against the best single card.

### Fictional worked example

Annual spending: $12,000 groceries, $6,000 dining, $18,000 other ($36,000 total). Card A: 2% all purchases; Card B: 3% groceries, 1% otherwise, $60 fee; Card C: 4% dining, 1% otherwise. A and C have no fee; assume no caps.

| Strategy | Gross rewards | Fees | Net savings | Extra savings |
| --- | ---: | ---: | ---: | ---: |
| A only | $720 | $0 | $720 | $0 |
| B only | $600 | $60 | $540 | −$180 |
| C only | $540 | $0 | $540 | −$180 |
| B groceries, C dining, A other | $960 | $60 | $900 | $180 |

The combination earns $180 more than the best single card on the same forecast. Verify your own card terms, spending and calculations.

</details>

<details class="assignment-guide" markdown="1">
<summary>Video recording layouts and timing</summary>

Choose one layout:

![On-camera introduction followed by screen demonstration]({{ site.baseurl }}/assets/spending-examples/camera-intro.svg)

![Screen demonstration with visible camera picture-in-picture]({{ site.baseurl }}/assets/spending-examples/camera-pip.svg)

![On-camera introduction and conclusion with screen demonstration in between]({{ site.baseurl }}/assets/spending-examples/camera-bookends.svg)

Suggested timing: 30–45 sec each for acquisition and preparation; 60–90 sec each for spending analysis and card calculations; 30 sec for reflection. Keep your face visible as shown, audio clear and workbook readable.

</details>

## ✅ Grading Rubric — 150 Points

| Criterion | Excellent | Good | Needs Improvement | Not Met | Points |
| --- | --- | --- | --- | --- | ---: |
| **Transaction Data Collection** | At least 100 eligible genuine transactions (primarily purchases) across at least three consecutive months, including at least two months of the semester (extended backward if needed); clear source declaration and redacted monthly evidence; excludes ineligible records | Genuine data and most source evidence present with minor gaps | Incomplete data, insufficient period, or limited source evidence | Genuine transaction data missing or unsupported | 20 |
| **Data Organization and Privacy** | Accurate categorization into at least five spending categories, clear transaction types, standardized merchant/source names, sanitized raw and cleaned tables, accurate record reconciliation, justified preparation decisions, and protected privacy | Generally organized; preparation and reconciliation mostly clear with minor issues | Multiple organization, category, reconciliation, or privacy issues | Preparation missing, data disorganized, or inappropriate disclosure | 15 |
| **Monthly Spending Analysis** | Accurate purchase spending by month and category using a functional Excel PivotTable; other transaction types handled separately if included | Mostly accurate with minor errors | Incomplete summary or several errors | Summary missing or unusable | 20 |
| **Charts and Tables** | At least five clear, accurate charts or tables, including Top 5 Merchants; at least two appropriate distinct chart types with justification | Most required visuals present, including merchant analysis, with minor issues in chart selection or justification | Too few visuals, missing merchant analysis, fewer than two chart types, or inadequate justification | Visual analysis missing | 15 |
| **Card Comparison and Savings Calculations** | At least three cards individually and one combination; correct rate matching, allocation, caps, fees, net savings, and extra savings, with working calculations | Comparison and calculations mostly correct with minor errors | Incomplete comparison or several calculation errors | Comparison or working calculations missing | 25 |
| **Findings and Financial Reflection** | Specific evidence connects expectations, personal experiences, spending trends, card recommendation, and a realistic budget change with estimated impact | Findings and personal insights generally supported with minor gaps | Findings or proposed changes weakly connected to data and personal experience | Meaningful evidence-based reflection missing | 20 |
| **Video Demonstration** | Authentic 3–5 minute guided walkthrough with visible face, active interaction with the actual analysis, own-word explanations, acquisition and preparation, drill-down, charts, calculations, and reflection | Actively demonstrates understanding in own words with visible face; occasional reliance on notes or minor omissions | Limited interaction, heavy reliance on a script, missing face visibility without an agreed equivalent, or incomplete demonstration | Video missing or does not meaningfully demonstrate the student’s work and understanding | 20 |
| **Submission Completeness and Professionalism** | Excel workbook, form, and video are complete, reviewable, and professionally presented with source and AI-use declarations | Mostly complete with minor issues | Several elements missing or unclear | Substantially incomplete | 15 |
| | | | | **Total** | **150** |
