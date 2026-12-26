# London Cycle-Hire Demand Dashboard (Excel)

An interactive Excel dashboard showing when Londoners hired bikes in 2015 and 2016, and how demand differed by hour, season and weather.

![Preview of the London cycle-hire dashboard](dashboard_preview.png)

*Preview redrawn from the workbook's PivotTable results. Open the Excel file to use the interactive slicers.*

## Business problem

Cycle-hire operators need bikes and empty docking spaces in the right place at the right time. This project asks: **when, and in what conditions, was demand highest and lowest?**

**Intended audience:** a London cycle-hire operations planner.

## Data

| | |
|---|---|
| **Dataset** | [London Bike Sharing dataset](https://www.kaggle.com/datasets/hmavrodiev/london-bike-sharing-dataset), compiled by Hristo Mavrodiev on Kaggle |
| **Original sources** | [Transport for London Open Data](https://tfl.gov.uk/info-for/open-data-users/our-open-data), Freemeteo weather data and UK Government bank holidays |
| **Analysis period** | 4 January 2015 to 31 December 2016 |
| **Size** | 17,414 hourly rows in the file; 17,342 used in the dashboard |

The 72 rows from January 2017 are left out of the dashboard because they cover only three days.

**Powered by TfL Open Data.** The data belongs to its providers. See [NOTICE.md](NOTICE.md).

## Data cleaning

- Set the correct data types and checked for duplicates and blanks. None were found.
- Turned weather, season, weekend and holiday codes into readable labels.
- Added date, year, month, day, hour and time-band columns with Power Query.
- Kept the original data on its own sheet.

## Excel tools used

Power Query, Excel Tables, seven PivotTables, four PivotCharts, linked KPI cards and three slicers.

## Dashboard features

- **KPI cards:** total bike shares, average hourly demand, maximum hourly demand and hours analysed
- **Charts:** monthly trend, weekday and weekend demand by hour, demand by weather, and share by season
- **Slicers:** weekend, season and weather. They filter every card and chart

## Findings

- **Total:** 19,868,292 bike shares, averaging 1,146 an hour.
- **Busiest month:** July 2016, with 1,165,527. The quietest was February 2015, with 543,594.
- **Weekdays:** demand peaked at 08:00 (3,873 an hour on average) and 17:00 (3,238).
- **Weekends:** demand was highest in the early afternoon, reaching 2,157 an hour at 15:00.
- **Season:** summer had 32.3% of bike shares (6,424,609) and winter 17.7% (3,520,407).
- **Weather:** average demand was 1,497 an hour under scattered clouds, 717 in rain and 253 in snow.
- **Busiest hour:** 7,860 hires at 17:00 on 9 July 2015, the day of a [London Tube strike](https://tfl.gov.uk/info-for/media/press-releases/2015/july/industrial-action-07-00-travel-update).

## Limitations

- The data is historical and does not describe current demand.
- 202 hours are missing from 2015–2016, including the first three days of 2015.
- It covers the whole scheme by hour, so it cannot show shortages at individual docking stations.
- Differences by weather are descriptive. They do not prove that weather caused the change, because season and time of day also differ.
- Some groups are small: 59 snowy hours and 14 thunderstorm hours.

## Files

| File | Contents |
|---|---|
| `Abu_London_Bike_Sharing_Dashboard.xlsx` | Workbook: raw data, clean data, analysis and dashboard |
| `London_Bike_Sharing_Project_Report_Submission.docx` | Project report |
| `dashboard_preview.png` | Dashboard preview, redrawn from the workbook results |
| `NOTICE.md` | Data sources and usage |

## How to use the workbook

1. Download the `.xlsx` file and open it in Excel for Windows or Mac (desktop).
2. If Excel shows a yellow bar, choose **Enable Editing**.
3. Open the `04_Dashboard` sheet and click a slicer button to filter.
4. Hold **Ctrl** (or **Cmd** on Mac) to pick more than one. Use the funnel icon to clear a slicer.

You do not need to refresh the data. The results are already saved in the file.

## Author

**Pathan Abu Hurairah Rahman**

Completed as the Excel Level 2 project for the SkillVersed Post Graduation in Data Analytics with Gen AI. Shared for portfolio and learning purposes. Please do not submit it as your own work.
