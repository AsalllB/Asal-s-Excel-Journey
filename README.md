# Salary Analysis in Excel

This is a university data mining project about salary records in data science and related jobs. The aim is to explore how salaries differ by work year, experience, employment type, company size and remote work status, using Excel.

## 

## Dataset

The project contains 151,445 salary records from 2020 to 2025. The original workbook includes salaries in local currencies as well as salaries converted to US dollars. For comparisons, I use the USD column so that different currencies are not added together.

|Field|Description|
|-|-|
|`work\_year`|Year of the salary record|
|`experience\_level`|EN (entry), MI (mid), SE (senior), EX (executive)|
|`employment\_type`|FT (full-time), PT (part-time), CT (contract), FL (freelance)|
|`job\_title`|Job title|
|`salary`|Salary in the original currency|
|`salary\_currency`|Currency code|
|`salary\_in\_usd`|Salary in USD|
|`employee\_residence`|Employee's country of residence|
|`remote\_ratio`|0, 50 or 100 percent remote work|
|`Remote Work Status`|On-site, hybrid or remote, derived from remote ratio|
|`company\_location`|Company's country|
|`company\_size`|S, M or L|

## 

## Workbook

* **salaries:** original data.
* **Working Sheet:** data prepared for analysis using Power Query, an Excel table and an IF formula for remote status.
* **Pivot Table:** four existing PivotTables and three charts.
* **Dashboard:** charts, slicers and interactive filters.
* **Chart Data:** a grouped table called `SalaryGroups`, with record counts and sums of USD salaries. Less frequent job titles and countries are grouped as Other.
* **Chart Summary:** formula-based calculations that feed the dashboard charts.

## 

## Charts

The chart types were selected using Section 2-9 (Data Visualization) of the course notes, pages 54–59.

|Chart|What it shows|
|-|-|
|Line|Average salary by year|
|Column|Average salary by experience|
|Doughnut|Distribution of remote work status|
|Histogram-style column|Salary distribution in $50,000 intervals|
|Stacked column|Experience levels by year|
|Grouped column|Average salary by experience and company size|
|Column|Average salary by employment type|
|Stacked column|Remote work status by year|
|Bar|Counts for the 12 most common job titles|
|Bar|Counts for the 10 most common company countries|
|Scatter|Record count versus average salary for the 12 job titles|
|Heatmap|Average salary by experience and remote status|

The histogram uses equal-width intervals with touching columns; the last interval includes $800,000. The top job and country categories are fixed using the complete dataset, so filtering changes their counts but not which categories are displayed. Groups without records have no defined average and are marked N/A.

## 

## Filtering the dashboard

Open `Salary-Analysis.xlsx` in Microsoft Excel. The three yellow cells at the top of the Dashboard filter by year, experience and remote status. Select All to reset a filter. The `SalaryGroups` table also has regular Excel filters. The visible record counts and salary totals are calculated with `SUBTOTAL`, and the summaries use `SUMIFS`. An average is the sum of salaries divided by the number of records, not an average of group averages.

## 

## Findings from the full dataset

* Average salary: approximately **$157,527**.
* Salary range: $15,000 to $800,000.
* Senior and executive records have higher average salaries than entry-level records.
* Most records are on-site (119,570); 31,546 are remote and 329 are hybrid.
* The dataset is heavily concentrated in 2024–2025 and in US company locations. It should not be treated as a representative survey of all salaries worldwide.

## 

## Notes

The workbook is an exploratory analysis, not a salary prediction model. Counts describe rows, not necessarily different people. The grouped table is a snapshot of the original Working Sheet and needs to be rebuilt if the source dataset changes; refreshing the original query alone does not refresh the grouped table. No external Python installation is needed to use the finished workbook.

Dataset source and redistribution license were not specified in the supplied workbook. Check permission before publishing the workbook in a public repository.

Course reference: Data Mining lecture notes, Ferdowsi University of Mashhad, Chapter 2, Sections 2-9 and 2-10, pp. 54–59.

