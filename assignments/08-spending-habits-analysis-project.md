---
layout: assignment
title: "Spending Habits Analysis Project"
permalink: /assignments/08-spending-habits-analysis-project/
---

# Course Project - Spending Habit Analysis

- **Points:** 150
- **Due:** Sunday, 11:59 PM ET
- **Choose one tool:** Excel **or** Airtable with Interface Designer.

## 🎯 Project Overview

Analyze your actual spending habits, forecast future spending, and compare cash rewards cards to determine which single card or combination offers the greatest net savings. Explain how your findings might affect your budget and spending decisions.

**Excel and Airtable are alternative ways to complete the same project.** Choose one; you do not need to complete the project in both tools. The data requirements, analysis, findings, video length, and grading criteria are the same. Only the tool-specific methods and submission file formats differ.

## 📋 Shared Requirements

- At least **100 real purchase transactions** covering **three consecutive months**, including at least **two months of the semester**. Exclude income, transfers, refunds, reimbursements, and duplicate credit-card payments from the spending analysis.
- At least **five spending categories**, with consistent categorization.
- A summary of spending by **both month and category**, including totals.
- At least **five meaningful charts or tables**, including the monthly/category summary, Top 5 Merchants, and card-strategy comparison. Use at least **two distinct, appropriate chart types** and explain why each type fits the question it answers.
- At least **three cash rewards cards compared individually** and **one combination of two or more cards**.
- The same **12-month spending forecast** for all card strategies, with gross rewards, annual fees, net savings, and additional savings over the best single card.
- Your completed analysis, the Microsoft Form write-up, and a **3–5 minute video demonstration**.

## 🛠️ Choose Your Method

| Project task | Excel | Airtable |
| --- | --- | --- |
| Organize data | Worksheets/tables for Transactions, Card Rates, Reward Estimates, and Scenarios | Tables for Transactions, Card Rates, Reward Estimates, and Scenarios |
| Summarize monthly spending by category | PivotTable: categories in rows, months in columns, Sum of Amount in values | Group the Transactions grid by Month, then Category; show Sum of Amount for groups and the overall table |
| Match rewards rates to spending | Exact-match VLOOKUP using a card/category/rate-tier key | Link each Reward Estimates record to the matching Card Rates record; bring in its rate with a numeric rollup |
| Calculate rewards and savings | Formulas, SUM/SUMIFS, and scenario totals | Formula fields and linked-record rollups |
| Present findings | Charts and summary tables on a dashboard worksheet | Charts and summary tables in an Interface dashboard, plus the grouped monthly/category view |
| Demonstrate your work | Show the workbook, PivotTable, lookup, and calculations | Show the base, grouped summary, linked rates, formulas, rollups, and Interface |

## 📝 Shared Analysis Steps

### 1. Organize and summarize your transactions

Create a **Transactions** table with one row per real purchase: transaction ID or generic description, Date, Merchant, Category, Amount, and Month. Use positive currency amounts for actual purchases. Exclude income (including paychecks), money transfers, refunds, reimbursements, and credit-card payments that duplicate purchases already recorded. Do not count these as purchases or toward the 100-transaction minimum. Keep historical transactions separate from forecast and scenario records. Standardize merchant names (for example, different store locations of the same merchant) before grouping.

For Month, Excel can use `=TEXT([@Date],"yyyy-mm")`; Airtable can use `DATETIME_FORMAT({Date}, 'YYYY-MM')`. Summarize Amount by month and category using the method above. Identify changes in spending across months and the categories that account for the most spending. Group by standardized Merchant, sum Amount, count purchases, sort total spending descending, and identify the **Top 5 Merchants**. Explain whether the results reflect frequent small purchases or fewer large purchases.

Protect your privacy: remove account numbers, addresses, login information, and other sensitive details. Generic merchant descriptions are acceptable. You may omit transactions you do not wish to share, provided the remaining real data still meets the project requirements. Keep your Airtable base private.

### 2. Research cards and forecast spending

