
# BankPulse 360
### Customer Churn & Banking Profitability Intelligence

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-005A9C?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-6A5ACD?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business%20Intelligence-003366?style=for-the-badge)

---

## 1. Project Overview

**BankPulse 360** is an end-to-end Business Intelligence project developed using Microsoft Power BI to explore banking customer behaviour, customer closure patterns, financial contribution, and retention opportunities.

Banking customer data is often distributed across multiple sources, making it difficult to understand the complete relationship between a customer and the bank. This project brings customer profiles, banking accounts, product relationships, branch information, and simulated financial records into a unified analytical model.

The dashboard goes beyond presenting numbers by connecting customer behaviour with financial value and translating analytical findings into meaningful business recommendations.

The project demonstrates the complete data analytics lifecycle, from raw data preparation to interactive dashboard development and executive-level storytelling.

---

## 2. Problem Statement

Understanding customer inactivity and closure is an important challenge in the banking industry.

A customer classified as dormant may still hold active banking products, maintain account balances, or contribute financial value. Similarly, customers belonging to high-contribution segments may also exhibit elevated closure rates.

The challenge is to identify these patterns across multiple datasets while addressing issues such as missing values, inconsistent customer records, duplicate identifiers, and unmatched relationships.

BankPulse 360 addresses this problem through a centralized Power BI reporting solution that supports customer analysis, financial performance evaluation, and retention-related decision-making.

---

## 3. Business Objectives

- Understand the overall banking customer base.
- Analyze customer closure and dormancy patterns.
- Identify customer segments that require further retention analysis.
- Evaluate simulated financial contribution across customer segments.
- Identify dormant customers who maintain active banking products.
- Analyze customer demographics and banking relationships.
- Enable individual customer-level analysis through drillthrough.
- Translate analytical findings into actionable business recommendations.

---

## 4. Tools and Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and reporting |
| Power Query | Data cleaning and transformation |
| DAX | Measures, calculated columns and KPI development |
| Data Modelling | Establishing relationships between datasets |
| CSV | Raw data sources |
| GitHub | Project documentation and portfolio management |

---

## 5. Dataset Information

The project uses five synthetic banking datasets, intentionally designed with data-quality issues to demonstrate a practical data preparation workflow.

Each raw dataset contains 1,000 records.

| Dataset | Raw Records | Cleaned Records | Description |
|---|---:|---:|---|
| Customers | 1,000 | 971 | Customer demographics and banking status |
| Accounts | 1,000 | 1,000 | Banking accounts, balances and account status |
| Customer Products | 1,000 | 1,000 | Banking products, usage and product status |
| Branches | 1,000 | 1,000 | Branch information and geographical details |
| Financials | 1,000 | 1,000 | Simulated income, service costs and contribution |
| **Total** | **5,000** | **4,971** | |

### Cleaned Model Tables

- `Customers_Clean`
- `Accounts_Clean`
- `Customer_Products_Clean`
- `Branches_Clean`
- `Financials_Clean`

---

## 6. Project Workflow

```mermaid
flowchart TD
    A[Raw CSV Datasets] --> B[Data Understanding and Profiling]
    B --> C[Data Cleaning using Power Query]
    C --> D[Data Transformation]
    D --> E[Data Modelling and Relationships]
    E --> F[DAX Measures and Calculated Columns]
    F --> G[Interactive Power BI Dashboards]
    G --> H[Customer and Financial Analysis]
    H --> I[Business Insights and Recommendations]
```

---

## 7. Data Cleaning and Transformation

Data preparation was carried out using Power Query to improve data consistency, reliability, and usability.

The objective was not simply to remove incomplete records, but to preserve meaningful information while making data-quality issues visible.

### Customers

- Removed invalid and duplicate customer identifiers.
- Standardized customer status and gender values.
- Converted invalid age, income, date and credit-score values to null.
- Handled missing categorical values using an Unknown classification.

### Accounts

- Standardized account types and account status.
- Corrected date and balance data types.
- Identified missing and unmatched customer references.
- Created technical row identifiers to preserve detail records.

### Customer Products

- Standardized banking product categories.
- Corrected monthly product usage data types.
- Identified unmatched customer relationships.
- Created technical row identifiers for duplicate product identifiers.

### Branches

- Standardized branch information and geographical attributes.
- Handled missing branch types and status values.
- Prepared branch identifiers for relationship modelling.

### Financials

