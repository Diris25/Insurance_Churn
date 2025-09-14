# Insurance_Churn
This project analyzes how insurance churn financially and clinically impacts immigrant-heavy communities, with special focus on Medicaid instability and policy risk. 
The goal is to combine data insights with strategic storytelling to show not just the human cost, but also the financial and operational risks for providers.

## Why this project matters
- **Patients:** Coverage gaps lead to delayed care and worse outcomes.
- **Providers:** Churn creates uncompensated care and unstable patient volumes.
- **Policy:** Medicaid redeterminations and new rules can amplify instability.

## My Approach
I’m using public data (Census ACS and CMS Medicaid enrollment) to build a 5-part “board packet” style analysis:  
1. **Executive Summary** – How big is the problem?  
2. **Patient Analysis** – Who is most at risk?  
3. **Payer/Provider** – How unstable is Medicaid coverage?  
4. **Financial Impact** – What does churn cost in dollars?  
5. **Opportunities** – What if churn worsens with policy, or improves with outreach?  

## Data Sources
- **ACS S2701** – Health insurance coverage (nativity, poverty, age).
- **ACS S2702** – Characteristics of the uninsured.
- **ACS S2704** – Public coverage (Medicaid/means-tested).
- **CMS** – Monthly Medicaid/CHIP enrollment (volatility proxy).

## Folder Structure
- `data_raw/` – raw downloads (never edited).
- `data_clean/` – cleaned/renamed CSVs for analysis.
- `model/` – Excel workbook or Power BI file (the dashboard).
- `docs/` – assumptions, data dictionary, sources.
- `exports/` – final charts/images for reports or LinkedIn posts.
