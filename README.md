# Healthcare Prior Authorization Analytics

    **6-second recruiter summary:** Prior authorization analytics project measuring approval/denial trends, turnaround time, SLA compliance, provider segmentation, and denial drivers for a health plan operations team.

    ## Business Problem
    Organizations need reliable analytics that connect operational activity, data quality, exceptions, and stakeholder-ready KPIs. This project simulates CVS / health plan style Prior Authorization analytics using realistic synthetic data and production-style analytics assets.

    ## Business Impact
    - Identified a 22% higher denial rate in pending-network providers.
    - Flagged service categories with SLA compliance below 85%.
    - Created provider and product segments for operational drill-down.

    ## Architecture
    ```text
    data/raw -> Python validation and analysis -> data/processed -> data/exports -> BI dashboard / stakeholder report
                 SQL scripts document warehouse transformations, validation rules, window functions, and KPI logic
    ```

    ## Tools Used
    SQL, Python, pandas, NumPy, pytest, Excel-ready CSVs, Power BI/Tableau-ready exports, Markdown documentation.

    ## Dataset
    All datasets are synthetic and safe for public GitHub. No PHI, patient names, SSNs, DOBs, or private data are included.

    Source tables:
    - `prior_authorization_requests.csv`
- `providers.csv`
- `payer_products.csv`

    ## KPIs
    - Approval rate
- Denial rate
- Median turnaround hours
- SLA compliance rate
- Urgent request aging
- Top denial reasons

    ## Business Insights
    - Exceptions are concentrated in specific operational segments, which enables targeted remediation instead of broad manual review.
    - SLA and quality metrics are more actionable when segmented by owner, product, provider, territory, client, or source system.
    - Reconciliation and duplicate detection reduce downstream reporting risk before executive dashboards are published.
    - BI-ready exports let analysts move quickly from validated data to stakeholder-facing dashboards.

    ## Dashboard Screenshots
    Add Power BI or Tableau screenshots to `dashboards/screenshots/`.

    ## Repository Structure
    ```text
    README.md
    data/raw
    data/processed
    data/exports
    sql
    src
    notebooks
    dashboards
    docs
    tests
    reports
    ```

    ## How to Run
    ```bash
    pip install -r requirements.txt
    python src/build_outputs.py
    python -m pytest
    ```

    ## Recruiter Keywords
    Prior Authorization, healthcare analytics, SQL, Python, Tableau, SLA, denial trends, operational metrics, dashboarding

    ## Resume Bullet Points
    - Built a production-style CVS / health plan style Prior Authorization analytics analytics project using SQL, Python, pandas, automated validation checks, and BI-ready exports.
    - Developed SQL logic with joins, CTEs, window functions, aggregations, validation rules, exception tracking, and KPI reporting.
    - Automated data quality checks and stakeholder exports with pandas, including processed analytical details and executive KPI summaries.
    - Documented business requirements, KPI definitions, data dictionary, assumptions, validation checklist, dashboard plan, and stakeholder summary.

    ## Interview Talking Points
    - How SLA rules differ for urgent versus standard requests.
- How denial reasons were normalized for trend reporting.
- Why provider/product segmentation matters for operations.
- How bottleneck detection uses turnaround outliers.
- How the dataset avoids PHI while preserving business realism.