- Standardized financial periods and numerical fields.
- Handled invalid financial values.
- Matched financial records against valid customer identifiers.
- Recalculated simulated net financial contribution.
- Classified financial records based on customer matching and data completeness.

---

## 8. Data Model

The project follows a customer-centric relational data model with separate customer and branch reference tables.

One-to-many relationships connect customer profiles with their associated accounts, products and financial records.

```mermaid
erDiagram
    Customers_Clean ||--o{ Accounts_Clean : owns
    Customers_Clean ||--o{ Customer_Products_Clean : holds
    Customers_Clean ||--o{ Financials_Clean : contributes
    Branches_Clean ||--o{ Accounts_Clean : manages
```

### Relationship Structure

| Primary Table | Related Table | Relationship |
|---|---|---|
| Customers_Clean | Accounts_Clean | One-to-Many |
| Customers_Clean | Customer_Products_Clean | One-to-Many |
| Customers_Clean | Financials_Clean | One-to-Many |
| Branches_Clean | Accounts_Clean | One-to-Many |

This model supports dynamic filtering, customer segmentation, financial aggregation and customer-level drillthrough.

---

## 9. Key Performance Indicators

The following metrics represent the baseline dashboard snapshot.

| KPI | Value |
|---|---:|
| Total Customers | 971 |
| Active Customers | 418 |
| Dormant Customers | 279 |
| Closed Customers | 125 |
| Unknown Customer Status | 149 |
| Closure Rate (Churn Proxy) | 15.21% |
| Dormant Customer Share | 28.73% |
| Dormant Customer Rate | 33.94% |
| Early Tenure Closure Rate | 22.06% |
| Total Account Balance | ₹128 Crores |
| Total Interest Income | ₹80.17 Lakhs |
| Total Fee Income | ₹19.83 Lakhs |
| Total Service Cost | ₹32.57 Lakhs |
| Net Financial Contribution | ₹67.43 Lakhs |
| Dormant Customer Contribution | ₹20.04 Lakhs |
| Dormant Customers with Active Products | 106 |

**Note:** Dormant Customer Share considers all customers, whereas Dormant Customer Rate and Closure Rate consider only customers with known status.

All financial figures are simulated.

---

## 10. DAX Measures

Reusable DAX measures were developed to maintain consistent calculations across the dashboard pages.

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(Customers_Clean[CustomerID])
```

### Active Customers

```dax
Active Customers =
CALCULATE(
    [Total Customers],
    Customers_Clean[CustomerStatus] = "Active"
)
```

### Closed Customers

```dax
Closed Customers =
CALCULATE(
    [Total Customers],
    Customers_Clean[CustomerStatus] = "Closed"
)
```

### Dormant Customers

```dax
Dormant Customers =
CALCULATE(
    [Total Customers],
    Customers_Clean[CustomerStatus] = "Dormant"
)
```

### Known Status Customers

```dax
Known Status Customers =
CALCULATE(
    [Total Customers],
    REMOVEFILTERS(Customers_Clean[CustomerStatus]),
    Customers_Clean[CustomerStatus]
        IN {"Active", "Dormant", "Closed"}
)
```

### Closure Rate

```dax
Closure Rate =
DIVIDE(
    [Closed Customers],
    [Known Status Customers],
    0
)
```

### Dormant Customer Share

```dax
Dormant Customer Share =
DIVIDE(
    [Dormant Customers],
    [Total Customers],
    0
)
```

### Early Tenure Closure Rate

```dax
Early Tenure Closure Rate =
CALCULATE(
    [Closure Rate],
    Customers_Clean[Tenure Group] = "0-1 Years"
)
```

### Net Financial Contribution

```dax
Net Financial Contribution (Lakhs) =
    [Total Interest Income (Lakhs)]
    + [Total Fee Income (Lakhs)]
    - [Total Service Cost (Lakhs)]
