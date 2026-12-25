# Social Media Campaign Performance Dashboard

A Power BI project that evaluates ad spend, clicks, and approved conversions across three social media campaigns, by age group, gender, and interest.

![Power BI social media campaign dashboard showing spend, clicks, CTR, CPC and ROI cards, filters, and charts by gender, age, interest and campaign](SOCIAL%20MEDIA%20CAMPAIGN%20PERFORMANCE%20DASHBOARD%20SCREENSHOT.png)

## Overview

This project measures how marketing spend turns into impressions, clicks, and approved conversions. It focuses on:
- spend efficiency
- click-through performance
- conversion results
- audience segment comparison
- campaign-level comparison

---

## Project Objective

The core objective is to answer a practical business question:

**How effectively does the ad budget turn impressions into clicks and approved conversions, and which audiences and campaigns do it at the lowest cost?**

---

## Dataset Summary

The dashboard uses `data.csv`, where each row is one ad.

| Item | Value |
|---|---:|
| Rows in the CSV | 1,143 |
| Rows used in the dashboard | 761 |
| Columns | 15 |
| Reporting dates | 17 to 30 August 2017 |
| Campaigns | 916, 936, 1178 |

The columns are:
- **Ad and campaign:** `ad_id`, `campaign_id`, `fb_campaign_id`
- **Dates:** `reporting_start`, `reporting_end`
- **Audience:** `age`, `gender`, `interest1`, `interest2`, `interest3`
- **Results:** `impressions`, `clicks`, `spent`, `total_conversion`, `approved_conversion`