Research at least three cards. In **Card Rates**, record the card name, spending category, rate tier, reward rate, caps/reset periods, annual fee, issuer source URL, and date checked. Use one row per card/category/rate tier and a unique key such as `Card A | Groceries | Standard`. Verify terms on the issuer's website.

Estimate spending for the next **12 months** from your average monthly spending × 12. Adjust for planned changes and explain your assumptions. Use the **same spending forecast** in every scenario, and label historical results separately from projections.

### 3. Compare single-card and combination strategies

Create **Reward Estimates** with a row for each portion of forecast spending assigned to a card within a scenario. Include Scenario, Month, Category, Card/Rate Key, Projected Spend, Reward Rate, and Estimated Rewards.

For each single-card scenario, assign the forecast spending to that card at its applicable rates. For at least one combination, allocate spending among two or more cards and explain which card you would use for each category.

**Count every dollar exactly once within each scenario.** If you split a category across cards, its allocated amounts must add up to that category's forecast. Alternative scenarios reuse the same forecast for comparison; their totals must never be added together.

Apply reward limits before calculating totals. Split rows where different rates apply, including spending above a cap. Track shared caps across all affected categories and the correct monthly, quarterly, or annual reset period. Use 0% for ineligible spending so total forecast spending stays consistent across scenarios.

### 4. Calculate total savings

Create **Scenarios**, with one row per strategy, including Cards Used and the following calculations:

| Measure | Shared calculation |
| --- | --- |
| Estimated Rewards per allocation | Projected Spend × applicable Reward Rate |
| Total Spending | Sum of allocated spending within that scenario |
| Gross Rewards | Sum of Estimated Rewards within that scenario |
| Annual Fees | Total annual fees for the cards in that strategy; count each card's fee once |
| Net Savings | Gross Rewards − Annual Fees |
| Best Single-Card Savings | Highest Net Savings among the single-card scenarios |
| Extra Savings | Scenario Net Savings − Best Single-Card Savings |

**Net Savings** means projected cash rewards minus annual card fees, compared with the same spending without rewards or card fees. Assume balances are paid in full and exclude one-time sign-up bonuses from this recurring comparison. State these assumptions. Negative net savings means fees exceed rewards; negative extra savings means a strategy performs worse than the best single card.

### 5. Visualize, verify, and explain

Include at least five useful charts or tables, including your monthly/category summary, Top 5 Merchants, and scenario comparison. Use at least **two different chart types** and briefly justify each in your analysis. A table alone does not count as a chart type. Clearly label units, dates, and assumptions.

#### Selecting the right chart

- **Pie chart — composition:** Show how categories contribute to total spending (parts of one whole). Use a small number of mutually exclusive categories.
- **Bar chart — comparison:** Rank merchants or compare spending categories or projected net savings. Sort ranking bars from largest to smallest.
- **Line chart — change over time:** Show weekly or monthly spending trends with time in chronological order.

The following examples use fictional data; create your own visuals with your real spending data.

![Pie chart of fictional spending category shares]({{ site.baseurl }}/assets/spending-examples/category-pie.svg)

![Bar chart comparing the five highest-spending fictional merchants]({{ site.baseurl }}/assets/spending-examples/merchant-bar.svg)

![Line chart of fictional weekly spending totals]({{ site.baseurl }}/assets/spending-examples/weekly-line.svg)

#### Top 5 Merchants example

| Merchant | Total spending | Purchase count |
| --- | ---: | ---: |
| Amazon | $245 | 8 |
| Target | $182 | 5 |
| Whole Foods | $156 | 4 |
| Chipotle | $124 | 9 |
| Starbucks | $87 | 12 |

These sample values are fictional. Amazon ranks first by total spending, but Starbucks has the most transactions among the five. Explain what your own rankings reveal about frequency and purchase size. A sorted table or bar chart can present this required merchant analysis.

Show **Cards Used, Total Spending, Gross Rewards, Annual Fees, Net Savings, and Extra Savings** in the scenario comparison. Any selected-strategy totals must refer to one scenario at a time.

