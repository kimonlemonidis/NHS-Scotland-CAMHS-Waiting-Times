# NHS-Scotland-CAMHS-Waiting-Times
A case study project analysing Child and Adolescent Mental Health Services (CAMHS) waiting time performance across the 14 Health Boards in Scotland, from July 2012 until March 2026. The interactive dashboard reveals an overall improvement during the last few years with the current target (90% of the patients being seen by a specialist within 18 weeks of referral) met for the majority of Health Boards. The only Health Board consistently underperforming and not improving is NHS Lothian. Reasons for that may be a combination of: a long backlog which is difficult to clear, an increase in demand for services, and relatively reduced resources (funding, staff employed, hospital resources etc) for the patients covered.


## Datasets
**CAMHS Health Board performance**

https://www.opendata.nhs.scot/dataset/child-and-adolescent-mental-health-waiting-times

Fact table: Adjusted Patients Seen (Data from 07-2012 until 03-2026)

Number of patients seen for a first appointment each month by each NHS Health Board. The target standard for referral to treatment is 18 weeks, since December 2014. 

**Health Board codes**

https://www.opendata.nhs.scot/dataset/geography-codes-and-labels/resource/652ff726-e676-4a20-abda-435b98dd7bdc


9 digit standard geography codes (S08) and matching labels Health Board 2014 (revised in 2018 & 2019) in the health sector. All 14 Health Boards are listed with their corresponding name and the country code for Scotland.


## Data Preparation: Microsoft SQL Server (T-SQL)
- Import table “*camhs-adjusted-patients-seen.csv*” into Microsoft SQL Server as a flat file and rename it to “*Adjusted_Patients_Seen*”. 
Import table “*hb14_hb19.csv*” into Microsoft SQL Server as a flat file and rename it to “*Health_Boards*”.
Produce an SQL view table by joining the FACT table Adjusted_Patients_Seen with the DIMENSION table *Health_Boards*, and keeping only columns corresponding to the name of the Health Board, the month-date, the total patients seen, the total patients seen up to 18 weeks, the median time (in weeks) of patients seen and the 90% percentile time (in weeks) of patients seen. This is for performance optimisation, so that only the data required are imported into Power BI.  
- Create a “*Date_UK*” DIMENSION table in Microsoft SQL Server, with columns *DateKey*, *FullDate* (ranging from 01-07-2012 until 01-03-2026), *CalendarYear*, *CalendarMonth*, *MonthName*, *FinancialYear*, *FinancialQuarter*, and *FinancialMonthNumber*. 
Import all tables into Power BI. 

## Modeling & Visualisation: Power BI
- Create a table (*HealthBoards*) with only one column listing the 14 Health Boards (*Health Board*). Connect this to the FACT table using the common Health Board column. This would be for filtering results for each Health Board.
- Do the same as above, but name the table *HealthBoards Summary* and have this disconnected from the other tables. This is for populating the latest data regarding health board performance and number of patients, but with disabled filtering upon clicking on each row.
- Review/establish connections (STAR Schema) between the FACT table (*Health_Board_Waiting_Times*) with two of the dimension tables (*Date_UK*, *HealthBoards*).
- In the *Health_Board_Waiting_Times table*, create DAX measures for: *Within 18 weeks (%)*, *Within 18 weeks (Latest %)*, *Within 18 weeks (Latest Global %)*, *50th percentile (PCT50) Wait Weeks*, *90th percentile (PCT90) Wait Weeks*, *90th percentile (PCT90) Wait Weeks (Latest)*, *Target (%)*, *Target Weeks* and *Patients (Latest)*.
- In the *Date_UK* table, create a DAX calculated column for *FinancialYear (End)*.
- Create within the Dashboard, a) a title, b) KPIs showing the latest global: percentage of patients seen within 18 weeks and the number of weeks required for 90% of patients to be seen, c) a card displaying the latest reporting date (Month and Year), d) area charts displaying, either percentages of patients seen within 18 weeks, or median/90th percentile wait times in weeks, for the whole duration for which data was collected (July 2012 - March 2026), e) a table with some of the latest data (% of patients seen within 18 weeks and the total number of patients in that period) for each Health Board. Add also: f) a slicer for filtering results according to the Financial Year (End) and g), another slicer for filtering for a specific Health Board. Lastly, h) add NHS and CAMHS logos.

