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

- Collect at least **100 genuine purchases** over **at least three consecutive months**, including at least **two months of the semester**. If you have fewer than 100 purchases, extend your collection period backward into earlier months until you have enough.
- You can combine purchases from credit or debit cards, bank statements, payment apps (e.g., Venmo), and cash receipts or spending logs. Count each purchase only once, regardless of payment method. Exclude income, transfers, refunds, reimbursements, and credit-card payments that duplicate recorded purchases.
- Use actual merchant names unless they reveal sensitive personal information. Organize transactions into at least **five My Spending Categories** that make sense for your personal analysis. You can use or change the original categories assigned by your bank or payment provider.
- Keep a sanitized **Raw Transactions** worksheet and a separate cleaned **Transactions** table. Include dates, merchant, amount, record ID, and category (cleaned data). Record exclusions and reconcile original, excluded, and eligible record counts. Explain two or three preparation decisions, including one challenging categorization.
- Include a short data source declaration (source, collection method, and dates) and one small, redacted source sample per month.

### 2. Analyze your spending

- Use a **PivotTable** to summarize spending by both month and category. Rank your **Top 5 Merchants** by total spending and include purchase counts.
- Include at least **five meaningful charts or tables** across the project (monthly/category summary, merchant ranking, and card-strategy comparison included). Use at least **two distinct chart types** and justify their selection.
- Trace one chart or summary finding back to its underlying transactions. Verify totals and one month/category subtotal.

### 3. Compare credit card rewards

- Research **at least three cash rewards cards**, cite issuer terms and the date checked, and compare each card individually plus at least one combination of two or more cards.
- Forecast **12 months** of spending using your historical monthly averages, explain adjustments, and use the same forecast in every scenario.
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

Open the guides as you work. They provide step-by-step instructions without adding separate deliverables.

<details class="assignment-guide" markdown="1">
<summary>Data preparation and reconciliation example</summary>

Reconcile the number of original sanitized records, excluded records, and eligible purchases (original − excluded = eligible). Keep an identifiable but non-sensitive reference ID linking each cleaned purchase to its raw record. Show two or three examples of exclusions, standardized merchants, or categorization decisions; explain at least one case where the category was not obvious.

**Illustration (fictional data):**

| Raw record ID | Merchant | Amount | Original type | Decision |
| --- | --- | ---: | --- | --- |
| T01 | Grocery Store A | $42.50 | Purchase | Include — Groceries |
| T02 | Card payment | $200.00 | Payment | Exclude — duplicate payment |
| T03 | Coffee Shop B | $5.75 | Purchase | Include — Dining |

Three original records − one excluded record = two eligible purchases ($48.25). The remaining two purchase rows belong in the cleaned Transactions table. Your own analysis must contain at least 100 eligible purchases.

Your sanitized raw table should not contain sensitive information or purchases you have chosen to omit for privacy.

</details>

<details class="assignment-guide" markdown="1">
<summary>Choosing the right charts and ranking merchants</summary>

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

</details>

<details class="assignment-guide" markdown="1">
<summary>Excel tutorial — PivotTables, VLOOKUP, SUMIFS and charts</summary>

Keep the data, calculations, and visuals in one workbook. Follow this walkthrough; use Excel table names and column headers consistently, adapting the formulas to your actual workbook.

