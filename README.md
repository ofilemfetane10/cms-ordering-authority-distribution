# Medicare Ordering & Referring Authority in the United States

*A structural analysis of clinical ordering permissions using CMS public data*

---

## Overview

Ordering and referring authority determines **who is allowed to initiate care** within the Medicare system.  
While often treated as an administrative detail, these permissions shape real access to services such as durable medical equipment, hospice care, home health services, and Medicare Part B treatments.

This project examines how ordering authority is **distributed across providers**, using the CMS *Order and Referring* dataset to surface structural patterns, concentration, and access asymmetries.

Rather than evaluating individual clinicians, the analysis focuses on **system design**.

---

## Data Source

- **Dataset:** Order and Referring Providers  
- **Publisher:** Centers for Medicare & Medicaid Services (CMS)  
- **Source:** Provider Enrollment, Chain and Ownership System (PECOS)  
- **Update Frequency:** Semiweekly  
- **Access Method:** CMS Data API  

Public-use data, no patient-level information.

---

## Methodology

1. Retrieved provider-level ordering and referring data via the CMS API  
2. Encoded service permissions as binary indicators:
   - Part B
   - Durable Medical Equipment (DME)
   - Home Health Agency (HHA)
   - Prosthetics, Orthotics & Supplies (PMD)
   - Hospice
3. Constructed a **permission score** representing the number of services each provider is authorized to order
4. Aggregated distributions to examine:
   - Service-level access
   - Provider authority concentration
   - Structural restriction patterns

All analysis was conducted in Python using pandas and matplotlib.

---

## Key Analyses

### 1. Distribution of Ordering Authority per Provider
Examines how many services an average provider is authorized to order, highlighting concentration versus restriction.

### 2. Number of Providers by Service Type
Compares access across service categories to identify structurally constrained areas of care.

### 3. Permission Score Distribution
Summarizes how authority is spread across the provider population, revealing governance asymmetries.

---

## Why This Matters

Access to healthcare is not only about funding or policy —  
it is about **who is permitted to act**.

When ordering authority is unevenly distributed:
- Care pathways narrow  
- Service access becomes geographically and structurally constrained  
- Administrative design quietly shapes patient outcomes  

Understanding these patterns is essential for evaluating equity, efficiency, and resilience in healthcare systems.

---

## Repository Contents

- `cms_ordering_referring_analysis.ipynb` — full analysis notebook  
- `README.md` — project overview and methodology  

---

## Disclaimer

This analysis is based on publicly available CMS Open Data retrieved via the CMS API.  
The findings reflect **structural patterns observed in the retrieved dataset** and are intended for research and educational purposes.  
They do not constitute a complete census, clinical evaluation, or assessment of individual providers.

---

## Author

Ofile Seneo Mfetane  
Business Intelligence & Data Analytics  