```

The documented financial measures use matched customer records with complete financial components.

---

## 11. Dashboard Overview

BankPulse 360 consists of seven interconnected analytical pages, progressing from executive-level monitoring to individual customer investigation and business recommendations.

### 11.1 Executive Overview

Provides a consolidated view of the banking customer base, account balances, customer status and simulated financial performance.

**Key analytical areas:**

- Customer status distribution
- State-wise customer distribution
- Account balance by branch state
- Financial contribution by occupation
- Executive KPI monitoring

![Executive Overview](Screenshots/01_Executive_Overview.webp)

---

### 11.2 Customer Intelligence

Provides a deeper understanding of customer demographics, financial profiles and relationship characteristics.

**Key analytical areas:**

- Customer distribution by gender
- Age-group segmentation
- Annual income segmentation
- Customer relationship duration
- Geographical distribution
- Credit-score segmentation

![Customer Intelligence](Screenshots/02_Customer_Intelligence.webp)

---

### 11.3 Customer Churn Analysis

Examines customer closure patterns across demographic and banking relationship segments.

The analysis separates closure counts from closure rates to provide a more meaningful understanding of customer segments.

**Key analytical areas:**

- Closure rate by age group
- Closure rate by occupation
- Closure rate by tenure
- Closed customers by state
- Closure rate by credit-score segment
- Dormant customer analysis

![Customer Churn Analysis](Screenshots/03_Churn_Analysis.webp)

---

### 11.4 Banking Profitability Analysis

Evaluates simulated customer financial contribution by combining interest income, fee income and estimated service costs.

**Key analytical areas:**

- Interest and fee income analysis
- Estimated service-cost analysis
- Financial contribution by occupation
- Financial contribution by state
- Financial contribution by age and customer status
- Top contributing customers

![Banking Profitability Analysis](Screenshots/04_Profitability_Analysis.webp)

---

### 11.5 Customer Retention Intelligence

Focuses on identifying dormant customers who may still maintain valuable relationships with the bank.

**Key analytical areas:**

- Dormant customers by relationship duration
- Dormant customer financial contribution
- Active banking products held by dormant customers
- Average monthly product usage
- Dormant customer segmentation
- Top dormant customers by financial contribution

![Customer Retention Intelligence](Screenshots/05_Retention_Intelligence.webp)

---

### 11.6 Customer 360 — Customer Profile

Provides an individual customer-level view through Power BI drillthrough functionality.

This page connects customer demographics with account information, banking products and simulated financial records, enabling a more complete understanding of an individual customer relationship.

**Key analytical areas:**

- Personal and demographic information
- Customer banking accounts
- Account balances
- Banking product portfolio
- Product usage
- Customer financial contribution

![Customer 360 Profile](Screenshots/06_Customer_Details.webp)

---

### 11.7 Executive Insights and Recommendations

Summarizes the most relevant analytical findings and translates them into practical business recommendations.

Each insight connects three elements:

- Observed finding
- Business interpretation
- Recommended action

![Executive Insights](Screenshots/07_Executive_Insights.webp)

---

## 12. Key Business Findings

### Customer Base and Dormancy

Out of 971 customers, 279 customers are classified as dormant, representing 28.73% of the overall customer base.

Additionally, 149 customers have an unknown status, highlighting an opportunity to improve customer data quality.

### Early-Tenure Customer Closure

Customers with 0–1 years of banking relationship duration recorded the highest closure rate at 22.06%.

In comparison, customers with 6–10 years of tenure recorded a closure rate of 13.62%.

This suggests that early customer engagement and onboarding practices deserve further investigation.

### Dormant Customer Retention Opportunity

Among the 279 dormant customers, 106 customers still hold at least one active banking product.

Dormant customers also generate approximately ₹20.04 lakhs in simulated financial contribution.

These findings demonstrate that customer dormancy does not necessarily indicate the absence of an ongoing banking relationship or financial value.

### Occupational Value and Closure Patterns

Freelancers recorded the highest aggregate simulated financial contribution among occupational segments at approximately ₹12.36 lakhs.

The same segment recorded a closure rate of 17.76%, making it a relevant group for further retention analysis.

### Age-Based Financial Contribution

Customers aged 60 and above generated the highest aggregate financial contribution among age groups, at approximately ₹26.37 lakhs.

Further analysis of contribution per customer would help distinguish individual customer value from the effect of segment size.

---

## 13. Business Recommendations

| Business Finding | Recommended Action |
|---|---|
| Elevated early-tenure closure rate | Review onboarding processes and introduce early customer check-ins |
| Dormant customers with active products | Investigate product engagement and potential reactivation opportunities |
| Unknown customer statuses | Improve customer data collection and status-management processes |
| High contribution and elevated closure among freelancers | Investigate customer needs, product suitability and service experience |
| High aggregate contribution from senior customers | Evaluate customer service requirements and contribution per customer |
| Inconsistent customer and product statuses | Review individual customer relationships before making retention decisions |

The recommendations represent areas for further business investigation rather than proven causal solutions.

---

## 14. Technical Skills Demonstrated

This project demonstrates practical experience in:

- Business requirement analysis
- Data profiling and exploration
- Data cleaning and transformation
- Handling missing and inconsistent data
- Primary and foreign key relationships
- Relational data modelling
- DAX measures and calculated columns
- Filter context and aggregation
- Customer segmentation
- KPI design and development
- Interactive dashboard development
- Slicers and visual interactions
- Drillthrough implementation
- Financial contribution analysis
- Business storytelling
- Technical project documentation

---

## 15. Repository Structure

```text
Mini-Project/
│
├── README.md
│
├── Dashboard/
│   └── MiniProject.pbix
│
├── Documentation/
│   └── BankPulse 360 Analysis Documentation.pdf
│
├── Screenshots/
│   ├── 01_Executive_Overview.webp
│   ├── 02_Customer_Intelligence.webp
│   ├── 03_Churn_Analysis.webp
│   ├── 04_Profitability_Analysis.webp
│   ├── 05_Retention_Intelligence.webp
│   ├── 06_Customer_Details.webp
│   └── 07_Executive_Insights.webp
│
└── Dataset/
    ├── customers_raw.csv
    ├── accounts_raw.csv
    ├── branches_raw.csv
    ├── customer_products_raw.csv
    └── customer_financials_simulated_raw.csv
