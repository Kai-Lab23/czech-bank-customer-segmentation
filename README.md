# Banking Customer Segmentation and Financial Behavior Analysis

## Project Overview

This project analyzes customer characteristics, financial behavior,
and loan performance using the Czech Bank (Berka) dataset.

The main focus is customer segmentation to support targeted
marketing and banking product strategies.

## Business Problem

How can banks segment customers based on their characteristics
and financial behavior, while understanding loan performance
across customer segments to support targeted marketing
and relevant banking product offerings?

## Business Objectives

- Understand customer characteristics and financial behavior.
- Identify transaction patterns and financial profiles.
- Segment customers using RFM Analysis.
- Analyze banking product ownership across customer segments.
- Evaluate loan performance across customer segments.
- Provide actionable business recommendations.

## Problem Breakdown

| Aspect | Analysis Focus |
|---|---|
| Customer Profile | Customer demographics and geographic distribution |
| Transaction Behavior | Transaction patterns, frequency, and value |
| Financial Profile | Account balance, inflow, and outflow |
| Product Ownership | Banking product ownership across segments |
| Loan Performance | Loan status and performance across segments |

## Dataset

- Source: [The Berka Dataset - Kaggle](https://www.kaggle.com/datasets/marceloventura/the-berka-dataset)
- Format: CSV
- Number of tables: 8

| Table | Records |
|---|---:|
| account | 4,500 |
| card | 892 |
| client | 5,369 |
| disp | 5,369 |
| district | 77 |
| loan | 682 |
| order | 6,471 |
| trans | 1,056,320 |

Raw datasets are excluded from this repository.
The original dataset is available through the source link above.

## Analysis Methodology

- Descriptive Analysis
- Trend Analysis
- Comparative Analysis
- Correlation Analysis
- RFM Customer Segmentation
- Loan Performance Analysis

## Dashboard Plan

The interactive Power BI dashboard is planned to consist
of three pages.

| Page | Dashboard | Focus |
|---|---|---|
| 01 | Banking Performance Overview | Transaction activity and financial behavior |
| 02 | Customer Segmentation | RFM segments and customer profiles |
| 03 | Loan Performance Analysis | Loan status and performance across segments |

## Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- Visual Studio Code
- Power BI
- Git & GitHub

## Data Limitations

- Transaction records represent account-level activity.
  Customer-level attribution requires validation.
- Loan duration represents the contractual loan period,
  not necessarily the actual repayment duration.
- Loan status will be used to assess loan performance
  without treating it as a formal NPL ratio.

## Project Progress

- [x] Dataset Selection
- [x] Initial Data Understanding
- [x] Business Understanding
- [x] Final Project Checkpoint
- [ ] Business Rules & Data Limitations Validation
- [ ] Data Preprocessing
- [ ] Feature Engineering
- [ ] Exploratory Data Analysis
- [ ] RFM Customer Segmentation
- [ ] Loan Performance Analysis
- [ ] Dashboard Development
- [ ] Insights & Recommendations

## Project Status

**In Progress**

This repository will be updated throughout the project
to document the analysis workflow and development progress.

## Author

**Khairu Ikramendra**

Data Analyst | Business Intelligence

Final Project - Data Analytics & Business Intelligence
Bootcamp, Dibimbing.id Batch 24.