# Hospital Emergency Room Database

An interactive Power BI project for analyzing emergency room (ER) patient visits. The repository combines an ER admissions dataset, a Power BI report (`.pbix`), and dashboard screenshots to explore patient demographics, wait times, referrals, admission patterns, satisfaction scores, and operational trends.

## Project Overview

This project uses a CSV-based hospital ER dataset as the source for a Power BI dashboard. It is designed to help users identify patterns in ER activity and understand how patient and operational factors may relate to waiting time and outcomes.

### Key areas analyzed

- Patient demographics, including age, gender, and race
- Emergency department admission status
- Department referrals
- Patient wait times
- Patient satisfaction scores
- Admission dates and visit trends
- Binary flags for operational or clinical indicators

## Repository contents

| File | Description |
| --- | --- |
| `Hospital ER_Data.csv` | Source dataset containing hospital emergency room visit records |
| `powerbiproject.pbix` | Power BI report and dashboard built from the CSV data |
| `Screenshot 2026-08-18 110840.png` | Dashboard preview 1 |
| `Screenshot 2026-08-18 121017.png` | Dashboard preview 2 |
| `Screenshot 2026-08-18 121026.png` | Dashboard preview 3 |
| `Screenshot 2026-08-18 121036.png` | Dashboard preview 4 |

## Dashboard preview

![Hospital ER dashboard](Screenshot%202026-08-18%20110840.png)

![Hospital ER dashboard](Screenshot%202026-08-18%20121017.png)

![Hospital ER dashboard](Screenshot%202026-08-18%20121026.png)

![Hospital ER dashboard](Screenshot%202026-08-18%20121036.png)

## Dataset

The source file is `Hospital ER_Data.csv`. It contains one record per patient visit and includes fields describing the patient's identity or initials, admission date, demographic characteristics, referral department, admission flag, satisfaction score, waiting time, and additional status indicators.

The CSV includes missing values and a mix of text, numeric, Boolean, and date/time fields. Depending on the Power BI model used, columns may require data type conversion or cleaning before use.

> [!IMPORTANT]
> The dataset contains patient identifiers and personal demographic information. Do not publish or share it without confirming that it is synthetic/anonymized or that handling and redistribution are authorized. The repository owner should also review the data for privacy and compliance requirements before external use.

## Open the Power BI report

1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Download or clone this repository.
3. Open `powerbiproject.pbix` in Power BI Desktop.
4. If prompted to update the data source, browse to `Hospital ER_Data.csv` and select the local copy.
5. Refresh the report after changing the source path.

## Example uses

- Compare ER activity across dates and demographic groups
- Review patient satisfaction and wait-time distributions
- Analyze admission versus non-admission rates
- Explore department referral patterns
- Filter dashboards by gender, age, race, admission status, or other available fields

## Data preparation recommendations

For reuse or further analysis:

- Convert `Patient Admission Date` to a date/time data type
- Convert age and wait-time columns to whole numbers or decimals
- Convert Boolean-like fields to true/false values
- Standardize missing values and blank text
- Remove direct identifiers from public or shared datasets
- Create date dimensions and calculated measures for stronger time-based analysis

## Tools

- **Microsoft Power BI** — dashboard and visual analysis
- **CSV** — source data format
- **GitHub** — version control and project sharing

## Author

Created by [Ameeghai](https://github.com/Ameeghai).

## License

No license has been added to this repository. All rights are reserved by default unless a license is explicitly provided.