```

The Dataset directory is included in the proposed structure for reproducibility when the original synthetic CSV files are available.

---

## 16. Project Files

| File | Description |
|---|---|
| [Power BI Dashboard](Dashboard/MiniProject.pbix) | Interactive Power BI project file |
| [Project Documentation](Documentation/BankPulse%20360%20Analysis%20Documentation.pdf) | Detailed technical and business documentation |
| [Dashboard Screenshots](Screenshots/) | Visual previews of all seven dashboard pages |

---

## 17. How to Use the Project

### Prerequisites

- Microsoft Power BI Desktop
- Original synthetic CSV datasets, if a data refresh is required

### Steps

1. Clone or download this GitHub repository.
2. Navigate to the Dashboard folder.
3. Open `MiniProject.pbix` using Power BI Desktop.
4. Explore the seven dashboard pages.
5. Use the available slicers to analyze customer segments.
6. Right-click an eligible customer record and use drillthrough to explore the Customer Details page.
7. If refreshing the data, update the CSV source paths through Power Query.
8. Refer to the project documentation for detailed methodology and analytical findings.

---

## 18. Project Limitations

- The project uses synthetic banking datasets.
- Closed customer status is used as a proxy for customer churn.
- Historical customer status transitions are not available for calculating verified churn over time.
- Financial contribution is simulated and does not represent actual banking profit.
- Missing and unmatched records may influence certain analytical results.
- Aggregate contribution should not be interpreted as contribution per customer.
- The analysis identifies patterns and associations rather than establishing causation.
- Predictive churn modelling is outside the current project scope.

---

## 19. Future Enhancements

The project can be extended through:

- Historical customer churn trend analysis
- Date dimensions and time-intelligence measures
- Customer lifetime value analysis
- Predictive churn modelling
- Customer-level retention risk scoring
- Product-level financial contribution analysis
- Automated data-quality monitoring
- SQL database integration
- Scheduled dashboard refresh
- Power BI Service deployment
- Retention strategy effectiveness monitoring

---

## 20. Conclusion

BankPulse 360 demonstrates how multiple disconnected banking datasets can be transformed into a unified business intelligence solution.

The project combines data preparation, relational modelling, DAX calculations, customer segmentation, financial contribution analysis and interactive reporting to provide a comprehensive view of banking customer relationships.

One of the central findings is that customer dormancy does not always represent a complete loss of financial value. Understanding customer status alongside product engagement and financial contribution creates a stronger foundation for retention-related analysis.

Through its seven dashboard pages, BankPulse 360 demonstrates the ability to move beyond conventional reporting and communicate meaningful, business-oriented insights using Power BI.

---

## Disclaimer

This project was developed for educational and portfolio purposes using synthetic banking data.

Customer closure status is treated as a proxy for churn rather than verified historical customer attrition.

Net financial contribution is calculated as simulated interest income plus fee income minus estimated service costs. It does not represent actual bank revenue or audited profitability.

---

## Author

**Doppalapudi 
Mohan Raghavendra**

Data Analytics | Business Intelligence | Power BI

---

If you find this project useful, consider giving the repository a star.

**BankPulse 360 — Transforming Banking Data into Business Insights.**
