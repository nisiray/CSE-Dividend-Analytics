![CSE Dividend Analyzer covering FY2021–2025, 302 securities and 1,126 dividend events](Screenshots/cse-dividend-banner.webp)

# CSE Dividend Analyzer

**If a company declared a dividend of Rs. 4.50 per share, how much would land in my bank account?**

For someone holding Commercial Bank of Ceylon’s voting shares in FY2022, the answer was **Rs. 0**. The bank distributed the full Rs. 4.50 in new shares. It declared a dividend in all five years I studied, but only four of those years included cash. That’s why the dashboard shows **80% cash consistency**.

I built this Power BI report for anyone looking at the Colombo Stock Exchange (CSE) for dividend income. I wanted to know who paid regularly, how much came in cash and what I would have received if I’d held the shares for several years.

**Python · Web Scraping · Data Validation · Power Query · Power BI · DAX**

[Dashboard Walkthrough](#dashboard-walkthrough) · [Seven Findings](#seven-findings) · [Data Checks](#how-i-checked-the-data) · [Simulator Assumptions](#what-the-simulator-assumes) · [Opening the Report](#opening-the-report)

---

## Dashboard Walkthrough

### Overview

Of the **302 securities** I tracked, **201** declared at least one dividend between FY2021 and FY2025. Only **84** paid cash every year. When I added a minimum average cash yield of 5%, the list came down to **37**.

Use the filters to narrow the results by financial year, GICS sector, industry group or share class. On the sector chart, drill down from a sector to an industry group and then to a company.

![Overview showing 302 securities, 201 dividend payers, a 3.06% average total yield and 84 consistent cash payers](Screenshots/1.png)

### Opportunities

The first thing I check here is how many years went into an average. First Capital Treasuries topped the list at **24.60%**. That average used four years of valid prices, and the company paid cash in only three of the five years. So the stock with the highest yield missed my consistency screen.

The screener also shows growth in dividends per share (DPS), payment frequency and the most recent streak of consecutive cash-paying years.

![Opportunities page with cash yield leaders, dividend growth rankings and the sortable dividend screener](Screenshots/2.png)

### Stock Analysis

Select a ticker to see its company name, logo, share class, trading status and payment history. The chart on the left separates cash, scrip and elective dividends. The chart on the right compares the selected share’s total yield with the average for the other securities in its industry group.

![Commercial Bank voting shares showing 7.40% average total yield and 80% cash consistency](Screenshots/3.png)

<details>
<summary><strong>Compare Commercial Bank with ACL Cables</strong></summary>

ACL Cables paid cash in all five years, yet its cash DPS fell at a compound annual rate of 3.78%. A company can pay consistently while the amount per share declines.

![ACL Cables showing 100% cash consistency and negative 3.78% annualised cash DPS growth](Screenshots/3.1.png)

</details>

### Investment Simulator

Enter an amount in rupees, choose a ticker and select the starting and ending financial years. The simulator tracks the shares held, cash dividends, portfolio value, profit or loss and annualised return.

To reproduce the example below, enter **100000**, select **COMB.N0000** and choose **2021** and **2025**.

![Commercial Bank simulation from FY2021 to FY2025 showing 1,425 final shares and Rs. 22,470 in cash dividends](Screenshots/4.png)

<details>
<summary><strong>See two more Rs. 100,000 simulations from FY2022 to FY2025</strong></summary>

| Security | Shares bought | Final shares | Cash dividends | Ending portfolio value |
| --- | ---: | ---: | ---: | ---: |
| Ceylon Tobacco Company | 160 | 160 | Rs. 79,388.80 | Rs. 355,468.80 |
| First Capital Treasuries | 3,571 | 14,284 | Rs. 265,682.40 | Rs. 594,226.40 |

For First Capital Treasuries, a four-for-one share split explains the jump in the number of shares. The investor didn’t put in more money.

![Ceylon Tobacco Company simulation with an unchanged share count](Screenshots/4.1.png)

![First Capital Treasuries simulation showing the change in holdings after a share split](Screenshots/4.2.png)

</details>

---

## Seven Findings

1. **One in eight regular dividend payers skipped cash at least once.** That’s 12 of the 96 securities that declared a dividend every year.

2. **FY2025 had the most cash payers.** The count rose from 145 in FY2024 to 165 in FY2025. The Overview chart shows 148 for FY2024 because it includes all forms of dividend.

3. **Consumer Staples had the most consistent payers.** The sector accounted for 26 of the 84 securities that paid cash every year, just under a third of the total.

4. **47 payouts came entirely in shares.** The remaining events included 1,038 cash payments, 40 that combined cash and shares, and one that gave investors a choice.

5. **Ceylon Tobacco Company declared 24 cash dividends.** That was the highest count in the dataset, averaging 4.8 payments a year.

6. **John Keells Holdings paid the same amount on an equivalent holding after its split.** In FY2024, 100 shares earned Rs. 1.50 each. After the ten-for-one split, 1,000 shares earned Rs. 0.15 each in FY2025. Both worked out to **Rs. 150**.

7. **A simulated Rs. 100,000 investment in Commercial Bank ended at Rs. 308,541.45.** From 31 December 2021 to 31 December 2025, scrip dividends increased the holding from 1,261 to 1,425 voting shares. The final value included Rs. 286,068.75 in shares, Rs. 22,470 in cash dividends and Rs. 2.70 left over from the purchase.

---

## How I Built It

I used **Python** for web scraping and data extraction. I collected dividend announcements, share prices and company information from reliable sources that provide real-time market updates. The report uses a historical snapshot covering five completed financial years.

In **Power Query**, I cleaned the records, matched tickers to share classes and linked individual payments to annual totals. I kept the original prices and DPS alongside their adjusted values so I could trace a result back to the figures I started with.

### Data Model

| Part of the model | What it contains |
| --- | --- |
| Company and Share Master | 281 companies across 11 sectors and 20 industry groups, with 281 voting and 21 non-voting securities |
| Annual Data | 1,510 security-year records, including prices, actual trading dates, payment counts and adjusted DPS |
| Dividend History | 1,126 individual events with financial years, ex-dividend dates and settlement types |
| Corporate Actions | 239 records covering changes in share counts and other events that may need individual review |
| Date and Simulator Tables | Financial years, event dates, investment amounts and the selected holding period |

### DAX and Dynamic Elements

I wrote **111 DAX measures** covering dividend yields, growth, consistency, industry comparisons, data quality and investment simulations.

One feature I particularly enjoyed building was the growth chart. Pick one year and it shows the year-on-year change in cash DPS. Pick several and it switches to the compound annual growth rate (CAGR) between the first and last years. The title changes with the calculation.

Selecting FY2021 alone brings up an insufficient history message.

Other dynamic elements include:

- Company logos and stock information based on the selected ticker
- Dynamic KPI values and supporting labels
- Automatic industry benchmarking
- Interactive sector and industry drill-downs
- Investment calculations based on user inputs
- Validation messages for invalid investment scenarios

### Dashboard Design

I experimented with a modern interface while keeping the layout consistent across all four pages. Teal marks the active tab, the icons match the colours of the figures, and each page has its own reset button.

I wanted users to move from a market-level overview to an individual investment scenario without having to understand the calculations behind every visual.

---

## How I Checked the Data

My biggest takeaway was learning how to defend a number I’d calculated myself.

If someone asked why a stock showed a dividend but no cash, I wanted to be able to pull up the actual event and explain it.

I manually checked selected cases, including multiple payouts in one year, missing year-end trades and changes in share count.

I also compared the adjusted event amounts with the annual totals. They matched across all **763 ticker and financial year combinations** with a recorded event.

That checks the arithmetic between the two tables. An error in the original record could still appear in both.

<details>
<summary><strong>How the calculations handle unusual cases</strong></summary>

| Scenario | How I handled it |
| --- | --- |
| Several payments in one year | Interim and final dividends add to annual DPS. Three cash payments still count as one cash-paying year. |
| Cash, scrip or a choice | Scrip means payment in shares. An elective payout gives the investor a choice. The cash consistency measure requires positive adjusted cash DPS, so an elective-only event doesn’t qualify on its own. |
| A payment falls in a later year | The annual view follows the financial year the dividend covers. The event chart uses the ex-dividend date. That’s why an April 2026 event can appear under FY2025. |
| A blank or a zero | Years before listing and a financial year transition are excluded from eligible years. A confirmed year without a dividend counts as zero. |
| Shorter listing history | Cash consistency divides cash-paying years by eligible years. A newer listing can score 100% and still miss the five-year screen, which requires a cash payment in every selected year. |
| No trade at year-end | I used the closest earlier close. Yield calculations exclude missing or non-positive prices and closes more than 30 days old. A blank yield doesn’t tell you whether a dividend was paid. |
| Cash yield versus total yield | Both use the eligible adjusted closing price. Cash yield uses adjusted cash DPS. Total yield also includes scrip and elective amounts. The Overview’s 3.06% gives equal weight to each year’s average total yield. |
| Dividend growth | CAGR needs positive cash DPS at both ends. A small starting amount can produce a large growth rate, and a skipped year in the middle can go unnoticed. The streak column helps spot gaps. |
| Splits, consolidations and bonus issues | I adjusted historical prices and DPS to keep them on the same share basis. The model retains the original amounts for comparison. |
| Suspended securities | Nine were marked as suspended in this snapshot. I kept their history. A recorded price doesn’t guarantee someone could trade at that price. |

</details>

---

## What the Simulator Assumes

- It buys whole shares at the recorded starting close and keeps any unused cash. It uses the actual trading dates for the selected years. These prices can be older than the 30-day limit used for yields.

- A dividend counts when its ex-dividend date falls after the purchase date and on or before the end date. The cash may reach the investor later.

- Cash dividends stay in cash. For elective dividends, the investor takes cash. Scrip dividends increase the share count used for later payouts.

- The model rounds holdings down to whole shares after each supported action. It handles up to four events on distinct dates involving splits, consolidations, bonus issues or scrip dividends. More complex cases can return a blank.

- I flagged rights issues for individual review. The simulation assumes the investor declines the offer. It excludes taxes, trading fees and the effects of mergers, share exchanges and buybacks.

---

## Opening the Report

The screenshots above show the original Power BI report. For the interactive version, you’ll need the PBIX file.

1. Download `CSE Dividend Analyzer.pbix` from the Releases section.
2. Open the file in Power BI Desktop.
3. Start on **Overview** and select **Reset** to clear the page filters.
4. Try the Commercial Bank example under **Investment Simulator**.
5. Switch to **Stock Analysis** to inspect the individual payments.

The PBIX includes the imported data. You can start exploring without refreshing.

A refresh requires the original Excel and CSV inputs and updated source paths in Power Query. The extraction scripts and source files are separate from this report.

---

## Disclaimer

I compiled this dataset for a personal learning project. It hasn’t been independently audited or peer-reviewed. My manual checks covered selected cases, and **34 dividend events still have provisional adjustments**.

Missing records, later corrections and older prices may affect yields, rankings and simulated returns.

The 5% threshold is a filter I chose for this analysis. The report provides historical information only. It doesn’t offer investment advice, provide live quotes or predict future payouts.

Anyone using these figures for investment decisions should independently verify them against the latest available disclosures.