Check the transaction total and one month/category subtotal against the underlying records. Recalculate one reward amount by hand. Confirm that all scenarios use the same total spending, that allocations do not overlap within a combination, and that rates, fees, and caps are applied correctly. You do not need a second tool to verify your work.

Explain the best single card, the combination you tested, its total net savings, and its extra savings over the best single card. Discuss whether the extra savings justify managing multiple cards. Identify one spending trend and one possible budget change.

## 💻 Tool-Specific Setup

### Excel option

Keep the data, calculations, and visuals in one workbook. Follow this walkthrough; use Excel table names and column headers consistently, adapting the formulas to your actual workbook.

1. **Prepare Transactions.** Enter the clean purchase data and select Insert → Table (or Ctrl+T). Name it `Transactions`. Add Month with `=TEXT([@Date],"yyyy-mm")`. Standardize Merchant and Category. Check total purchases using `=SUM(Transactions[Amount])` and transaction count using `=COUNT(Transactions[Amount])`.
2. **Build the monthly/category PivotTable.** Select the Transactions table, then Insert → PivotTable → New Worksheet. Drag Category into Rows, Month into Columns, and Amount into Values. In Value Field Settings select **Sum**, not Count; format as currency and confirm grand totals. For a cross-check, use `=SUMIFS(Transactions[Amount],Transactions[Category],A2,Transactions[Month],B1)` where A2 contains a category and B1 a month.
3. **Build the merchant ranking.** Create a second PivotTable with Merchant in Rows and Amount twice in Values (Sum and Count). Sort by Sum of Amount, largest to smallest; use Value Filters → Top 10 and change 10 to 5. Insert a bar PivotChart or present the ranking as a table. Refresh both PivotTables after changing Transactions.
4. **Forecast spending.** Calculate average monthly spending by category (divide each historical category total by the number of months, including months with zero category spending). Multiply by 12 for the annual estimate; document any planned adjustment. Use the same forecast for every scenario.
5. **Match rates and calculate rewards.** Name the card-rate table `CardRates` and put Key in its first column and Reward Rate in its second column. Build a unique card/category/tier key for each eligible rate. In the Reward Estimates table, retrieve the rate using `=VLOOKUP([@[Card/Rate Key]],CardRates[[Key]:[Reward Rate]],2,FALSE)`. Do not treat #N/A as zero; correct unmatched keys. For each allocation, calculate `=[@[Projected Spend]]*[@[Reward Rate]]` after applying the caps and tiers described above.
6. **Summarize scenarios.** Name the reward estimates table `RewardEstimates`. For each Scenario row, calculate spending using `=SUMIFS(RewardEstimates[Projected Spend],RewardEstimates[Scenario],[@Scenario])` and gross rewards with `=SUMIFS(RewardEstimates[Estimated Rewards],RewardEstimates[Scenario],[@Scenario])`. Enter each strategy's annual fees once and use `=[@[Gross Rewards]]-[@[Annual Fees]]` for net savings. Use MAX on the net savings of only the single-card scenarios (for example, `=MAX(E2:E4)` if those three rows are the single-card results). Reference that fixed benchmark in every row, then subtract it from each row's Net Savings to calculate Extra Savings.
7. **Create visuals.** Select the relevant summary data, then Insert → recommended charts or the specific pie, bar, or line chart. Include titles, axes and relevant units. Explain why at least two distinct chart types are appropriate and verify chart totals against source tables.

Retain working formulas, PivotTables, charts, and summary tables in your workbook.

### Airtable option

Use the four tables above. Set Date as a date field, Category as single select, amounts as currency, and Reward Rate in Card Rates as percent. Enter rates explicitly as percentages, such as **3%**.

In **Reward Estimates**, link each record to exactly one matching Card Rates record and exactly one Scenarios record. Create a **Reward Rate** rollup from the linked Card Rates record using `MAX(values)`; format it as percent. Calculate Estimated Rewards with `{Projected Spend} * {Reward Rate}` and format it as currency.

