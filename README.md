# COVID-19 Analysis to Prepare for Disease X

## Project Summary
This project uses Tableau to analyze global COVID-19 trends and extract practical lessons for future pandemic preparedness ("Disease X").

The analysis is structured as a story-driven dashboard sequence, moving from global patterns to policy, vaccination, and inequality-related outcomes.

## Problem Statement
Global pandemic outcomes varied significantly across countries and regions, even when facing the same virus. Decision-makers need evidence on which factors were most associated with severe outcomes, where response gaps occurred, and what should be prioritized before the next pandemic.

This project addresses the question:

How can insights from COVID-19 data help governments and health systems better prepare for Disease X?

Note: Disease X is treated as a placeholder for a future high-threat pathogen, and COVID-19 is used as a real-world stress test for preparedness planning.

## Data Source
- Primary source: Our World in Data (OWID) COVID ETL API
  - https://docs.owid.io/projects/etl/api/covid/
- Tableau data file used in workbook: Cleaned data based on the years 2020 to 2023

## Analytical Approach (Chart-Based Story)
The Tableau story is organized into the following views:

1. **Continental Impact: Average Deaths Per Million**
   - Compares average mortality burden across continents.
   - Uses a latest-date filter and population threshold to reduce small-country distortion.

2. **Global COVID-19 Waves: New Cases and Deaths Over Time**
   - Tracks global pandemic waves using smoothed new cases and smoothed new deaths by month.
   - Supports temporal comparison of infection surges versus mortality trends.

3. **Differential Spread: COVID-19 Deaths Per Million (Map)**
   - Maps country-level deaths per million at the latest available date.
   - Enables hotspot identification and geographic concentration analysis.

4. **The Wealth Paradox: Richer Does Not Mean Better**
   - Relates GDP per capita to deaths per million.
   - Tests whether economic wealth reliably predicts lower pandemic mortality.

5. **The Global Race to Vaccinate: Snapshot of Key Countries**
   - Compares vaccination progress (`people_fully_vaccinated_per_hundred`) over time for selected countries (Brazil, Canada, Japan, Singapore, South Africa, United States).
   - Highlights cross-country differences in access and rollout speed.

6. **Government Policy vs Pandemic Outcome**
   - Compares average stringency index against deaths per million.
   - Examines whether stricter policy settings alone correlate with better outcomes.

## Key Findings from the Story Points
Based on the workbook story captions:

- Europe and South America showed high average deaths per million.
- New deaths became less coupled with new cases after 2021 (consistent with vaccination-era effects).
- Hotspots were concentrated in Eastern Europe and the Americas.
- Wealthier countries did not consistently show lower death rates.
- Vaccine access and rollout were uneven across countries.
- Lockdown strictness alone did not determine final outcomes.

## Why This Matters for Disease X
The analysis suggests future preparedness should be multi-dimensional rather than policy-only:

- Build equitable vaccine access and faster distribution pipelines.
- Strengthen health-system readiness, not only restrictions.
- Use country- and region-specific risk monitoring (not one-size-fits-all responses).
- Track outcome metrics (deaths, excess burden) alongside intervention intensity.
- Treat preparedness as a systems challenge where delayed action can create nonlinear failure risk.

## Tools Used
- Tableau (story dashboard and visual analysis)
- SQL (Big Query) for data exploration and extraction
- CSV data preparation from OWID indicators

## How to View
1. Open the `.twbx` file in Tableau Desktop or Tableau Reader.
2. Navigate to the story pages under **Story 1**.
3. Review each chart in sequence to follow the problem-to-insight narrative.

## Limitations
- Observational analysis: charts show associations, not causal proof.
- Country reporting quality and timing may vary.
- Some indicators are sensitive to definition and data completeness differences across regions.