![Connections](https://github.com/kimonlemonidis/NHS-Scotland-CAMHS-Waiting-Times/blob/main/CAMHS_PowerBI_Connections.png?raw=true)

![Dashboard](https://github.com/kimonlemonidis/NHS-Scotland-CAMHS-Waiting-Times/blob/main/CAMHS_PowerBI_Dashboard.png?raw=true)



## Key Findings: Power BI
- A visible decline in overall performance can be seen during the COVID19 pandemic (2020-2022), but with performance improving from 2024 and targets met for the majority of Health Boards from that year onwards. The COVID-19-related underperformance seems to peak around the end of 2020/21 financial year, but does not seem to affect Health Boards like Ayrshire and Arran, Grampian, Orkney and Western Isles.

![2012-2021 data](https://github.com/kimonlemonidis/NHS-Scotland-CAMHS-Waiting-Times/blob/main/CAMHS_PowerBI_2012-2021.png?raw=true)

- Only two health boards appear to be underperforming and not meeting NHS targets at the end of the 2025/2026 financial year: 1) NHS Dumfries and Galloway and 2) NHS Lothian. Of the two, the performance of only the latter shows consistent, long-term, and severe underperformance.

![Dumfries & Galloway](https://github.com/kimonlemonidis/NHS-Scotland-CAMHS-Waiting-Times/blob/main/CAMHS_PowerBI_DumfriesAndGalloway.png?raw=true)

![Lothian](https://github.com/kimonlemonidis/NHS-Scotland-CAMHS-Waiting-Times/blob/main/CAMHS_PowerBI_Lothian.png?raw=true)

- While the volume of patients may play a role for NHS Lothian underperformance, this alone cannot explain the trend, since NHS Greater Glasgow and Clyde Health Board, which tends to deal with larger volume of patients, significantly outperforms NHS Lothian outside the COVID-19 period.

![GGC](https://github.com/kimonlemonidis/NHS-Scotland-CAMHS-Waiting-Times/blob/main/CAMHS_PowerBI_GGAC.png?raw=true)

## T-SQL Script & DAX formulas

<details>
<summary><b>Click to expand: T-SQL Scripts</b></summary>

------------------------------------------
**FACT table: Health_Board_Waiting_Times**
```sql
CREATE VIEW Health_Board_Waiting_Times AS
SELECT
    HBName AS [Health Board],
    CAST(CONCAT(Month, '01') AS DATE) AS [Reporting Month Date],
    TotalPatientsSeen AS Total,
    NumberOfPatientsSeen0To18Weeks AS [Up to 18 Weeks],
    MedianWeeksPatientsSeen AS [Median Wait Weeks],
    _90thPercentileWeeksPatientsSeen AS [90th Percentile Wait Weeks]

FROM dbo.Adjusted_Patients_Seen f
INNER JOIN dbo.Health_Boards  d ON f.HB = d.HB
WHERE f.HB != 'S92000003'
```


**Dimension table: Date_UK**
```sql
CREATE TABLE dbo.Date_UK (
    DateKey INT PRIMARY KEY,                 -- YYYYMMDD
    FullDate DATE NOT NULL,                  -- YYYY-MM-DD
    CalendarYear INT NOT NULL,
    CalendarMonth INT NOT NULL,
    MonthName VARCHAR(10) NOT NULL,
    FinancialYear VARCHAR(7) NOT NULL,       -- e.g., "2024/25"
    FinancialQuarter VARCHAR(2) NOT NULL,    -- e.g., "Q4"
    FinancialMonthNumber INT NOT NULL        -- April = 1, March = 12
);

-- Populate the table from 2012-07-01 to 2026-03-01 using a recursive CTE
WITH DateSequence AS (
    SELECT CAST('2012-07-01' AS DATE) AS CurrentDate
    UNION ALL
    SELECT DATEADD(DAY, 1, CurrentDate)
    FROM DateSequence
    WHERE CurrentDate < '2026-03-01'
)
INSERT INTO dbo.Date_UK
SELECT 
    CAST(CONVERT(VARCHAR(8), CurrentDate, 112) AS INT) AS DateKey,
    CurrentDate AS FullDate,
    YEAR(CurrentDate) AS CalendarYear,
    MONTH(CurrentDate) AS CalendarMonth,
    DATENAME(MONTH, CurrentDate) AS MonthName,
    
    -- UK Financial Year (April - March)
    CASE 
        WHEN MONTH(CurrentDate) >= 4 THEN CONCAT(YEAR(CurrentDate), '/', (YEAR(CurrentDate) + 1) % 100)
        ELSE CONCAT(YEAR(CurrentDate) - 1, '/', YEAR(CurrentDate) % 100)
    END AS FinancialYear,
    
    -- UK Financial Quarter
    CASE 
        WHEN MONTH(CurrentDate) BETWEEN 4 AND 6 THEN 'Q1'
        WHEN MONTH(CurrentDate) BETWEEN 7 AND 9 THEN 'Q2'
        WHEN MONTH(CurrentDate) BETWEEN 10 AND 12 THEN 'Q3'
        ELSE 'Q4'
    END AS FinancialQuarter,
    
    -- Financial Month Order for sorting visuals correctly (April = 1, March = 12)
    CASE 
        WHEN MONTH(CurrentDate) >= 4 THEN MONTH(CurrentDate) - 3
        ELSE MONTH(CurrentDate) + 9
    END AS FinancialMonthNumber

FROM DateSequence
OPTION (MAXRECURSION 0);
```


</details>

<details>
<summary><b>Click to expand: DAX formulas</b></summary> 

------------------------------------------------
**Within 18 Weeks (Latest Global %) & Target %**
```dax
Within 18 Weeks (Latest Global %) = 
VAR LatestDateInSelection = 
    CALCULATE(MAX('Health_Board_Waiting_Times'[Reporting Month Date]), ALLSELECTED('Health_Board_Waiting_Times'[Reporting Month Date]))
RETURN
CALCULATE(DIVIDE(SUM('Health_Board_Waiting_Times'[Up to 18 Weeks]), SUM('Health_Board_Waiting_Times'[Total])),
    'Health_Board_Waiting_Times'[Reporting Month Date] = LatestDateInSelection)
    

Target % = 0.9
```

**PCT90 Wait Weeks (Latest) & Target Weeks**
```dax
PCT90 Wait Weeks (Latest) = VAR LatestDateInSelection =
    CALCULATE(MAX('Health_Board_Waiting_Times'[Reporting Month Date]), ALLSELECTED('Health_Board_Waiting_Times'))
RETURN
CALCULATE('Health_Board_Waiting_Times'[PCT90 Wait Weeks], 'Health_Board_Waiting_Times'[Reporting Month Date] = LatestDateInSelection)


Target Weeks = 18
```

**Within 18 Weeks (%), PCT50 Wait Weeks, PCT90 Wait Weeks**
```dax
Within 18 Weeks (%) = DIVIDE(SUM('Health_Board_Waiting_Times'[Up to 18 Weeks]), SUM('Health_Board_Waiting_Times'[Total]), 0)


PCT50 Wait Weeks = MEDIAN('Health_Board_Waiting_Times'[Median Wait Weeks])


PCT90 Wait Weeks = MEDIAN('Health_Board_Waiting_Times'[90th Percentile Wait Weeks])
```

**Financial Year (End)**
```dax
Financial Year (End) = 
IF(
    MONTH('Date_UK'[FullDate]) >= 4,
    YEAR('Date_UK'[FullDate]) + 1,
    YEAR('Date_UK'[FullDate])
)
```
**Patients (Latest)**
```dax
Patients (Latest) = 
VAR SelectedHB = SELECTEDVALUE('HealthBoards Summary'[Health Board])
VAR LatestDateInSelection = CALCULATE(MAX('Health_Board_Waiting_Times'[Reporting Month Date]), ALLSELECTED('Health_Board_Waiting_Times'))
RETURN
  CALCULATE(SUM('Health_Board_Waiting_Times'[Total]), TREATAS({ SelectedHB }, 'HealthBoards'[Health Board]), 'Health_Board_Waiting_Times'[Reporting Month Date] = LatestDateInSelection)
```

**Within 18 Weeks (Latest %)**
```dax
Within 18 Weeks (Latest %) = 
VAR SelectedHB = SELECTEDVALUE('HealthBoards Summary'[Health Board])
VAR LatestDateInSelection = CALCULATE(MAX('Health_Board_Waiting_Times'[Reporting Month Date]), ALLSELECTED('Health_Board_Waiting_Times'))
RETURN
CALCULATE(DIVIDE(SUM('Health_Board_Waiting_Times'[Up to 18 Weeks]), SUM('Health_Board_Waiting_Times'[Total])), TREATAS({ SelectedHB }, HealthBoards[Health Board]), 'Health_Board_Waiting_Times'[Reporting Month Date] = LatestDateInSelection)
```

</details>
