# Prism Insurance Pvt. Ltd.

### Dashboard Link: https://app.powerbi.com/links/vW9pNPilL8ctid=5c5713d0-1ced-4fe1-90ad-30e113d43db8&pbi_source=linkShare

## Problem Statement

This dashboard helps Prism Insurance Pvt. Ltd. understand its policy portfolio, claims behavior, and customer base across 10,000 policies spanning Auto, Health, Home, Life, and Travel policy types. Through slicers on PolicyNumber, ClaimNumber, and CustomerID, along with breakdowns by gender, age group, policy type, and claim status, it helps identify which policy types carry the highest premium and coverage exposure, which age groups drive claim amounts, and how many policies are currently active versus inactive. Role-based views (Travel, Health, Auto, Life, Home) further let each business line see only the data relevant to it, supporting more targeted underwriting, renewal, and claims-management decisions.

Since Rejected claims (~43.5%) outnumber both Settled (~33.9%) and Pending (~22.6%) claims, the company should take a closer look at its underwriting and claims-approval criteria.

Also, since 41.9% of all policies are already Inactive as of the reference cutoff date, the company should focus on renewal outreach to reduce policy lapse rates.

### Steps followed

- Step 1 : Imported the raw insurance data into MS SQL Server (database "insurancedb", table "InsuranceData") containing 10,000 policy records across 13 columns — PolicyNumber, CustomerID, Gender, Age, PolicyType, PolicyStartDate, PolicyEndDate, PremiumAmount, CoverageAmount, ClaimNumber, ClaimDate, ClaimAmount, and ClaimStatus.

- Step 2 : Loaded the data into Power BI Desktop directly from the MS SQL Server database.

- Step 3 : Performed data profiling in Power BI to check column quality, distinct counts, and nulls (used to identify PolicyNumber, ClaimNumber, and CustomerID as primary keys, since a primary key must have a distinct count equal to its unique count).

- Step 4 : In Report View, added slicers for PolicyNumber, ClaimNumber, and CustomerID, along with a company name text box.

- Step 5 : Formatted the slicers and added new card visuals for Premium Amount, Coverage Amount, and Claim Amount.

- Step 6 : Added a multi-row card for Gender and a ribbon chart for Number of Claims by Claim Status.

- Step 7 : Added a stacked bar chart for Premium Amount by Policy Type.

- Step 8 : Since there was no existing age column to segment customers, created a conditional Age Group column with the following buckets:

  (i) Age 18–24 → Young Adults

  (ii) Age 25–59 → Adults

  (iii) Age 60+ → Elder

- Step 9 : Added a line chart for Claim Amount by Age Group.

- Step 10 : Added a new conditional column named "Active/Inactive" to track policy status, using logic such as:

  (i) If Policy End Date <= a reference cutoff date → Inactive

  (ii) Else → Active

- Step 11 : Added a donut chart showing the Count of Active/Inactive Policies.

- Step 12 : Added a matrix chart with:

  Rows → Policy Type

  Columns → Claim Status

  Values → Sum of Coverage Amount

- Step 13 : Published the report to Power BI Service.

- Step 14 : Set up scheduled refresh in Power BI Service so the report automatically refreshes as new data is entered into the database.

- Step 15 : Created a second page named "Data" and added the full dataset as a table for reference.

- Step 16 : Applied a drill-through filter on Policy Type, allowing users to filter from one page to another based on the selected policy type.

- Step 17 : Created roles in Power BI Desktop for each Policy Type — Travel Role, Health Role, Auto Role, Life Role, and Home Role — so each role can be scoped to view only its relevant data.

- Step 18 : Implemented Row-Level Security (RLS) in Power BI Service and assigned it to the roles created above (e.g., Health Role), then published the updated report. RLS ensures that only the person assigned to a given role can view that role's data, and no external/unassigned person can access it.


# Insights

A multi-page report was created on Power BI Desktop & it was then published to Power BI Service.

Following inferences can be drawn from the dashboard;

### [1] Dataset Overview

Total policy records = 10,000 (unique Policy Numbers, Customer IDs, and Claim Numbers)

Policy Types = 5 (Travel, Health, Auto, Life, Home)

Gender split = near-even (5,003 Male, 5,001 Female)

Age range = 18 to 87 years, average age ~52.3

Policy Start Dates range from Jul 2023 to Jul 2024; Policy End Dates range from Jul 2024 to Jul 2025 (standard 1-year policy term)

### [2] Policy Mix (by number of policies)

a) Travel - 4,148 (largest segment)

b) Health - 2,000

c) Auto - 1,595

d) Life - 1,248

e) Home - 1,013 (smallest segment)

 thus, Travel is by far the most common policy type, making up over 40% of the book.

### [3] Average Premium Amount by Policy Type (highest to lowest)

a) Auto - 601.80

b) Health - 599.86

c) Travel - 597.48

d) Home - 596.48

e) Life - 588.79

thus, premium amounts are fairly close across policy types, with Auto commanding a slightly higher average premium and Life the lowest.

### [4] Average Coverage Amount by Policy Type (highest to lowest)

a) Travel - 60,469.06

b) Home - 60,270.08

c) Health - 60,050.91

d) Life - 59,377.84

e) Auto - 59,226.89

thus, coverage amounts are also tightly clustered (~59K-60K) across all policy types, indicating a fairly standardized coverage structure regardless of policy category.

### [5] Claim Status Breakdown (all policies)

a) Rejected - 4,355 (~43.5%)

b) Settled - 3,386 (~33.9%)

c) Pending - 2,263 (~22.6%)

thus, a substantial share of claims are rejected, which may warrant a closer look at underwriting or claims-approval criteria.

### [6] Average Claim Amount by Age Group

a) Adults (25-59) - 1,693.60

b) Young Adults (18-24) - 1,690.45

c) Elder (60+) - 1,686.74

thus, average claim amounts are nearly identical across all three age groups, suggesting age alone is not a strong driver of claim size in this dataset.

### [7] Policy Status (Active vs Inactive, based on Policy End Date)

a) Active - 5,815 (~58.1%)

b) Inactive - 4,189 (~41.9%)

thus, a large minority of policies have already lapsed as of the reference cutoff date used for the Active/Inactive logic.

### [8] Total Coverage Exposure by Policy Type x Claim Status (Sum of Coverage Amount)

Travel carries the largest total coverage exposure across every claim status (Rejected, Settled, and Pending combined), consistent with it being the largest policy segment by volume. Health and Auto follow as the next-largest exposure segments, while Home and Life carry comparatively smaller total coverage exposure.

These figures will change if different visual filters (slicers, drill-through, or RLS roles) are applied.

### [9] Data Quality Note

No missing values were found in PolicyNumber, CustomerID, Gender, Age, PolicyType, PolicyStartDate, PolicyEndDate, PremiumAmount, CoverageAmount, ClaimNumber, or ClaimStatus. The ClaimDate column contains nulls for records where no claim was filed (4,355 rows, corresponding to the Rejected/zero-claim-amount records) — this is expected, not a data quality issue, since ClaimAmount is correctly set to 0 for those rows. A small number of duplicate rows (7 records tied to 3 Policy Numbers) were also observed in the raw file and should be de-duplicated before final reporting if not already handled in Power Query/SQL.
