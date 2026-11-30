# 🏅 Olympic Insights — Multi-Page Power BI Analytics Dashboard

An end-to-end, 6-page interactive Power BI dashboard analyzing over a century of Olympic Games history across **155,867 athletes**, **112 sports**, **64 editions**, and **44,687 athlete medals awarded**.

---

## 📊 Dashboard Pages & Coverage

1. **Global Medal Overview:** High-level KPIs, historical medal volume trends, and global medal distribution.
2. **Country Insights:** National medal rankings, gold share, and medal efficiency comparisons.
3. **Athlete Spotlight & Demographics:** All-time decorated Olympians (Michael Phelps: 28 medals), longevity leaders (Ian Millar: 10 appearances), podium conversion rate (20.26%), and medalist age curves.
4. **Sport & Event Analysis:** Top sports by medals and participation, new events introduced per year, multi-sport medal trends, and country dominance matrix by sport.
5. **Host Country Analysis:** Hosting frequency (25 host nations, 64 editions), home-advantage medal lift (+300.94%), host medal trends, and event scale across host editions.
6. **Gender & Demographics:** Male vs. female participation trends over time, gender-wise medal breakdown, average participant age trends, age-group participation cohorts, and youngest/oldest medal winners (ages 11 to 73).

---

## 🗂️ Data Model & Architecture

- **Schema:** Star Schema connecting 6 cleaned tables (`Fact_Athlete_Results`, `Fact_Medal_Tally`, `Dim_Athlete`, `Dim_Country`, `Dim_Games`, and supporting lookup structures) with a dedicated `_Measures` table.
- **Calculated Columns & Grouping:**
  - `Age at Games` & `Age at Games (bins)` (5-year cohorts) with null/anomaly handling.
  - `Is Host` flag using `RELATED()` to classify host vs. non-host performance per edition.

---

## ⚙️ Featured DAX Measures

```dax
// Accurate Medal Count respecting visual-level medal filters
Athlete Total Medals = 
CALCULATE(
    COUNTROWS('Fact_Athlete_Results'),
    KEEPFILTERS(NOT(ISBLANK('Fact_Athlete_Results'[medal]))),
    KEEPFILTERS('Fact_Athlete_Results'[medal] <> "")
)

// New Events Introduced Each Olympic Year
New Events Added = 
VAR CurrentYear = MAX('Dim_Games'[year])
VAR CurrentEvents = VALUES('Fact_Athlete_Results'[event])
VAR PriorEvents = 
    CALCULATETABLE(
        VALUES('Fact_Athlete_Results'[event]),
        FILTER(ALL('Dim_Games'[year]), 'Dim_Games'[year] < CurrentYear)
    )
RETURN
COUNTROWS(EXCEPT(CurrentEvents, PriorEvents))

// Host Country Medal Lift Percentage
Host Advantage Boost % = 
VAR HostAvg = [Avg Medals as Host]
VAR NonHostAvg = AVERAGEX(FILTER('Fact_Medal_Tally', 'Fact_Medal_Tally'[Is Host] = "Non-Host"), 'Fact_Medal_Tally'[total])
RETURN
DIVIDE(HostAvg - NonHostAvg, NonHostAvg, 0)


DIVIDE(HostAvg - NonHostAvg, NonHostAvg, 0)
```

---

## 📸 Dashboard Preview

![Page 1](<olympic Games data cleaned_page-1.jpg>)
![Page 2](<olympic Games data cleaned_page-2.jpg>)
![Page 3](<olympic Games data cleaned_page-3.jpg>)
![Page 4](<olympic Games data cleaned_page-4.jpg>)
![Page 5](<olympic Games data cleaned_page-5.jpg>)
![Page 6](<olympic Games data cleaned_page-6.jpg>)
![Data Model](data_model.png.png)
