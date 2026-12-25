![CSE Dividend Analyzer](Screenshots/cse-dividend-banner.webp)

# CSE Dividend Analyzer

**If a company declared a dividend of Rs. 4.50 per share, how much would land in my bank account?**

For Commercial Bank of Ceylon’s voting shares in FY2022, the answer was **Rs. 0**. The entire dividend was distributed in new shares. Although the bank declared dividends in all five years, only four included cash.

This was one of the reasons I wanted to explore dividend income beyond the reported yield.

I developed this Power BI dashboard to analyse dividend performance across 302 securities listed on the Colombo Stock Exchange (CSE) from FY2021 to FY2025, with a particular focus on income-oriented investors.

**Tools:** Python · Power Query · Power BI · DAX

### Download the Dashboard

[Download CSE Dividend Analyzer (.pbix) — Google Drive](https://drive.google.com/drive/folders/1tr_d0SWbHl4ra7dZNCUvASn_oQBlm0b8?usp=sharing)

Open the downloaded file using Microsoft Power BI Desktop. The dataset is already included, so no initial refresh is required.

---

## Dashboard Overview

### 01. Overview

Explore dividend participation across the market and filter results by financial year, GICS sector, industry group and share class. Drill-down functionality allows users to explore individual companies within each sector.

![Overview](Screenshots/1.png)

### 02. Opportunities

Compare stocks based on cash yield, dividend growth, payment frequency and consistency.

First Capital Treasuries recorded the highest average cash yield at 24.60%, although it paid cash in only three of the five years. This highlights why I included consistency and valid yield years alongside the rankings.

![Opportunities](Screenshots/2.png)

### 03. Stock Analysis

Examine individual dividend payments, distinguish between cash, scrip and elective dividends, and compare a stock’s performance with its industry average.

![Commercial Bank Stock Analysis](Screenshots/3.png)

<details>
<summary>View another example — ACL Cables PLC</summary>

![ACL Cables Stock Analysis](Screenshots/3.1.png)

</details>

### 04. Investment Simulator

Enter an investment amount, select a stock and choose a holding period to explore how a historical investment would have performed.

The simulator accounts for changes in shareholdings, dividend income, portfolio value and annualised returns.

![Commercial Bank Investment Simulation](Screenshots/4.png)

<details>
<summary>View additional investment scenarios</summary>

#### Ceylon Tobacco Company PLC

![Ceylon Tobacco Simulation](Screenshots/4.1.png)

#### First Capital Treasuries PLC

![First Capital Treasuries Simulation](Screenshots/4.2.png)

</details>

---

## Key Findings

- Of the 302 securities analysed, 201 declared dividends at least once, while 84 paid cash every year. Only 37 maintained an average cash yield of at least 5% alongside consistent payments.

- Of the 96 securities that declared dividends every year, 12 skipped cash payments at least once.

- The number of cash dividend payers increased from 145 in FY2024 to 165 in FY2025, the highest during the period.

- Consumer Staples accounted for 26 of the 84 consistent cash dividend payers.

- Of the 1,126 dividend events, 47 were settled entirely in shares, while another 40 combined cash and shares.

- Ceylon Tobacco Company recorded the highest payment frequency, declaring 24 cash dividends over five years.

- A simulated investment of Rs. 100,000 in Commercial Bank’s voting shares from December 2021 to December 2025 reached Rs. 308,541, including Rs. 22,470 in cash dividends.

---

## How I Built It

### Data Collection and Preparation

I used Python for web scraping and data extraction, collecting historical share prices, dividend announcements, company information and corporate actions from reliable sources that provide real-time market updates.

The records were cleaned and transformed using Power Query, then organised into related tables covering company details, annual performance, individual dividend events and corporate actions.

### Dashboard Development

I used Power BI and DAX to calculate dividend yields, growth, consistency, industry benchmarks and historical investment returns.

I also used AI assistance during the development process, particularly when working through complex DAX calculations, Python scripts and troubleshooting calculation errors.

The dashboard follows a consistent colour scheme across all four pages, with interactive filters, drill-down functionality and dynamic visual elements.

For example, the dividend growth chart automatically switches between year-on-year growth and compound annual growth rate (CAGR) depending on the selected financial years.

---

## Data Validation and Challenges

One of the most valuable learning experiences was working with a dataset I had compiled myself.

Since there was no independently verified dataset to rely on, I had to understand how different scenarios affected the calculations and manually cross-check selected records.

| Scenario | Approach |
| --- | --- |
| Multiple dividends within a year | Combined individual payments while retaining each event separately. |
| Missing year-end prices | Used the closest preceding closing price. Prices older than 30 days were excluded from yield calculations. |
| Voting and non-voting shares | Analysed each share class separately. |
| Cash and scrip dividends | Separated cash income from dividends distributed as shares. |
| Pre-listing periods | Excluded these periods from eligible years. |
| Different financial year ends | Assigned dividends to their respective financial years, even when paid later. |
| Share subdivisions and consolidations | Adjusted historical prices and dividends per share to maintain comparability. |
| Bonus issues | Accounted for changes in the number of shares held. |
| Rights issues | Flagged for individual review as participation requires additional investment. |

I also reconciled individual dividend records with annual totals to check for inconsistencies.

### Why Corporate Actions Matter

John Keells Holdings is a good example of how a share subdivision can affect dividend comparisons.

| | FY2024 | FY2025 |
| --- | ---: | ---: |
| Shares held | 100 | 1,000 |
| Dividend per share | Rs. 1.50 | Rs. 0.15 |
| Total dividend income | Rs. 150 | Rs. 150 |

Following the ten-for-one share subdivision, the dividend per share appeared to decline by 90%. However, the total income received by an investor holding the equivalent number of shares remained unchanged.

Situations like this helped me understand the importance of checking the underlying events before interpreting the results.

---

## Simulator Assumptions

- Shares are purchased at the recorded closing price of the selected starting year.
- Only whole shares are purchased, with any remaining balance retained as cash.
- Dividend eligibility is determined using ex-dividend dates.
- Cash dividends are retained without reinvestment.
- Scrip dividends increase the number of shares held.
- Elective dividends are assumed to be received in cash.
- Investors are assumed to decline rights issues.
- Taxes, brokerage fees and other transaction costs are excluded.
- Complex corporate actions, including mergers, buybacks and share exchanges, may require separate calculations.

---

## Disclaimer

This is a personal analytics project developed for educational and research purposes.

The dataset was independently compiled and has not been formally audited or peer-reviewed. Although selected records were manually cross-checked, missing information, older share prices, provisional adjustments and subsequent revisions may affect the results.

The investment simulator is based on historical information and simplified assumptions. Actual investor returns may differ.

Historical performance does not guarantee future dividend payments or investment returns. Nothing presented in this project constitutes investment advice.
