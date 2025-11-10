# Test Cases Summary

### Grouped Summary of Test Cases

#### **File: fxquotes_quotes_test_cases.json**
- **DRPP-GP-09 FXP timeout in currency conversion**
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result**: Transfer fails with timeout error; error is logged and monitored, and payer FSP is notified.
  
- **DRPP-GP-10 FXP processing errors in currency conversion**
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result**: Transfer fails with processing error; error is logged and monitored, and payer FSP is notified.
  
- **DRPP-GP-13 Quoting Service Timeout**
  - Validate Quoting Service timeout handling for each scheme.  
  - **Expected Result**: Transfer fails with timeout error; error is logged and monitored, and payer FSP is notified.
  
- **DRPP-GP-14 Quoting Service Processing Error**
  - Validate Quoting Service processing errors for each scheme.  
  - **Expected Result**: Transfer fails with processing error; error is logged and monitored, and payer FSP is notified.

---

#### **File: fxtransfers_transfers_test_cases.json**
- **DRPP-GP-15 FXP timeout in transfer process**
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result**: FXP response timeout error without impacting DFSP positions.
  
- **DRPP-GP-16 FXP processing errors in transfer process**
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result**: FXP response processing error without impacting DFSP positions.
  
- **DRPP-GP-17 FXP sends ABORTED state in transfer process**
  - Validate FXP service ABORTED state response across interscheme combinations.  
  - **Expected Result**: FXP response with ABORTED state without impacting DFSP positions.
  
- **DRPP-GP-18 Transfer Service Timeout**
  - Validate transfer service timeout handling across interscheme combinations.  
  - **Expected Result**: Transfer service response timeout error without impacting DFSP positions.
  
- **DRPP-GP-19 Transfer Service Processing Error**
  - Validate transfer service processing errors across interscheme combinations.  
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.
  
- **DRPP-GP-20 Transfer Service sends ABORTED state**
  - Validate Transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.
  
- **DRPP-GP-21 Payee Transfer Service Timeout for Merchant Payment**
  - Validate Merchant Payment Transfer service timeout handling across interscheme combinations.  
  - **Expected Result**: Transfer service timeout error without impacting DFSP positions.
  
- **DRPP-GP-22 Payee Transfer Service Processing Error for Merchant Payment**
  - Validate Merchant Payment Transfer service processing errors across interscheme combinations.  
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.
  
- **DRPP-GP-23 Payee Transfer Service sends ABORTED state for Merchant Payment**
  - Validate Merchant Payment Transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

---

#### **File: happy-path.json**
- **DRPP-GP-01 Send Money (Source Currency, Multiple FXPs)**
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result**: Successful transaction completion.
  
- **DRPP-GP-03 Merchant Payment (Target Currency, Multiple FXPs)**
  - Validate successful merchant transaction completion across interscheme combinations.  
  - **Expected Result**: Successful merchant transaction completion.

---

#### **File: parties_test_cases.json**
- **DRPP-GP-04 Party does not exist in any scheme**
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Appropriate error: "Party Not Found."
  
- **DRPP-GP-05 Party exists in multiple schemes under different currencies**
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Correct party resolution with configured currencies returned.
  
- **DRPP-GP-06 Party moves from one DFSP to another DFSP in a single scheme**
  - Ensure correct party resolution across interscheme combinations.  
  - **Expected Result**: Smooth transition and correct DFSP returned.
  
- **DRPP-GP-08 The DFSP that has the Party throws processing error while the other DFSPs return Party Not Found error**
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Proper error handling; error returned to the Payer.

---

#### **File: scheme_tests.json**
- **DRPP-GP-11 COMESA Scheme Rule: Test Payee for Max incoming**
  - Ensure enforcement of COMESA scheme rules for maximum incoming amount for each scheme.  
  - **Expected Result**: Transfer rejected with error code 4200, "Payee limit error - Emulated scheme: invalid incoming amount."
  
- **DRPP-GP-12 COMESA Scheme Rule: Test Payer for Max outgoing**
  - Ensure enforcement of COMESA scheme rules for maximum outgoing amount for each scheme.  
  - **Expected Result**: Transfer rejected with error code 4200, "Payer limit error - Emulated scheme: invalid outgoing amount."
  
- **COMESA Scheme Rule: Test for Max Payee Outgoing in region scheme**
  - Ensure enforcement of COMESA scheme rules for maximum outgoing amount in the regional scheme.  
  - **Expected Result**: Transfer rejected with error code 4200, "Payer limit error - Regional scheme: amount limit exceeded."

