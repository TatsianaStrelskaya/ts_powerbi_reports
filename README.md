# ts_powerbi_reports
Power Bi Projects
Dynamic P&L Hierarchy in Power BI

Description:
Automated Income Statement in Power BI using one measure and a standard Table visual. No matrix, no hardcoding.

Features

  Aggregates values across all hierarchy levels automatically
  
  Supports dynamic percentages (e.g., margin)
  
  Dynamic formatting (percentage vs absolute)
  
  Fully interactive with slicers and filters

Getting Started

Download PBIX file

Open in Power BI Desktop

Ensure Chart of Accounts includes hierarchy information in account numbers

Use Income Statement Value measure in a Table visual

Apply slicers/filters to navigate hierarchy

Measure Overview
Income Statement Value = 
  -- Aggregates values across hierarchy levels using account number prefixes
  
  -- Optional: percentage calculation and dynamic formatting

Example Hierarchy
  Level	  Account Number	Account Name
  1	      10000	          Net Profit
  2     	11000	          Operational Profit
  3	      11100	          Revenue
  4	      11110	          Sales Revenue
  5	      11111	          Hardware

Results

One measure works for all levels

Table visual shows aggregated sums automatically

No need for multiple measures or manual grouping