The other 382 rows have no campaign IDs, which shifts their values into the wrong columns. Power Query filters them out, so **every figure below covers the same 761 rows as the dashboard**. See [Limitations](#limitations) for what this leaves out.

### Campaign performance at a glance

| Metric | Value | How it is calculated |
|---|---:|---|
| Total impressions | 78,513,588 | Sum of `impressions` |
| Total clicks | 11,674 | Sum of `clicks` |
| Total spend | $19,620.24 | Sum of `spent` |
| Total conversions | 1,645 | Sum of `total_conversion` |
| Approved conversions | 585 | Sum of `approved_conversion` |
| Click-through rate (CTR) | 0.0149% | Clicks ÷ impressions |
| Cost per click (CPC) | $1.68 | Spend ÷ clicks |
| Cost per approved conversion (CPA) | $33.54 | Spend ÷ approved conversions |

---

## Audience Analysis

### Age segment comparison

| Age Group | Impressions | Clicks | Spend | Approved conversions | CTR | CPA |
|---|---:|---:|---:|---:|---:|---:|
| 30-34 | 35,678,593 | 4,433 | $7,693.22 | 328 | 0.0124% | $23.45 |
| 35-39 | 20,165,377 | 3,005 | $5,145.52 | 129 | 0.0149% | $39.89 |
| 40-44 | 15,881,589 | 2,660 | $4,337.63 | 82 | 0.0167% | $52.90 |
| 45-49 | 6,788,029 | 1,576 | $2,443.87 | 46 | 0.0232% | $53.13 |

### Gender comparison

| Gender | Impressions | Clicks | Spend | Approved conversions | CTR | CPA |
|---|---:|---:|---:|---:|---:|---:|
| M | 72,026,301 | 9,989 | $17,170.03 | 481 | 0.0139% | $35.70 |
| F | 6,487,287 | 1,685 | $2,450.21 | 104 | 0.0260% | $23.56 |

### Campaign comparison

| Campaign ID | Impressions | Clicks | Spend | Approved conversions | CTR | CPA |
|---|---:|---:|---:|---:|---:|---:|
| 1178 | 69,902,476 | 9,577 | $16,577.16 | 378 | 0.0137% | $43.85 |
| 936 | 8,128,187 | 1,984 | $2,893.37 | 183 | 0.0244% | $15.81 |
| 916 | 482,925 | 113 | $149.71 | 24 | 0.0234% | $6.24 |

---

## Key Insights from the Data

1. **The 30-34 group converts best.** It has the most approved conversions (328 of 585) and the lowest CPA of any age group, at $23.45.
2. **More clicks do not mean more conversions.** The 45-49 group has the highest CTR but also the highest CPA, at $53.13.
3. **Male audiences bring most of the volume in the dashboard**, with 86% of clicks and 82% of approved conversions. CPA is lower for women ($23.56) than for men ($35.70) here, but this reverses when all 1,143 rows are included (see [Full-data check](#full-data-check)).
4. **Campaign 1178 is the largest, not the most efficient.** It took 84% of the spend and produced 65% of approved conversions, with the highest CPA of the three campaigns.
5. **Campaign 936 combines useful volume with a low CPA**, with 183 approved conversions at $15.81 each. Campaign 916 is cheaper still, but on only $149.71 of spend.

### Full-data check

`data_corrected.csv` moves the values in the 382 shifted rows back to their proper columns. Using all 1,143 rows gives:

| Segment | Spend | Approved conversions | CTR | CPA |
|---|---:|---:|---:|---:|
| All rows | $58,705.23 | 1,079 | 0.0179% | $54.41 |
| 30-34 | $15,252.40 | 494 | 0.0139% | $30.88 |
| 35-39 | $11,112.43 | 207 | 0.0168% | $53.68 |
| 40-44 | $11,589.73 | 170 | 0.0195% | $68.17 |
| 45-49 | $20,750.67 | 208 | 0.0217% | $99.76 |
| M | $24,202.61 | 584 | 0.0145% | $41.44 |
| F | $34,502.62 | 495 | 0.0208% | $69.70 |

The age findings hold: 30-34 still has the lowest CPA and 45-49 the highest. The gender finding does not. Campaigns cannot be compared this way because the corrected rows have no campaign ID.

---

## Business Implications

These are ideas to test, not proven outcomes:
- Protect the budget for the 30-34 audience, which has the lowest CPA by age.
- Test a higher budget for campaign 936, and check whether its CPA stays low as spend grows.
- Avoid shifting budget by gender based on the dashboard alone, because the result changes with the full data.
- Review campaign 1178, where most of the money goes at the highest cost per approved conversion.
- Look at what happens after the click for the 45-49 group, which clicks often but converts at a high cost.

---

## Dashboard Features

The report has one page with these visuals:

| Visual | What it shows |
|---|---|
| KPI cards | Total spend, total clicks, CTR, CPC, and ROI |
| Filters | One slicer with levels for age, gender, campaign, and month |
| Total Spend & Total Clicks by Gender | Spend and clicks for men and women |
| Campaign Reach vs Engagement Drop-off | A funnel from impressions to clicks to approved conversions |
| Campaign Performance (Aug 2017) | Spend and clicks by month; the data has only one month |
| ROI by Interests | The ROI measure by interest code |
| ROI by Campaign_ID | The ROI measure by campaign |
| CTR (%) by Age | Click-through rate by age group |
| Total Spend, Approved_Conversions and Impressions by Campaign_ID | A bubble chart comparing the three campaigns |

CPA is calculated in this README and is not shown on the dashboard.

### DAX measures

```dax
Total Spend = SUM('data'[spent])
Total Clicks = SUM('data'[clicks])
CTR (%) = DIVIDE([Total Clicks], [Total Impressions], 0) * 100
CPC = DIVIDE([Total Spend], [Total Clicks], 0)
ROI = DIVIDE(SUM('data'[approved_conversion]) - [Total Spend], [Total Spend], 0)
```

The CTR card shows 0.01 because the value, 0.0149%, is rounded to two decimals.

---

## File Structure

```text
social-media-campaign-power-bi-dashboard/
├── README.md
├── LICENSE
├── data.csv
├── data_corrected.csv
├── SOCIAL MEDIA CAMPAIGN PERFORMANCE DASHBOARD.pbix
└── SOCIAL MEDIA CAMPAIGN PERFORMANCE DASHBOARD SCREENSHOT.png
```

---

## How to Use

### Open the dashboard

1. Download the repository with **Code > Download ZIP** and extract it, or clone it:

   ```bash
   git clone https://github.com/SATVIK-PANDEY-MITB/social-media-campaign-power-bi-dashboard.git
   ```

2. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).
3. Open `SOCIAL MEDIA CAMPAIGN PERFORMANCE DASHBOARD.pbix`. The data is stored inside the file, so you can view the report without connecting to the CSV.
4. Use the **Filters** slicer to explore results by age, gender, and campaign.

### Refresh the data

The report points to the CSV's location on the author's computer, so set your own path before refreshing:

1. Go to **Home > Transform data > Data source settings**.
2. Select the CSV source and click **Change Source**.
3. Browse to your copy of `data.csv`, then click **OK** and **Close**.
4. Click **Apply changes** if prompted, or **Refresh**.

Dates in the CSV use the day/month/year format (`DD/MM/YYYY`). If you get date errors, go to **File > Options and settings > Options > Current File > Regional Settings**, choose a day-first locale such as English (India) or English (United Kingdom), and refresh again.

---

## Tools and Technologies

- Microsoft Power BI Desktop for the report and visuals
- Power Query for data import, type changes, and filtering
- DAX for the KPI measures
- CSV as the data source
- GitHub for repository hosting

---

## Limitations

- **The dashboard covers only part of the ad spend.** If the values in the 382 excluded rows are moved back to their proper columns, those rows hold about $39,085 of spend and 494 approved conversions, compared with $19,620 and 585 in the dashboard. The corrected data is in `data_corrected.csv`, but the dashboard still uses `data.csv`.
- **The ROI measure is not a financial return.** The dataset has no revenue, so the measure compares the number of approved conversions with the amount spent, as if each conversion were worth $1. Its value of -0.97 should not be read as a 97% loss. CPA is the better guide to efficiency here.
- The data covers only 14 days, so it cannot show long-term trends.
- The interest columns contain numeric codes, and the repository has no key explaining them.
- The CSV does not state a currency; amounts are shown in dollars.
- The original source and license of the dataset are not recorded in this repository.

---

## Conclusion

The dashboard shows that the biggest segments are not always the most efficient ones. The 30-34 age group leads on both volume and cost, while campaign 1178 brings the most conversions at the highest cost each. The next step suggested by the data is testing how budget is split, rather than simply spending more.

---

## License

The dashboard design and documentation are available under the [MIT License](LICENSE). The license does not cover `data.csv`, `data_corrected.csv` or the copy of that data inside the `.pbix` file, because the original source and license of the dataset are not recorded.

---

## Author

**Satvik Pandey**  
GitHub: [SATVIK-PANDEY-MITB](https://github.com/SATVIK-PANDEY-MITB)
