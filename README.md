# Banking & Financial Performance Analytics | Power BI

## Project Overview
A Power BI dashboard exploring customer accounts, deposits, loans, branch performance, and application outcomes using synthetic or anonymized data.

## Business Problem
Banking teams need consistent reporting to monitor portfolio activity and compare performance across branches and customer segments.

## Objectives
- Summarize deposits and loan balances.
- Review application volumes and approval outcomes.
- Compare branch-level performance.
- Examine customer and product segments.
- Track trends over time.

## Suggested Data Tables
Customers, Accounts, Transactions, LoanApplications, Loans, Branches, and Date. Define the grain and relationships for each table.

## Tools
Power BI Desktop, Power Query, DAX, data modeling, drill-through, bookmarks.

## Report Pages
1. Banking Overview
2. Loan Portfolio
3. Customer Segments
4. Branch Performance

## Suggested KPIs
- Total Deposit Balance
- Total Loan Balance
- Active Accounts
- Loan Applications
- Loan Approval Rate
- Average Loan Amount
- Branch-wise Balances

Define whether values are balances, disbursements, or transaction flows. Do not combine these concepts into one measure.

## Analysis Workflow
1. Import and clean source tables.
2. Validate account and customer keys.
3. Build relationships and a Date table.
4. Create DAX measures with documented definitions.
5. Compare branches, products, and time periods.
6. Test report filters and reconcile totals with source data.

## Key Findings
Add verified results:
- Branch with highest deposit balance: [result]
- Loan product with highest application volume: [result]
- Approval rate and period: [result]
- Segment-level observation: [result]

## Repository Structure
```text
Banking-Analytics-PowerBI/
├── README.md
├── data/
├── report/
│   └── Banking_Analytics.pbix
└── screenshots/
```

## Responsible Data Use
Use synthetic or anonymized records. Never upload account numbers, personal identifiers, or confidential financial information.

## How to Use
Open the PBIX in Power BI Desktop, update source paths if needed, and refresh the report.

## Conclusion
The dashboard demonstrates financial data modeling and descriptive portfolio reporting. It is not a credit decision or fraud determination tool.

## Author
[Your Name] | [LinkedIn] | [Portfolio]
