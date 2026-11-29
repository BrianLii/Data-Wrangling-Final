## Excel Power Query

### 1. Load the data

Load each file with **Data → Get Data → From File → From Text/CSV**, then choose **Transform Data** to open it in Power Query:

| Query      | File                                  | Delimiter | Steps Power Query adds                                       |
|------------|---------------------------------------|-----------|--------------------------------------------------------------|
| `sal_raw`  | `data/salamander/salamander.csv`      | Comma     | Promoted headers; Changed type (`SAMPLE_DATE` as date/time, `RESULT` as number) |
| `nws_raw`  | `data/weathergov/austin_daily.csv`    | Comma     | Promoted headers; Changed type (`date` as date, `precip_in` as text) |
| `usgs_raw` | `data/usgs/usgs_08155500_temp.tsv`    | Tab       | Changed type (all five columns as text)                      |

Each file path is written as `ProjectRoot & "data/..."`. `ProjectRoot` is a text parameter (**Home → Manage Parameters**) that holds the project folder, so on another computer only that one value has to change.

`precip_in` stays text because it contains `T` and `M`; it is converted in step 4.

Power Query cannot skip lines that start with `#`, so `usgs_raw` keeps the metadata lines as rows. That is also why its headers are not promoted: the first row is a comment, not `agency_cd`. The columns stay `Column1` to `Column5` and are cleaned in step 5.

### 2. Salamanders: `sal_clean`

Create a reference to `sal_raw` and name it `sal_clean`. Filter `PARAM_TYPE` to `Salamanders`.

**Add Column → Conditional Column** builds `Species`:

```powerquery
if Text.Contains([PARAMETER], "BARTON") then "Barton Springs"
else if Text.Contains([PARAMETER], "AUSTIN") then "Austin Blind"
else "Unknown"
```

**Add Column → Custom Column** builds `Measure`:

```powerquery
if Text.Contains([PARAMETER], "TOTAL", Comparer.OrdinalIgnoreCase) then "total by size"
else if Text.Contains([PARAMETER], " IN ", Comparer.OrdinalIgnoreCase)
     or Text.Contains([PARAMETER], " ON ", Comparer.OrdinalIgnoreCase) then "by substrate"
else if Text.Contains([PARAMETER], "PHOTOGRAPHED", Comparer.OrdinalIgnoreCase) then "photographed"
else "other"
```

`if ... else if` checks the rules from top to bottom and uses the first one that matches.

**Survey date.** To keep only the date part of `SAMPLE_DATE`, select it and choose **Add Column → Date → Date Only**. This adds a new date column, renamed `Survey_Date`, and keeps the original.

### 3. One row per survey: `bss`

Filter `Species` to `Barton Springs` and `Measure` to `total by size`.

![Filter to Barton Springs, total by size](images/01-bss-filter.png)

**Group the surveys** with **Home → Group By → Advanced**: group by `SITE_NAME` and `Survey_Date`, and sum `RESULT` into `bss_total`.

![Group by SITE_NAME and Survey_Date](images/02-bss-group-by.png)

**Join key.** Make the shared key for joining the three datasets with **Add Column → Custom Column**, named `month_id`:

![Custom column dialog](images/03-bss-month-id.png)

```powerquery
Date.Year([Survey_Date]) * 12 + Date.Month([Survey_Date])
```

Add `prev_month_id` the same way, with `[month_id] - 1`:

![bss with month_id and prev_month_id](images/04-bss-prev-month-id.png)

### 4. Rain: `rain_month`

Create a reference to `nws_raw` and name it `rain_month`.

**Recode and convert `precip_in`** with **Add Column → Custom Column**, named `precip_clean`:

```powerquery
if [precip_in] = "T" then 0.005
else if [precip_in] = "M" then null
else try Number.FromText([precip_in], "en-US") otherwise null
```

**Join key.** Add `month_id` with a custom column:

```powerquery
Date.Year([date]) * 12 + Date.Month([date])
```

**Monthly total.** **Home → Group By**: group by `month_id`, sum `precip_clean` into `rain_in`. `List.Sum` skips the `null` days.

