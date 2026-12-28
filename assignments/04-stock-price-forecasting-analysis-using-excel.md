---
layout: assignment
title: "Stock Price Forecasting Analysis Using Excel"
permalink: /assignments/04-stock-price-forecasting-analysis-using-excel/
---

# Assignment 2 – Forecasting with Excel

- **Due:** Saturday 12:00 AM
- **Total Points:** 100


> 🎥 **Recording your video:** Use Microsoft Clipchamp to record your camera, microphone, and screen, then export the completed recording as an `.mp4` file. Follow the [Microsoft Clipchamp Recording Guide](https://is251-course-guides.dobinyim.chatgpt.site/clipchamp-recording) before submitting in Moodle.

## 📈 Overview

In this assignment, you will investigate factors that may be associated with a publicly traded company’s stock price.

You will collect approximately two years of daily stock prices from Yahoo Finance, combine the stock data with three predictor variables, and use Excel to run a regression analysis. You will then explain what the results mean.

The purpose is not to predict whether someone should buy or sell the stock. Instead, you will practice preparing real-world data and determining whether selected variables are meaningfully related to stock-price changes.

## 🎯 Learning Objectives

By completing this assignment, you will learn how to:

- Collect and organize historical data from an online source.
- Clean copied data using Excel tables, sorting, filters, and formatting.
- Combine datasets by matching their Date columns.
- Use `VLOOKUP` with an exact match.
- Create and format a line chart.
- Run a multiple regression using the Analysis ToolPak or Microsoft Copilot.
- Interpret R-squared and p-values.
- Evaluate the limitations of a statistical model.
- Communicate your process and findings in a short video.

## 1. Choose a Unique Company

Select one publicly traded company from the Dow Jones Industrial Average, NASDAQ-100, or S&P 500. Your company must be different from every classmate’s choice. **SBUX is reserved for the instructor and is not available.** Confirm with the instructor that your ticker is available before collecting data.

## 2. Retrieve Daily Stock Data in Excel

Use Excel’s `STOCKHISTORY` function to retrieve about two years of daily dates and closing prices. For example, this formula retrieves Microsoft data:

```excel
=STOCKHISTORY("XNAS:MSFT",EDATE(TODAY(),-24),TODAY(),0,1,0,1)
```

Replace `XNAS:MSFT` with your selected company’s exchange and ticker. The results include Date and Close columns and spill into nearby cells, so leave room below and to the right of the formula. Name the worksheet clearly, such as **Stock Data**. Confirm that the results contain at least 500 daily records, valid dates, and numeric closing prices.

`STOCKHISTORY` requires an eligible Microsoft 365 subscription. If the function is unavailable in your Excel, contact the instructor before using another data collection method. See [Microsoft’s STOCKHISTORY documentation](https://support.microsoft.com/en-us/excel/functions/stockhistory-function?utm_source=chatgpt.com).

## 3. Clean and Organize the Stock Data

Use the following Excel features:

- **Excel Table (`Ctrl+T`)** to organize the dataset
- **Sort** to arrange dates from oldest to newest
- **Remove Duplicates** to ensure each date appears once
- **Date Formatting** to ensure Excel recognizes the dates correctly
- **Filters** to find blanks, errors, or unusual values
- **Descriptive worksheet names** such as `Stock Data`

Before continuing, confirm that:

- The Date column contains valid Excel dates.
- The Close column contains numbers.
- No headings or notes appear between data rows.
- The worksheet contains at least 500 stock-price records.

## 4. Retrieve Predictor Data

Choose three numeric predictors that may be associated with your company’s closing price. Retrieve each predictor’s dated history using `STOCKHISTORY`. Put each predictor on its own clearly named worksheet, retain the dates and values, and record the source.

If you use a broad-market predictor and Excel cannot retrieve the index’s historical data, you may use one of these tracking ETFs as a proxy. Label the ETF as a proxy; its prices are not the index values.

**SPY — S&P 500 tracking ETF:**
```excel
=STOCKHISTORY("ARCX:SPY",$A$1,$A$2,0,1,0,1)
```

**QQQ — Nasdaq-100 tracking ETF:**
```excel
=STOCKHISTORY("XNAS:QQQ",$A$1,$A$2,0,1,0,1)
```

**DIA — Dow Jones Industrial Average tracking ETF:**
```excel
=STOCKHISTORY("ARCX:DIA",$A$1,$A$2,0,1,0,1)
```

Enter the start date in A1 and the end date in A2 on each worksheet. Each formula returns the dates and closing prices.

## 5. Merge the Predictor Data Using VLOOKUP

Return to the stock-data worksheet and add one column for each predictor.

Your final table should have this structure:

| Date | Stock Close | Predictor 1 | Predictor 2 | Predictor 3 |
|---|---:|---:|---:|---:|

Use `VLOOKUP` to match each predictor with the stock data by Date.

Example using an Excel table:

```excel
=VLOOKUP([@Date],'Market Index'!$A$2:$B$600,2,FALSE)
```

Example using regular cell references:

```excel
=VLOOKUP(A2,'Market Index'!$A$2:$B$600,2,FALSE)
```

In the formula:

- `A2` or `[@Date]` is the stock date.
- The first column in the lookup range must contain predictor dates.
- The second column must contain predictor values.
- `2` returns the predictor value.
- `FALSE` requires an exact date match.

Copy the formula down for every stock record. Repeat the process for all three predictors.

### Check Your Matches

Use Excel’s filters and error checking to find `#N/A` results. These usually indicate that a predictor did not have data for that date.

Do not replace missing values with zero. A zero would be treated as a real measurement and could distort the regression. Check the date formats first, and then remove rows that still contain missing predictor values.

## 6. Create a Stock-Price Chart

Create a line chart showing how the company’s closing stock price changed during the two-year period.

The chart must include:

- A descriptive title
- Date on the horizontal axis
- Closing price on the vertical axis
- Clearly labeled axes
- A readable and professional format

## 7. Run the Regression

Choose one of the following methods.

### Option A: Analysis ToolPak

Use Excel’s **Data Analysis ToolPak** to run a regression:

- **Dependent variable:** the company’s closing stock price
- **Independent variables:** the three predictor columns

Place the regression output on a new worksheet named `Regression Results`.

### Option B: Microsoft Copilot

Open the completed table in Excel 365 and select Copilot. Replace the bracketed items in this prompt with your exact column names:

> Using my Excel table, run a multiple regression with **[Company Close]** as the dependent variable and **[Predictor 1]**, **[Predictor 2]**, and **[Predictor 3]** as the independent variables. Exclude rows with missing values. Show the number of observations, coefficients, R-squared, adjusted R-squared, and p-values. Explain the results in simple language and identify any data-quality concerns.

Review Copilot’s response and confirm that it used the correct dependent and independent variables. Place or copy the results into a worksheet named `Regression Results`.

## Create Daily Predictions and Compare Them with Actual Prices

Create columns for **Actual Close**, **Predicted Close**, and **Residual**. Use a rolling 20-trading-day linear trend to predict each day’s closing price from earlier dates and prices. If dates are in column A and actual closing prices are in column B, enter this formula in C22 and fill down:

```excel
=FORECAST.LINEAR(A22,$B$2:B21,$A$2:A21)
```

In D22, calculate the residual, then fill down:

```excel
=B22-C22
```

Compare the predicted and actual closing prices by date. A positive residual means the actual close was higher than predicted; a negative residual means it was lower. This time-trend forecast is separate from the multiple regression that uses your three predictors.

Use the provided **SBUX Demo-solution.xlsx** as a sample of daily actual, predicted, and residual columns. SBUX is the instructor’s sample and remains unavailable as a student company choice.

## 8. Interpret the Results

Provide concise written answers to the following questions:

1. What company and stock symbol did you select?
2. Which three predictors did you select, and why might each be related to the stock price?
3. What is the model’s R-squared value?
4. In your own words, what does the R-squared value indicate?
5. Which predictors have p-values below `0.05`?
6. Based on the p-values, which predictors appear statistically significant?
7. Did any results surprise you? Explain briefly.
8. What is one important limitation of your data or regression model?
9. Did you use the Analysis ToolPak or Microsoft Copilot?

Do not provide a Buy, Sell, or Hold recommendation.

## 📤 Submission Requirements

Submit the following:

- Your completed Excel workbook (`.xlsx`)
- [Complete the Excel Forecasting response form](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=jwquMN88_USvNCeL9jm4XZxxOpXwxOZDse9j-9iVSRdUNzE4NEdNTTBUQjFPSUZBNFFEMEhSQ0RWUy4u)
- A **3–5 minute video demonstration**

The Excel workbook must contain:

- The original stock-data worksheet
- Separate worksheets for predictor data
- The final merged dataset
- Working `VLOOKUP` formulas
- A stock-price line chart
- Regression results
- Clearly labeled worksheets and columns
- Citations or links for all data sources

## 🎥 Video Demonstration

### Video Walkthrough (3–5 minutes)

Teach a classmate how to follow your analysis. Show your company’s `STOCKHISTORY` formula, demonstrate a working exact-match VLOOKUP, and explain your chart and regression results. Show how you compared daily predicted and actual closing prices, then explain one finding and one limitation using evidence from your workbook.

You may prepare a script, but don’t read it aloud. Use brief notes if helpful. Connect a few of your Form responses to the work you show. Don’t read the questions and answers one by one.

> **Form Submission Reminder**\
> After submitting the Microsoft Form, select the checkbox to receive a confirmation email and make sure it arrives. You don’t need to submit the email; keep it as your record of submission. You may submit the Form more than once before the deadline. The latest submission received by the deadline will be used for grading.

## ✅ Grading Rubric — 100 Points

| Criterion | Excellent | Good | Needs Improvement | Not Met | Points |
|---|---|---|---|---|---:|
| **Stock Data Collection** | Retrieves the selected eligible company’s most recent two-year daily Date and Close history with a working `STOCKHISTORY` formula and at least 500 valid records. | Data is mostly complete with a minor date-range, formula, or record issue. | Data is incomplete, has fewer than 500 records, or contains significant retrieval problems. | Stock data or usable retrieval is missing. | 15 |
| **Data Cleaning and Organization** | Dates and values are valid, duplicates are removed, data is sorted and clearly organized, and worksheets are named and labeled. | Data is generally clean and organized with minor issues. | Multiple cleaning, date, duplicate, or organization issues remain. | Data is disorganized or unusable. | 10 |
| **Predictor Selection and Sources** | Includes three numeric predictors with dated histories, clearly named worksheets, recorded sources, and proxy labels when applicable. | Three predictors are present with minor explanation, date, or source gaps. | Predictors or supporting histories are incomplete or weakly documented. | Predictors or sources are missing. | 10 |
| **VLOOKUP and Date Matching** | Working exact-match VLOOKUP formulas match all three predictors by date; unmatched dates are checked and handled without substituting zero. | Most formulas and matches work with minor errors. | Several formula or matching errors affect the merged data. | VLOOKUP matching is missing or unusable. | 10 |
| **Chart Quality** | Stock-price line chart has readable formatting, a descriptive title, and labeled date and closing-price axes. | Chart is mostly correct with minor formatting or labeling issues. | Chart is incomplete or difficult to interpret. | Chart is missing. | 5 |
| **Daily Forecast and Residual Comparison** | Uses the rolling 20-trading-day `FORECAST.LINEAR` method to produce daily predicted closes and residuals, compares predicted with actual closes by date, and correctly explains residual direction. | Forecast, comparison, and residuals are present with minor errors or omissions. | Forecasting or comparison is incomplete, difficult to follow, or contains substantial errors. | Daily predictions and actual-price comparison are missing. | 10 |
| **Regression Analysis** | Regression uses the correct company close and three predictors and includes the required observations, coefficients, R-squared, adjusted R-squared, and p-values. | Regression is mostly correct with minor omissions. | Variable selection or output has errors that reduce reliability. | Regression is missing or unusable. | 15 |
| **Interpretation and Limitations** | Accurately explains R-squared and p-values, identifies significant predictors, discusses a result, and states a meaningful limitation without giving an investment recommendation. | Interpretation is generally correct with minor gaps. | Explanations are limited or contain notable errors. | Interpretation is missing or substantially incorrect. | 10 |
| **Video Demonstration** | Teaches and demonstrates stock data retrieval, date matching, and analysis; explains the daily predicted-versus-actual comparison and selected results using workbook evidence in 3–5 minutes. | Covers most required steps with minor omissions. | Mostly summarizes results or gives little guidance on how to repeat the process. | Missing or does not meaningfully demonstrate the analysis. | 10 |
| **Professionalism and Submission Completeness** | Workbook, form, and video are complete, clearly labeled, reviewable, and include sources. | Submission is mostly complete with minor issues. | Several required elements or labels are missing. | Submission is substantially incomplete. | 5 |
| | | | | **Total** | **100** |

| Criterion | Excellent | Good | Needs Improvement | Not Met | Points |
|---|---|---|---|---|---:|
| **Stock Data Collection** | Correct company data, most recent two-year period, at least 500 records, and only Date and Close retained | Mostly complete with minor date-range or cleaning issues | Incomplete period, fewer than 500 records, or unnecessary columns remain | Minimal or missing stock data | 15 |
| **Data Cleaning and Organization** | Dates and values are valid, duplicates removed, tables and filters used, and worksheets clearly organized | Data is generally clean with minor issues | Multiple formatting, duplicate, or organization problems | Data is disorganized or unusable | 10 |
| **Predictor Selection and Sources** | Three meaningful predictors are included, explained, and properly sourced | Three predictors included with minor explanation or citation gaps | Predictors are incomplete or weakly justified | Predictors or sources are missing | 10 |
| **VLOOKUP and Date Matching** | All predictors are accurately matched by Date using working exact-match VLOOKUP formulas | Most formulas work with minor unmatched records or errors | Several formula or matching errors | VLOOKUP is missing or does not work | 15 |
| **Chart Quality** | Line chart is accurate, readable, labeled, and professionally formatted | Chart is mostly correct with minor formatting issues | Chart is incomplete or difficult to interpret | Chart is missing | 5 |
| **Regression Analysis** | Regression uses the correct dependent and independent variables and includes complete output | Regression is mostly correct with minor errors | Incorrect selections or incomplete results reduce reliability | Regression is missing or unusable | 15 |
| **Interpretation and Limitations** | R-squared and p-values are accurately explained; findings and limitations are thoughtful | Interpretation is generally correct with minor gaps | Explanations show limited understanding or contain errors | Interpretation is missing | 15 |
| **Video Demonstration** | Teaches and demonstrates stock data retrieval, date matching, and analysis; explains the daily predicted-versus-actual comparison and selected results using workbook evidence. | Covers most required steps with minor omissions. | Mostly summarizes results or gives little guidance on how to repeat the process. | Missing or does not meaningfully demonstrate the analysis. | 10 |
| **Professionalism and Submission Completeness** | All files are submitted, clearly named, well organized, and properly cited | Submission is mostly complete with minor issues | Several required elements are missing or unclear | Submission is substantially incomplete | 5 |
|  |  |  |  | **Total** | **100** |

