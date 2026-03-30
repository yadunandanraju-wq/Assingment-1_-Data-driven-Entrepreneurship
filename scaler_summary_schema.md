| Column Name | Description | Data Type / Domain | Relationships |
|-------------|-------------|-------------------|---------------|
| Year | Observation year for the summary row. | Integer year; observed values: 2020, 2021, 2022, 2023, 2024. | Together with **Variable Type** identifies each summary record; groups counts across years. |
| Variable Type | Scaler category being summarized for that year. | String/categorical; values include HGF, Gazelle, Scaleup, Scaler, Superstar, Mature HGF, Consistent High Growth Firm, Consistent Hypergrower. | Defines the segment for which **Observations**, **Number_1**, and **Percentage** are calculated within a **Year**. |
| Observations | Total non-missing company observations used for that year-type summary. | Integer count; non-negative whole numbers. | Denominator for **Percentage**; paired with **Number_1** for the same **Year** and **Variable Type**. |
| Number_1 | Number of companies coded as 1 for the given scaler type and year. | Integer count; non-negative whole numbers, typically <= **Observations**. | Subset count within **Observations**; numerator used to derive **Percentage** for the same row. |
| Percentage | Share of observations equal to 1 for that year-type combination. | Float/percentage; values between 0 and 1 in the sheet. | Derived from **Number_1 / Observations**; depends on **Year** and **Variable Type** context. |
