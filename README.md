# 2nd Semester Exam Project - Business Viborg Churn Analysis

This repository contains a comprehensive data science project focused on member churn prediction for Business Viborg, an economic council in Viborg Municipality, Denmark.

## Project Overview

This project addresses the challenge of member churn at Business Viborg by leveraging machine learning and integrated data from seven internal and external sources. Applying the CRISP-DM methodology, the project explores how predictive modeling can identify high-risk members and uncover key churn drivers.

### Key Features

- **Machine Learning Models**: Six classification models tested, with Random Forest (with upsampling) delivering the best results
- **Interactive Dashboard**: Shiny application for dynamic segmentation and risk profiling
- **Data Integration**: Combines internal engagement data with external CVR registry information
- **GDPR Compliance**: Full consideration of data protection regulations and ethical data handling
- **Business Intelligence**: Provides actionable insights for member retention strategies

### Methodology

The project follows the **CRISP-DM** framework:
1. Business Understanding
2. Data Understanding  
3. Data Preparation
4. Modeling
5. Evaluation
6. Implementation

### Technical Stack

- **R** for data analysis and modeling
- **Quarto** for reproducible research documentation
- **Shiny** for interactive dashboard development
- **Machine Learning**: Random Forest, Logistic Regression, SVM, and more
- **Data Sources**: Internal Business Viborg data + CVR registry via Virk API

## Project Structure

### Main Document
- `final quarto 2nd semester.qmd` - Complete analysis report with methodology, results, and conclusions

### Data Files (Excluded from Git)
The following `.rds` files contain the processed datasets and model results:
- **Member Data**: `all_companies (1).rds`, `current_members (1).rds`
- **Engagement Data**: `events (1).rds`, `event_participants (1).rds`, `meetings (1).rds`
- **Contact Information**: `all_contact (1).rds`, `company_contacts (1).rds`
- **Model Results**: `churn_grid_results_with_upsampling (1).rds`, `churn_grid_results_without_upsampling (1).rds`, `final_churn_model (1).rds`
- **External Data**: `new_virkdata_raw_list (1).rds` (CVR registry data)
- **Application Data**: `final_app_data_for_shiny (1).rds`, `machine_learning_dataset (1).rds`

## Key Findings

- **Best Model**: Random Forest with upsampling achieved the highest performance
- **Risk Factors**: Engagement patterns, company size, and industry sector are key churn predictors
- **Operational Value**: Interactive dashboard enables proactive member retention strategies
- **Data Limitations**: Simulated churn dates due to missing historical data

## Note

The `.rds` data files are excluded from version control due to their size and privacy considerations. The analysis document contains all methodology, results, and insights.

## Getting Started

1. Clone this repository
2. Open the `final quarto 2nd semester.qmd` file in RStudio or your preferred Quarto editor
3. Install required R packages (see dependencies below)
4. Run the analysis to reproduce results

## Requirements

- **R** (version 4.0 or higher)
- **RStudio** (recommended for Quarto rendering)
- **Required R packages**:
  - `tidyverse` for data manipulation
  - `caret` for machine learning
  - `randomForest` for modeling
  - `shiny` for dashboard
  - `quarto` for document rendering

## Authors

- Hajer Boussetta
- Amin El Khadir  
- Daniel Bendtsen
- Peter Quan Manh
- Iris Catharina Skov

## License

This project is for educational purposes as part of the 2nd semester exam.
