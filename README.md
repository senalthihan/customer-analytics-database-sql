# Customer Analytics Database Project

A database design and development project for "The Food Specialist 
(TFS)" — an event management company. Combines advanced SQL 
development with predictive analytics using Orange.

## Tools Used
SQL (MySQL), Orange Data Analytics, MySQL Workbench

## Part 1: Advanced SQL
Built the following database objects for an event management system:

- **Stored Procedure** — Calculates total event cost with client 
  details and applies 10% discount for 100+ participants
- **Nested Query** — Filters events with above-average total cost, 
  including supplier and location data
- **Function** — Returns combined event cost and client name in 
  a single output
- **Trigger** — Automatically logs new event insertions with 
  timestamp into an EventLogs audit table
- **View** — EventSummaryView consolidating event type, date, 
  participants, and total cost

## Part 2: Database Administration
Analysed data protection strategies, backup challenges, and 
recommendations for cloud-based and automated backup solutions 
aligned with the Australian Privacy Act 1988 and GDPR.

## Part 3: Predictive Analytics (Orange)
Built a predictive model to forecast operating costs (OpCost):
- Models tested: Linear Regression, Random Forest, SVM
- Best model: **Linear Regression** (R² = 0.991)
- Key finding: Event length (+0.995) and participant count (+0.718) 
  are the strongest predictors of operating cost

## Team Project — RMIT University