In **Scenarios**, roll up Projected Spend and Estimated Rewards from linked Reward Estimates with `SUM(values)` to obtain Total Spending and Gross Rewards. Enter Annual Fees once per scenario. Use `{Gross Rewards} - {Annual Fees}` for Net Savings. Enter the highest single-card Net Savings into a currency field named Best Single-Card Savings in every scenario; update it if the forecast changes. Calculate Extra Savings with `{Net Savings} - {Best Single-Card Savings}`.

Open **Interfaces**, choose **Dashboard**, and create historical spending charts from Transactions and a separate **12-month projection** group from Scenarios. Show a scenario comparison table and net-savings chart. For your Top 5 Merchants, group Transactions by the standardized Merchant field; summarize Amount by sum, count records, and sort by spending descending, or use an Interface chart ranked by total spending. Include the top five in your analysis. Use at least two appropriate chart types in the Interface and justify each. If you add number elements or a scenario selector, keep totals filtered to one strategy. Retain the grouped Transactions view for the monthly/category summary.

Month or Category filters on historical charts do not recalculate scenario rollups. Keep scenario comparisons on the full-year forecast unless you rebuild the calculations for another period.

**Airtable help:** [Grouped summaries](https://support.airtable.com/articles/7361540623-grouping-records-in-airtable) · [Interface dashboards](https://support.airtable.com/articles/5415824889-airtable-interface-layout-dashboard) · [Formula fields](https://support.airtable.com/articles/8772429326-getting-started-with-the-airtable-formula-field) · [Rollup fields](https://support.airtable.com/articles/7497685062-rollup-field-overview)

## 🔎 Worked Example — Either Tool

These are **fictional cards**, not actual offers. Suppose annual spending is $12,000 on groceries, $6,000 on dining, and $18,000 on other purchases. Card A earns 2% everywhere with no fee; Card B earns 3% on groceries and 1% elsewhere with a $60 annual fee; Card C earns 4% on dining and 1% elsewhere with no fee. Assume all purchases qualify and there are no caps. This simplified example uses three categories; your own project needs at least five.

| Strategy | Allocation | Gross rewards | Annual fees | Net savings | Extra vs. best single card |
| --- | --- | ---: | ---: | ---: | ---: |
| Card A only | All spending on A | $720 | $0 | $720 | $0 |
| Card B only | All spending on B | $600 | $60 | $540 | −$180 |
| Card C only | All spending on C | $540 | $0 | $540 | −$180 |
| Cards A + B + C | Groceries on B; dining on C; other purchases on A | $960 | $60 | $900 | $180 |

Each scenario uses **$36,000** in spending. The combination yields **$900 in annual net savings**, or **$180 more** than the best single card. Both tools should produce these same results from the same inputs.

## 📤 Submission — Choose One Analysis Format

Submit these three items through Moodle:

1. **Your analysis**, in the format for your chosen tool below.
2. **[Completed Microsoft Form](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=jwquMN88_USvNCeL9jm4XZxxOpXwxOZDse9j-9iVSRdUQzBOQk5VOVMwUko2MENBTVhDQkdUT1VXUy4u)** with your findings and reflection.
3. **One 3–5 minute video** (`.mp4` or `.webm`) demonstrating your work.

| Chosen tool | Analysis submission |
| --- | --- |
| Excel | One `.xlsx` workbook containing the transaction data, card rates and sources, reward estimates, scenario calculations, monthly/category summary, and at least five charts or tables. Keep formulas intact. |
| Airtable | One `.zip` containing CSV exports of the four tables and one PDF with readable screenshots of the monthly/category summary, at least five charts or tables, and the formula/linked-record/rollup settings. CSV exports contain values, so the screenshots and video must show how the calculations work. No Excel recreation or public base link is required. |

For either format, include your assumptions and make the data, calculation logic, and findings reviewable. Name files clearly with your name and the project title. Airtable users should export unfiltered views with all needed fields visible so the CSV files include the complete analysis.

## 🎥 Video Demonstration — Same Checklist for Both Tools

> Use Microsoft Clipchamp to record your screen and narration, then export as `.mp4`. See the [Microsoft Clipchamp Recording Guide](https://is251-course-guides.dobinyim.chatgpt.site/clipchamp-recording).

In **3–5 minutes**:

- Show how your real transaction data is organized and categorized.
- Demonstrate spending by month and category: the Excel PivotTable **or** Airtable grouped summary.
- Show your Top 5 Merchants and explain at least two distinct chart types and why they fit your analysis.
- Show how rates are matched and rewards calculated: Excel VLOOKUP/formulas **or** Airtable linked rates/formulas/rollups.
- Compare the single-card strategies and your combination; explain total net savings and extra savings over the best single card.
- Describe one spending trend, one possible budget change, and one accuracy check.

**Your face must be visible in the recording.** Choose one of these recording layouts: introduce yourself on camera before switching to your screen, keep a camera picture-in-picture during your demonstration, or appear on camera at both the beginning and conclusion.

![On-camera introduction followed by screen demonstration]({{ site.baseurl }}/assets/spending-examples/camera-intro.svg)

![Screen demonstration with visible camera picture-in-picture]({{ site.baseurl }}/assets/spending-examples/camera-pip.svg)

![On-camera introduction and conclusion with screen demonstration in between]({{ site.baseurl }}/assets/spending-examples/camera-bookends.svg)

Check that your face is visible, your voice is audible, and the workbook or Interface is readable before exporting. Show your chosen tool only. Do not display account numbers, addresses, login information, or other sensitive details.

## ✅ Grading Rubric — 150 Points, Either Tool

The same criteria and point values apply to both options. Tool choice itself does not earn or lose points; equivalent methods listed above satisfy the same criterion.

| Criterion | Excellent | Good | Needs Improvement | Not Met | Points |
| --- | --- | --- | --- | --- | ---: |
| **Transaction Data Collection** | At least 100 eligible real purchases across three consecutive months, including at least two months of the semester; excludes income, transfers, refunds, reimbursements, and duplicate payments | Meets most requirements with minor gaps | Incomplete data or insufficient period | Minimal or missing data | 20 |
| **Data Organization and Privacy** | Accurate categorization into at least five categories, standardized merchant names, clean purchase-only data, clear organization, and protected personal information | Generally organized with minor issues | Multiple organization, category, or privacy issues | Disorganized data or inappropriate disclosure | 15 |
| **Monthly Spending Analysis** | Accurate spending by both month and category, with clear totals, using the chosen tool's summary method | Mostly accurate with minor errors | Incomplete summary or several errors | Summary missing or unusable | 20 |
| **Charts and Tables** | At least five clear, accurate charts or tables, including Top 5 Merchants; at least two appropriate distinct chart types with justification | Most required visuals present, including merchant analysis, with minor issues in chart selection or justification | Too few visuals, missing merchant analysis, fewer than two chart types, or inadequate justification | Visual analysis missing | 15 |
| **Card Comparison and Savings Calculations** | At least three cards individually and one combination; correct rate matching, allocation, caps, fees, net savings, and extra savings, with working calculations | Comparison and calculations mostly correct with minor errors | Incomplete comparison or several calculation errors | Comparison or working calculations missing | 25 |
| **Findings and Financial Reflection** | Evidence supports spending trends, card recommendation, and thoughtful budget changes | Findings generally supported with minor gaps | Findings weakly connected to data | Meaningful analysis missing | 20 |
| **Video Demonstration** | Clear 3–5 minute demonstration with visible face, covers the shared checklist, chart choices, merchant analysis, and chosen tool's calculation method | Covers most elements with minor omissions and visible face | Incomplete demonstration, unclear explanations, or face not visible | Video missing | 20 |
| **Submission Completeness and Professionalism** | Chosen analysis format, form, and video are complete, reviewable, and professionally presented | Mostly complete with minor issues | Several elements missing or unclear | Substantially incomplete | 15 |
| | | | | **Total** | **150** |
