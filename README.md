

## 1. Objective

This project models Pipedrive CRM data using dbt on top of PostgreSQL.
The goal is to design a scalable analytics data model and build a monthly sales funnel report.
The focus is on:
  - Clean layer separation
  - Reusable transformations
  - Event-based funnel logic
  - Maintainability and future extensibility



## 2. Architecture

The project follows a layered dbt structure:
sources → staging → intermediate → marts

Sources:
  - defined in pipedrive_sources.yml.

Staging (stg_*):
  - Column renaming
  - Type standardization
  - Basic cleaning
  - Isolation of raw source logic

Models:
  - stg_activity
  - stg_activity_types
  - stg_deal_changes
  - stg_fields
  - stg_stages
  - stg_users

Intermediate (int_*) - Business logic layer:
  - int_deal_stage_transitions
  - int_deal_stage_events
  - int_sales_call_events

This layer derives stage transition events and prepares reusable analytical building blocks. Stage transitions are derived from deal_changes by detecting changes in stage_id and reconstructing stage entry events with their corresponding timestamps.


Reporting (Marts) - Final model:
  - rep_sales_funnel_monthly

Output columns:

| column       |             description           |
|--------------|-----------------------------------|
| month        |           month of event          |
| kpi_name     |           funnel KPI label        |
| funnel_step  |           step number             |
| deals_count  | number of deals entering the step |


## 3. Design Rationale

This project intentionally separates:
- Raw cleaning (staging)
- Reusable event logic (intermediate)
- Final KPI aggregation (reporting)

This ensures modularity, testability, and future extensibility for additional KPIs without modifying core transformation logic.


## 4. Materialization Strategy

  - Staging: views
  - Intermediate: views or tables
  - Reporting: table
  - Designed for clarity during development and optimized reporting performance.


## 5. Funnel Logic

Stage-based steps:
  - A deal is considered to have entered a funnel step when it transitions into the corresponding CRM stage.
  - Deals are aggregated using `count(distinct deal_id)` per month and funnel step to ensure that multiple events or stage re-entries within the same month do not inflate KPI values. A deal may re-enter a stage multiple times; however, aggregation logic ensures that it is counted once per month per step.
  - Month is derived using `date_trunc('month', event_timestamp)`.

Sales call steps (2.1 / 3.1):
  - Activities are canonicalized by keeping the latest record per `activity_id`.
  - Calls are canonicalized to ensure one logical Sales Call 1 and Sales Call 2 event per deal. If multiple activities exist for the same call number, only one event per `deal_id` and `call_number` is retained.


This event-based modeling approach ensures:
  - No artificial KPI inflation (No double counting)
  - Clear deal-centric funnel tracking
  - Scalability for additional KPIs (Future-proof modeling)


## 6. Assumptions

  - Funnel steps are mapped to CRM stage names.
  - A deal is counted once per month per funnel step based on stage transition events.
  - Stage history completeness is assumed based on available transition data.
  - No timezone adjustments applied.

## 7. Testing

Basic dbt tests implemented:
  - not_null
  - unique
  - relationships

In addition, data validation checks were performed to ensure:
  - No fully duplicated stage transition payloads exist
  - No duplicate stage entry events per deal and timestamp
  - No duplicate call_number per deal

Tests are defined in corresponding .yml files.


## 8. How to Run

  - docker compose up
  - pip install dbt-core dbt-postgres
  - dbt deps
  - dbt debug
  - dbt run
  - dbt test

Output table:
  - public.rep_sales_funnel_monthly


## 9. Validating the Final Output

After running `dbt run`, the final table can be validated with:

```sql
select *
from public_pipedrive_analytics.rep_sales_funnel_monthly
order by month, funnel_step;
```


Quick sanity checks:


```sql
-- Check for null values
select *
from public_pipedrive_analytics.rep_sales_funnel_monthly
where month is null
   or kpi_name is null
   or deals_count is null;

-- Check monotonic funnel behavior per month
select month, sum(deals_count)
from public_pipedrive_analytics.rep_sales_funnel_monthly
group by month
order by month;
```


## Configuration

Note: `profiles.yml` is not included for security reasons. Please configure your local dbt profile using the credentials provided in the assignment instructions.


## Setup

1. Download Docker Desktop (if you don’t have installed) using the official website, install and launch.
2. Fork this Github project to you Github account. Clone the forked repo to your device.
3. Open your Command Prompt or Terminal, navigate to that folder, and run the command `docker compose up`.
4. Now you have launched a local Postgres database with the following credentials:
 ```
    Host: localhost
    User: admin
    Password: admin
    Port: 5432 
```
5. Connect to the db via a preferred tool (e.g. DataGrip, Dbeaver etc)
6. Install dbt-core and dbt-postgres using pip (if you don’t have) on your preferred environment.
7. Now you can run `dbt run` with the test model and check public_pipedrive_analytics schema to see the dbt result (with one test model)

## Project
1. Remove the test model once you make sure it works
2. Dive deep into the Pipedrive CRM source data to gain a thorough understanding of all its details. (You may also research the Pipedrive CRM tool terms).
3. Define DBT sources and build the necessary layers organizing the data flow for optimal relevance and maintainability.
4. Build a reporting model (rep_sales_funnel_monthly) with monthly intervals, incorporating the following funnel steps (KPIs):  
  &nbsp;&nbsp;&nbsp;Step 1: Lead Generation  
  &nbsp;&nbsp;&nbsp;Step 2: Qualified Lead  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Step 2.1: Sales Call 1  
  &nbsp;&nbsp;&nbsp;Step 3: Needs Assessment  
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Step 3.1: Sales Call 2  
  &nbsp;&nbsp;&nbsp;Step 4: Proposal/Quote Preparation  
  &nbsp;&nbsp;&nbsp;Step 5: Negotiation  
  &nbsp;&nbsp;&nbsp;Step 6: Closing  
  &nbsp;&nbsp;&nbsp;Step 7: Implementation/Onboarding  
  &nbsp;&nbsp;&nbsp;Step 8: Follow-up/Customer Success  
  &nbsp;&nbsp;&nbsp;Step 9: Renewal/Expansion
5. Column names of the reporting model: `month`, `kpi_name`, `funnel_step`, `deals_count`
6. “Git commit” all the changes and create a PR to your forked repo (not the original one). Send your repo link to us.