1. **Prepare Transactions.** Retain the sanitized Raw Transactions table and your inclusion/exclusion decisions. Create the cleaned Transactions table separately. Enter the clean purchase data and select Insert → Table (or Ctrl+T). Name it `Transactions`. Add Month with `=TEXT([@Date],"yyyy-mm")`. Standardize Merchant and Category. Check total purchases using `=SUM(Transactions[Amount])` and transaction count using `=COUNT(Transactions[Amount])`.
2. **Build the monthly/category PivotTable.** Select the Transactions table, then Insert → PivotTable → New Worksheet. Drag Category into Rows, Month into Columns, and Amount into Values. In Value Field Settings select **Sum**, not Count; format as currency and confirm grand totals. For a cross-check, use `=SUMIFS(Transactions[Amount],Transactions[Category],A2,Transactions[Month],B1)` where A2 contains a category and B1 a month.
3. **Build the merchant ranking.** Create a second PivotTable with Merchant in Rows and Amount twice in Values (Sum and Count). Sort by Sum of Amount, largest to smallest; use Value Filters → Top 10 and change 10 to 5. Insert a bar PivotChart or present the ranking as a table. Refresh both PivotTables after changing Transactions.
4. **Forecast spending.** Calculate average monthly spending by category (divide each historical category total by the number of months, including months with zero category spending). Multiply by 12 for the annual estimate; document any planned adjustment. Use the same forecast for every scenario.
5. **Match rates and calculate rewards.** Name the card-rate table `CardRates` and put Key in its first column and Reward Rate in its second column. Build a unique card/reward-category/tier key for each eligible rate, using the issuer’s category rather than your own spending category. In the Reward Estimates table, retrieve the rate using `=VLOOKUP([@[Card/Rate Key]],CardRates[[Key]:[Reward Rate]],2,FALSE)`. Do not treat #N/A as zero; correct unmatched keys. For each allocation, calculate `=[@[Projected Spend]]*[@[Reward Rate]]` after applying the caps and tiers described above.
6. **Summarize scenarios.** Name the reward estimates table `RewardEstimates`. For each Scenario row, calculate spending using `=SUMIFS(RewardEstimates[Projected Spend],RewardEstimates[Scenario],[@Scenario])` and gross rewards with `=SUMIFS(RewardEstimates[Estimated Rewards],RewardEstimates[Scenario],[@Scenario])`. Enter each strategy's annual fees once and use `=[@[Gross Rewards]]-[@[Annual Fees]]` for net savings. Use MAX on the net savings of only the single-card scenarios (for example, `=MAX(E2:E4)` if those three rows are the single-card results). Reference that fixed benchmark in every row, then subtract it from each row's Net Savings to calculate Extra Savings.
7. **Create visuals.** Select the relevant summary data, then Insert → recommended charts or the specific pie, bar, or line chart. Include titles, axes and relevant units. Explain why at least two distinct chart types are appropriate and verify chart totals against source tables.

Retain working formulas, PivotTables, charts, and summary tables in your workbook.

</details>

<details class="assignment-guide" markdown="1">
<summary>Credit card comparison — forecast, allocation, rates and fees</summary>

### Research cards and forecast spending

**My Spending Categories vs. Card Reward Categories:** For example, you may separate Coffee and Dining Out for your own analysis, while a particular card might treat both as Restaurants. Use your own categories in the Transactions table and PivotTables; use each issuer’s actual reward categories and eligibility rules for the reward calculations. If a spending category includes purchases eligible for different reward rates, split the projected amount accordingly.

Research at least three cards. In **Card Rates**, record the card name, card reward category, rate tier, reward rate, caps/reset periods, annual fee, issuer source URL, and date checked. Use one row per card/category/rate tier and a unique key such as `Card A | Groceries | Standard`. Verify terms on the issuer's website.

Estimate spending for the next **12 months** from your average monthly spending × 12. Adjust for planned changes and explain your assumptions. Use the **same spending forecast** in every scenario, and label historical results separately from projections.

### Compare single-card and combination strategies

Create **Reward Estimates** with a row for each portion of forecast spending assigned to a card within a scenario. Include Scenario, Month, My Spending Category, Card Reward Category, Card/Rate Key, Projected Spend, Reward Rate, and Estimated Rewards.

For each single-card scenario, assign the forecast spending to that card at its applicable rates. For at least one combination, allocate spending among two or more cards and explain which card you would use for each category.

**Count every dollar exactly once within each scenario.** If you split a category across cards, its allocated amounts must add up to that category's forecast. Alternative scenarios reuse the same forecast for comparison; their totals must never be added together.

Apply reward limits before calculating totals. Split rows where different rates apply, including spending above a cap. Track shared caps across all affected categories and the correct monthly, quarterly, or annual reset period. Use 0% for ineligible spending so total forecast spending stays consistent across scenarios.

### Calculate total savings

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

**Verification:** Confirm that all scenarios use the same total spending, allocations do not overlap within a combination, and rates, fees and caps apply correctly.

### Worked example

These are **fictional cards**, not actual offers. Suppose annual spending is $12,000 on groceries, $6,000 on dining, and $18,000 on other purchases. Card A earns 2% everywhere with no fee; Card B earns 3% on groceries and 1% elsewhere with a $60 annual fee; Card C earns 4% on dining and 1% elsewhere with no fee. Assume all purchases qualify and there are no caps. This simplified example uses three categories; your own project needs at least five.

