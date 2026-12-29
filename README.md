# -Renovation-Loan-Eligibility-Screening-System-Python-
# Renovation Loan Eligibility Screening System (Python)

A Python financial screening tool reading applicant data from CSV, computing **Debt Service Ratio (DSR)**, and applying three-tier screening logic.

## Screening Logic
```text
DSR = (monthly commitments ÷ monthly income) × 100

• LOAN GRANTED  — income ≥ $4,000 AND DSR < 40%
• REVIEW CLIENT — income ≥ $4,000 AND 40% ≤ DSR < 60%
• LOAN REJECTED — income < $4,000 OR DSR ≥ 60%
