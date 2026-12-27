Sales Data Cleaning in Excel

Cleaned messy sales data in Excel by removing duplicates, fixing formatting and inconsistencies, and preparing a structured dataset for analysis, profit calculation, and reporting.

Project Overview

This workbook contains 3 sheets:

Raw Data: The original messy dataset (89 records)

Cleaned Data: The final cleaned dataset (88 records)

Notes: Full explanation of every cleaning step

Before - Raw Data

![Raw Data](Raw%20Sales%20Data.png)

After - Cleaned Data

![Cleaned Data](Cleaned%20Data.png)


Problems Found and Fixed

1. Duplicate Records

Duplicate values were identified in the Sales Order column using Conditional Formatting. One was a typing error and was corrected, the other was a true duplicate and was deleted.

2. Errors and Inconsistencies

Decmber was corrected to December.

Gender values F and M were replaced with Female and Male using Find and Replace.

Zero values for Unit_Cost and Unit_Price were recalculated from Revenue, Profit, and Order_Quantity.

3. Missing Values

Blank cells in Day, Age_Group, Product_Description, and Order_Quantity were filled by cross-checking related fields and matching product records.

4. Formatting and Splitting Columns

The TRIM function was used to remove unwanted spaces from the Country column.

Product_Description was split into Model, Colour, and Size using Text to Columns.

Tools Used

Conditional Formatting, Find and Replace, TRIM, Text to Columns, and Excel formulas

Result

A clean, consistent dataset with no duplicates, blanks, or formatting errors, ready for Pivot Table analysis and dashboard creation.