| Strategy | Allocation | Gross rewards | Annual fees | Net savings | Extra vs. best single card |
| --- | --- | ---: | ---: | ---: | ---: |
| Card A only | All spending on A | $720 | $0 | $720 | $0 |
| Card B only | All spending on B | $600 | $60 | $540 | −$180 |
| Card C only | All spending on C | $540 | $0 | $540 | −$180 |
| Cards A + B + C | Groceries on B; dining on C; other purchases on A | $960 | $60 | $900 | $180 |

Each scenario uses **$36,000** in spending. The combination yields **$900 in annual net savings**, or **$180 more** than the best single card. Your Excel workbook should produce these same results from the same inputs.

</details>

<details class="assignment-guide" markdown="1">
<summary>Video recording layouts and suggested timing</summary>

**Choose one recording layout:** introduce yourself on camera before switching to your screen, keep a camera picture-in-picture during your demonstration, or appear on camera at both the beginning and conclusion.

![On-camera introduction followed by screen demonstration]({{ site.baseurl }}/assets/spending-examples/camera-intro.svg)

![Screen demonstration with visible camera picture-in-picture]({{ site.baseurl }}/assets/spending-examples/camera-pip.svg)

![On-camera introduction and conclusion with screen demonstration in between]({{ site.baseurl }}/assets/spending-examples/camera-bookends.svg)

Suggested timing: 30–45 seconds for introduction and acquisition; 30–45 seconds for preparation; 60–90 seconds for spending analysis and drill-down; 60–90 seconds for card calculations; and 30 seconds for reflection. Check that your face is visible, voice audible, and workbook readable before exporting.

</details>

## ✅ Grading Rubric — 150 Points

| Criterion | Excellent | Good | Needs Improvement | Not Met | Points |
| --- | --- | --- | --- | --- | ---: |
| **Transaction Data Collection** | At least 100 eligible genuine purchases across at least three consecutive months, including at least two months of the semester (extended backward if needed); clear source declaration and redacted monthly evidence; excludes ineligible records | Genuine data and most source evidence present with minor gaps | Incomplete data, insufficient period, or limited source evidence | Genuine transaction data missing or unsupported | 20 |
| **Data Organization and Privacy** | Accurate categorization into at least five categories, standardized merchant names, sanitized raw and cleaned tables, accurate record reconciliation, justified preparation decisions, and protected privacy | Generally organized; preparation and reconciliation mostly clear with minor issues | Multiple organization, category, reconciliation, or privacy issues | Preparation missing, data disorganized, or inappropriate disclosure | 15 |
| **Monthly Spending Analysis** | Accurate spending by both month and category, with clear totals, using a functional Excel PivotTable | Mostly accurate with minor errors | Incomplete summary or several errors | Summary missing or unusable | 20 |
| **Charts and Tables** | At least five clear, accurate charts or tables, including Top 5 Merchants; at least two appropriate distinct chart types with justification | Most required visuals present, including merchant analysis, with minor issues in chart selection or justification | Too few visuals, missing merchant analysis, fewer than two chart types, or inadequate justification | Visual analysis missing | 15 |
| **Card Comparison and Savings Calculations** | At least three cards individually and one combination; correct rate matching, allocation, caps, fees, net savings, and extra savings, with working calculations | Comparison and calculations mostly correct with minor errors | Incomplete comparison or several calculation errors | Comparison or working calculations missing | 25 |
| **Findings and Financial Reflection** | Specific evidence connects expectations, personal experiences, spending trends, card recommendation, and a realistic budget change with estimated impact | Findings and personal insights generally supported with minor gaps | Findings or proposed changes weakly connected to data and personal experience | Meaningful evidence-based reflection missing | 20 |
| **Video Demonstration** | Authentic 3–5 minute guided walkthrough with visible face, active interaction with the actual analysis, own-word explanations, acquisition and preparation, drill-down, charts, calculations, and reflection | Actively demonstrates understanding in own words with visible face; occasional reliance on notes or minor omissions | Limited interaction, heavy reliance on a script, missing face visibility without an agreed equivalent, or incomplete demonstration | Video missing or does not meaningfully demonstrate the student’s work and understanding | 20 |
| **Submission Completeness and Professionalism** | Excel workbook, form, and video are complete, reviewable, and professionally presented with source and AI-use declarations | Mostly complete with minor issues | Several elements missing or unclear | Substantially incomplete | 15 |
| | | | | **Total** | **150** |
