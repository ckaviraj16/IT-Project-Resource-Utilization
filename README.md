# IT Project & Resource Utilization Dashboard

## Project Overview

This project focuses on analyzing IT project performance, resource allocation, employee utilization, project delivery, budget management and profitability using Power BI.

The interactive dashboard helps identify project delays, resource utilization patterns and financial risks to support effective project management.

## Tools Used

- Microsoft Power BI
- Power Query
- DAX
- CSV Dataset

## Dataset Description

This project uses a synthetic dataset containing information about 150 IT projects across different project types and departments.

The dataset includes:

- Project and client information
- Employee and department details
- Planned and actual project completion dates
- Available, allocated and actual working hours
- Project status
- Planned budgets and actual costs
- Project revenue

## Business Requirements

- Monitor ongoing and completed projects.
- Analyze project-wise resource allocation.
- Identify delayed projects.
- Compare planned and actual project duration.
- Analyze employee utilization percentages.
- Monitor project budgets and actual costs.
- Identify over-budget projects.
- Analyze project profitability.

## Project Workflow

- Data Import
- Data Cleaning and Transformation
- Calculated Columns and DAX Measures
- KPI Development
- Data Visualization
- Interactive Dashboard Design
- Business Insights

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Projects | 150 |
| Ongoing Projects | 22 |
| Completed Projects | 128 |
| Delayed Projects | 92 |
| Resource Utilization | 74.3% |
| Project Completion Rate | 85.3% |
| Delayed Project Rate | 61.3% |

## Dashboard Features

- Project-wise Resource Allocation
- Planned vs Actual Project Duration
- Department-wise Employee Utilization Heatmap
- Planned Budget vs Actual Cost
- Project Exception Monitor
- Project Type and Department Slicers
- Reset Filters Button
- Conditional Formatting
- Interactive Dark-Themed Dashboard

## Key Findings

- Out of 150 IT projects, 128 were completed and 22 were ongoing.
- The overall project completion rate was 85.3%.
- A total of 92 projects were classified as delayed, representing 61.3% of all projects.
- The overall resource utilization rate was 74.3%.
- Security and Support departments recorded the highest employee utilization at 74.9%.
- The Testing department recorded the lowest employee utilization at 73.1%.
- November recorded the highest monthly employee utilization at 75.9%.
- July recorded the lowest monthly employee utilization at 73.0%.
- Data Analytics had the highest planned budget among all project types.
- Budget variance analysis helps identify projects exceeding their allocated budgets.
- The Project Exception Monitor provides insights into delayed projects, budget deviations and profitability.

## Dashboard Preview

## Dashboard Preview

![Dashboard Preview](<./IT_Project & Resource_Utlization Dashboard.png>)

## Project Structure

- `IT_Project_Resource_Utilization.pbix` – Power BI Dashboard
- `IT_Project_Resource_Utilization.csv` – Synthetic Dataset
- `Dashboard_Preview.png` – Dashboard Preview
- `README.md` – Project Documentation

## Data Notes

- The project uses synthetic data for analytical and educational purposes.
- Financial measures are calculated at the project level to avoid double-counting repeated project budgets and costs.
- Department-based financial analysis represents the financial performance of projects involving the selected department, not department-specific costs.
- All financial values are represented in Indian Rupees (INR).
- The original CSV dataset is not included in this repository and may be required to refresh the Power BI report.

## Conclusion

The IT Project & Resource Utilization Dashboard provides a centralized view of project performance, employee utilization, resource allocation and financial performance.

The dashboard supports data-driven decision-making by identifying delivery delays, resource utilization patterns and budget deviations, helping improve project planning and management.