> **Note:** This step gave us trouble because Power Query formulas are case sensitive. At first every cell said `Error`; we had to make every capital letter match the column names.

### 5. Water temperature: `usgs_clean`

The `#` metadata lines at the top of `usgs_raw` have to go.

![usgs_raw with the metadata rows](images/06-usgs-raw.png)

`agency_cd` is the real header. Filter `Column1` to keep only `USGS`, which removes the metadata lines, the header row and the format row (`5s`, `15s`, ...).

![Filter Column1 to USGS](images/07-usgs-filter.png)

Rename the columns to `date` and `water_temp_c`, change their types to date/time and decimal number, and add `month_id`:

![month_id for usgs_clean](images/08-usgs-month-id.png)

Take the monthly mean with **Home → Group By → Advanced**: group by `month_id`, average `water_temp_c`.

![Monthly average water temperature](images/09-usgs-group-by.png)

### 6. Last month's rain: `rain_prev_month`

Reference `rain_month` and rename `month_id` to `prev_month_id` and `rain_in` to `rain_prev_month`.

![rain_prev_month](images/10-rain-prev-month.png)

### 7. Join: `final`

Four tables are now ready: `bss`, `rain_month`, `rain_prev_month` and `usgs_clean`. In the `bss` query, use **Home → Merge Queries** three times, with **Left outer** each time, then rename the query to `final`:

| Right table       | Key in `bss`    | Key in right table | Matched rows |
|-------------------|-----------------|--------------------|--------------|
| `rain_month`      | `month_id`      | `month_id`         | 836 of 966   |
| `rain_prev_month` | `prev_month_id` | `prev_month_id`    | 835 of 966   |
| `usgs_clean`      | `month_id`      | `month_id`         | 718 of 966   |

![Merge with rain_month](images/11-merge-rain.png)

After each merge, expand the new column and tick only the value column (`rain_in`, `rain_prev_month`, `water_temp_c`), not the key.

![Expand only rain_in](images/12-merge-expand.png)

![Merge with rain_prev_month](images/13-merge-rain-prev.png)

The merged column is already called `rain_prev_month`, so Power Query names the expanded column `rain_prev_month.1`.

![Merge with usgs_clean](images/14-merge-temp.png)

A left outer join keeps every row of `bss`, so `final` still has 966 surveys. Surveys without a match get `null` (the salamander data starts in 1995, the rain data in 2000 and the water temperature data in June 2003).

**Final table:**

| Column            | Meaning                           |
|-------------------|-----------------------------------|
| `SITE_NAME`       | survey location                   |
| `Survey_Date`     | survey date                       |
| `bss_total`       | salamanders counted               |
| `month_id`        | survey month key                  |
| `prev_month_id`   | previous month key                |
| `rain_in`         | rainfall this month               |
| `rain_prev_month.1` | rainfall last month             |
| `water_temp_c`    | mean water temperature this month |

![final](images/15-final.png)

**Home → Close & Load To → Table** puts the final table on a sheet in Excel.

### 8. Charts

Scatter plot with `bss_total` on the x axis and `rain_prev_month.1` on the y axis. The y axis is set to a logarithmic scale, base 10.

![Salamander count and rain in the previous month](images/16-chart-rain.png)

A second scatter plot has `bss_total` on the x axis and `water_temp_c` on the y axis, with the y axis set from 18 to 23 °C. **Select Data** sets the ranges by hand (x = `final!$C$2:$C$967`, y = `final!$H$2:$H$967`), because `water_temp_c` has blank cells and Excel otherwise plots both columns against the row number.

![Salamander count and water temperature](images/17-chart-temp.png)

Neither chart shows a clear pattern. High counts appear at every rain level, from under 1 inch to about 8 inches, and the wettest months do not have the highest counts. Water temperature stays between about 21 and 22 °C for most surveys, so the high counts fall in that range simply because most surveys do.

### AI Disclosure

- **`Measure` column:** We needed to know how to do `case_when()` in Power Query. ChatGPT suggested **Add Column → Custom Column** with an `if ... else if ... else` formula, which we used for `Measure`.

