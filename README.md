## Data Cleaning Exercise: International Logistics Association Memberships

In this exercise, I cleaned and validated a 72-row membership dataset to ensure numerical accuracy and consistent ID formatting before analysis.

### Key Techniques & Functions Applied
* **Outlier & Range Detection (`COUNTIF`):** 
  * Used `=COUNTIF(I2:I72,"<100")` and `=COUNTIF(I2:I72,">500")` to audit member dues and flag values outside the expected $100–$500 range.
  * Identified and corrected two data-entry errors: a negative charge (`-$200` in cell `I55`, corrected to `$200`) and an overcharge (`$1,000` in cell `I44`, corrected to `$100`), bringing out-of-range counts to `0`.
* **String Length Validation (`LEN`):** 
  * Created a dedicated validation column using `=LEN(A2)` across all records to verify that every Member ID adhered to the standard 6-character length.
* **Visual Anomaly Detection (Conditional Formatting):** 
  * Applied a custom conditional formatting rule (`Is not equal to 6`) across the length-check column to automatically highlight formatting discrepancies, catching an invalid 7-character Member ID in row 36.
