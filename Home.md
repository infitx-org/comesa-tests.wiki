## Release v1.15.2

**Date:** 2025-10-08 18:24:38 UTC

### Summary of Test Cases

#### **FX Quotes Test Cases (`fxquotes_quotes_test_cases.json`)**
- **DRPP-GP-09: FXP Timeout in Currency Conversion**
  - **Objective:** Validate FXP timeout handling across interscheme combinations.
  - **Expected Result:** Transfer fails with a timeout error. Error is logged, monitored, and the payer FSP is notified.

- **DRPP-GP-10: FXP Processing Errors in Currency Conversion**
  - **Objective:** Validate FXP processing error handling across interscheme combinations.
  - **Expected Result:** Transfer fails with a processing error. Error is logged, monitored, and the payer FSP is notified.

- **DRPP-GP-13: Quoting Service Timeout**
  - **Objective:** Validate quoting service timeout handling for each scheme.
  - **Expected Result:** Transfer fails with a timeout error. Error is logged, monitored, and the payer FSP is notified.

- **DRPP-GP

---
*Generated on $(date -u +"%Y-%m-%d %H:%M:%S UTC")*

