# Project Report: Ola Trips Operational Dashboard Analysis

## 1. Executive Summary
This project analyzes Ola ride-hailing operations from initial user search through ride completion, measuring funnel conversion, trip distance, fare revenue, payment methods, and location/assembly performance using **Power BI Desktop**.

## 2. Data Model (`1-ola-power-bi-project.xlsx`)
The Excel workbook contains five relational sheets:
- **`assembly`** (~38 rows): `ID`, `Assembly`
- **`payment`** (~5 rows): `id`, `method`
- **`duration`** (~25 rows): `id`, `duration`
- **`trips`** (~984 rows): `tripid`, `faremethod`, `fare`, `loc_from`, `loc_to`, `driverid`, `custid`, `distance`, `duration`
- **`trip_details`** (~2,162 rows): `tripid`, `loc_from`, `searches`, `searches_got_estimate`, `searches_for_quotes`, `searches_got_quotes`, `customer_not_cancelled`, `driver_not_cancelled`, `otp_entered`, `end_ride`

## 3. Data Preparation & DAX (`1-ola-power-bi-project-quick-steps.txt`)
- **Power Query Multi-Table Merge:** Merged `trip_details` with `assembly` (`loc_from` = `ID`) into `Merge1`, then merged `Merge1` with `trips` on `tripid` into `Merge2` to build a unified operational table.
- **Conversion Rate Measure:**
  ```DAX
  conversion_rate = SUM(trip_details[end_ride]) / SUM(trip_details[searches])
  ```

## 4. Dashboard Visuals (`1-ola-power-bi-project.pbix`)
- **5 KPI Cards:** High-level ride, fare, and distance metrics.
- **Gauge Chart:** Displays overall `conversion_rate`.
- **3 Line Charts:** Time/duration-based operational trends.
- **Summary Table:** Assembly-level breakdown of `Assembly`, `Searches`, `Searches_got_estimates`, `searches_got_quotes`, `distance`, `fare`, and `conversion_rate`.
- **Map & Slicer:** Geographic view with interactive filtering.

## 5. Tools Used
- **Power BI Desktop** & **Power Query / DAX**
- **Microsoft Excel** (`1-ola-power-bi-project.xlsx`)
- **Microsoft PowerPoint** (`Ola Trips Operational Dashboard Analysis.pptx`)
