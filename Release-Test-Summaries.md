# Release Test Summaries

This page contains automated test summaries for each release.

---

## Release v1.15.2

**Date:** 2025-10-08 18:09:19 UTC

**Download:** [test-summary-v1.15.2.md]()

Here is a summarized version of the test cases you provided:

### **FX Quotes Test Cases (File: fxquotes_quotes_test_cases.json)**  
- **DRPP-GP-09: FXP Timeout in Currency Conversion**  
  - Validate FXP timeout handling across interscheme combinations.  
  - Transfer fails with a timeout error, logged and monitored; payer FSP is notified.  

- **DRPP-GP-10: FXP Processing Errors in Currency Conversion**  
  - Validate FXP processing error handling across interscheme combinations.  
  - Transfer fails with a processing error, logged and monitored; payer FSP is notified.  

- **DRPP-GP-13: Quoting Service Timeout**  
  - Validate Quoting Service timeout handling for each scheme.  
  - Transfer fails with a timeout error, logged and monitored; payer FSP is notified.  

- **DRPP-GP-14: Quoting Service Processing Error**  
  - Validate Quoting

---
*Generated on $(date -u +"%Y-%m-%d %H:%M:%S UTC")*

