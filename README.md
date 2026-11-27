# Trading Comparables & Enterprise Value Analysis

## Project Overview

This project focuses on the valuation of leading US technology companies and their comparison with selected Indian IT companies using the Trading Comparables (Comps) methodology.

The analysis includes Enterprise Value (EV) calculations, EV/EBITDA multiples, P/E multiples and valuation benchmarking. The objective is to understand how the market values technology companies across different geographies and compare their relative valuation levels.

The model is developed using Microsoft Excel, with individual Enterprise Value bridges for five US technology companies and a separate trading comparables analysis for three Indian IT companies.

## Companies Covered

### US Technology Companies
1. Microsoft (MSFT)
2. Alphabet (GOOGL)
3. Oracle (ORCL)
4. Salesforce (CRM)
5. IBM (IBM)

### Indian IT Companies
1. Tata Consultancy Services (TCS)
2. Infosys (INFY)
3. HCL Technologies (HCLTECH)

**Valuation Date:** 31 July 2026  
**Currency:** USD millions for US company EV bridges; INR for Indian share prices  
**Tool Used:** Microsoft Excel

## Project Objectives

- Calculate Enterprise Value for selected US technology companies.
- Understand the components of Enterprise Value through individual EV bridges.
- Calculate EV/EBITDA and P/E valuation multiples.
- Calendarise EBITDA to December 2026 for the US peer group.
- Compare US technology companies with selected Indian IT companies.
- Calculate median valuation multiples for both peer groups.
- Understand differences in valuation levels across the two markets.

## Methodology

### 1. Enterprise Value Calculation

Enterprise Value represents the value of a company's core business available to all capital providers.

The following formula is used:

**Enterprise Value = Market Capitalisation + Total Debt − Cash and Cash Equivalents − Marketable Securities + Preferred Equity + Non-Controlling Interests**

Market Capitalisation is calculated as:

**Market Capitalisation = Share Price × Shares Outstanding**

Individual EV bridges have been prepared for Microsoft, Alphabet, Oracle, Salesforce and IBM.

### 2. EV/EBITDA Multiple

EV/EBITDA is used to compare company valuations relative to their operating earnings.

**EV/EBITDA = Enterprise Value / EBITDA**

For the US companies, EBITDA is calendarised to December 2026 using the respective fiscal-year periods.

### 3. EBITDA Calendarisation

Since the US companies have different financial year-ends, their EBITDA figures are adjusted to a common December 2026 period.

The calculation uses weighted portions of the relevant fiscal-year EBITDA forecasts.

| Company | Calendarisation Method |
|---|---|
| Microsoft | 6/12 FY2026 + 6/12 FY2027 |
| Alphabet | 100% FY2026 |
| Oracle | 5/12 FY2026 + 7/12 FY2027 |
| Salesforce | 1/12 FY2026 + 11/12 FY2027 |
| IBM | 100% FY2026 |

This provides a common calendar-year reference for comparing the US companies.

### 4. Price-to-Earnings (P/E) Multiple

P/E measures the price investors are willing to pay for each unit of a company's earnings.

**P/E = Share Price / Diluted EPS**

The model uses the latest reported annual diluted EPS for Microsoft, Oracle and Salesforce.

For Alphabet and IBM, the earnings figure is adjusted using:

**FY2025 Diluted EPS + H1 2026 Diluted EPS − H1 2025 Diluted EPS**

This incorporates interim reported earnings into the calculation.

The earnings periods are not identical across all five companies, and this should be considered when interpreting the P/E comparison.

### 5. Indian IT Peer Comparison

TCS, Infosys and HCL Technologies are included as Indian IT comparables.

Their share prices, P/E and EV/EBITDA multiples are sourced from external financial websites rather than independently constructed EV bridges.

The median valuation multiples are calculated for the Indian peer group and compared with the US peer group.

## Key Observations

- Microsoft and Alphabet trade at higher EV/EBITDA multiples than the US peer median in this analysis.
- Salesforce has the lowest EV/EBITDA multiple among the five US companies.
- IBM and Oracle have relatively lower EV/EBITDA multiples than Microsoft and Alphabet.
- Among the Indian IT companies, HCL Technologies has the highest EV/EBITDA and P/E multiples in the selected peer group.
- TCS has the highest P/E multiple among the three Indian peers, while Infosys has the lowest.
- The median EV/EBITDA multiple of the US peer group is approximately 13.29x, compared with 11.26x for the Indian peer group.
- The median P/E multiple of the US peer group is approximately 23.59x, compared with 17.15x for the Indian peer group.

These observations reflect the figures in the workbook and should not be interpreted as a conclusion that one market is necessarily overvalued or undervalued.

## Excel Workbook Structure

| Sheet | Description |
|---|---|
| Valuation Benchmarking | Compares US and Indian peer group valuation multiples |
| Trading Comps | Consolidated trading comparables analysis |
| India Comps | Indian IT peer data and company selection rationale |
| EV Bridge—Microsoft | Enterprise Value calculation and valuation multiples |
| EV Bridge—Alphabet | Enterprise Value calculation and valuation multiples |
| EV Bridge—Oracle | Enterprise Value calculation and valuation multiples |
| EV Bridge—Salesforce | Enterprise Value calculation and valuation multiples |
| EV Bridge—IBM | Enterprise Value calculation and valuation multiples |

## Data Sources

### Indian Companies

- [TCS – Yahoo Finance Key Statistics](https://finance.yahoo.com/quote/TCS.NS/key-statistics/)
- [Infosys – Yahoo Finance Historical Data](https://finance.yahoo.com/quote/INFY.NS/history/)
- [HCL Technologies – Sharekhan](https://www.sharekhan.com/stock/hcl-technologies-ltd)

The workbook identifies Finbox, Yahoo Finance and company annual or quarterly reports as sources for selected US company inputs. Exact source URLs and reporting dates for every individual input are not separately recorded in the workbook.

## Assumptions and Limitations

- The valuation analysis uses 31 July 2026 as the reference date.
- US company EV bridges are calculated using share prices, shares outstanding, debt, cash, marketable securities, preferred equity and non-controlling interests.
- US EV/EBITDA multiples use calendarised December 2026 EBITDA.
- Indian peer EV/EBITDA and P/E multiples are website-sourced and are not independently recalculated through detailed EV bridges.
- The US and Indian EV/EBITDA multiples may not use identical earnings periods or calculation conventions.
- P/E calculations use different reported earnings periods for certain US companies, as described in the methodology.
- The analysis is based on selected companies and does not represent the entire US or Indian technology sector.
- Market prices and financial information are historical inputs as of the valuation date and may change over time.

## Disclaimer

This project is prepared for academic and portfolio purposes. The valuation analysis is an independent financial modelling exercise and should not be considered investment advice or a recommendation to buy or sell any security.

---

**Author:** Daman  
**Areas of Interest:** Corporate Finance | Financial Modelling | Business Valuation | Equity Research
