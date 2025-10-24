# Test Cases Summary

### Summary of Test Cases

#### **File: fxquotes_quotes_test_cases.json**
- **DRPP-GP-09 (FXP Timeout in Currency Conversion)**  
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result**: Transfer fails with timeout error; error logged/monitored, payer FSP notified of failure.

- **DRPP-GP-10 (FXP Processing Errors in Currency Conversion)**  
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result**: Transfer fails with processing error; error logged/monitored, payer FSP notified of failure.

- **DRPP-GP-13 (Quoting Service Timeout)**  
  - Validate quoting service timeout handling for each scheme.  
  - **Expected Result**: Transfer fails with timeout error; error logged/monitored, payer FSP notified.

- **DRPP-GP-14 (Quoting Service Processing Error)**  
  - Validate quoting service processing error handling for each scheme.  
  - **Expected Result**: Transfer fails with processing error; error logged/monitored, payer FSP notified.

---

#### **File: fxtransfers_transfers_test_cases.json**
- **DRPP-GP-15 (FXP Timeout in Transfer Process)**  
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in FXP response; DFSP positions remain unaffected.

- **DRPP-GP-16 (FXP Processing Errors in Transfer Process)**  
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result**: Processing error in FXP response; DFSP positions remain unaffected.

- **DRPP-GP-17 (FXP Sends ABORTED State in Transfer Process)**  
  - Validate FXP service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in FXP response; DFSP positions remain unaffected.

- **DRPP-GP-18 (Transfer Service Timeout)**  
  - Validate transfer service timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in transfer service response; DFSP positions remain unaffected.

- **DRPP-GP-19 (Transfer Service Processing Error)**  
  - Validate transfer service processing errors across interscheme combinations.  
  - **Expected Result**: Processing error in transfer service response; DFSP positions remain unaffected.

- **DRPP-GP-20 (Transfer Service Sends ABORTED State)**  
  - Validate transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in transfer service response; DFSP positions remain unaffected.

- **DRPP-GP-21 (Payee Transfer Service Timeout for Merchant Payment)**  
  - Validate Merchant Payment transfer service timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in transfer service response; DFSP positions remain unaffected.

- **DRPP-GP-22 (Payee Transfer Service Processing Error for Merchant Payment)**  
  - Validate Merchant Payment transfer service processing errors across interscheme combinations.  
  - **Expected Result**: Processing error in transfer service response; DFSP positions remain unaffected.

- **DRPP-GP-23 (Payee Transfer Service Sends ABORTED State for Merchant Payment)**  
  - Validate Merchant Payment transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in transfer service response; DFSP positions remain unaffected.

---

#### **File: happy-path.json**
- **DRPP-GP-01 (Send Money: Source Currency, Multiple FXPs)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result**: Successful transaction completion.

- **DRPP-GP-03 (Merchant Payment: Target Currency, Multiple FXPs)**  
  - Validate successful Merchant Payment transaction completion across interscheme combinations.  
  - **Expected Result**: Successful merchant transaction completion.

---

#### **File: parties_test_cases.json**
- **DRPP-GP-04 (Party Does Not Exist in Any Scheme)**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Error: Party Not Found.

- **DRPP-GP-05 (Party Exists in Multiple Schemes Under Different Currencies)**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Correct party resolution with configured currencies returned.

- **DRPP-GP-06 (Party Moves Between DFSPs in a Single Scheme)**  
  - Ensure correct party resolution across interscheme combinations.  
  - **Expected Result**: Smooth transition; correct DFSP returned.

- **DRPP-GP-08 (Processing Error in DFSP With Other DFSPs Returning Party Not Found)**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Proper error handling; Payer receives error.

---

#### **File: scheme_tests.json**
- **DRPP-GP-12 (COMESA Scheme Rule: Max Outgoing for Payer)**  
  - Ensure enforcement of COMESA scheme rules for outgoing amounts.  
  - **Expected Result**: Transfer rejected (Error Code 4200, 'Payer limit error - Emulated scheme: invalid outgoing amount').

- **DRPP-GP-11 (COMESA Scheme Rule: Max Incoming for Payee)**  
  - Ensure enforcement of COMESA scheme rules for incoming amounts.  
  - **Expected Result**: Transfer rejected (Error Code 4200, 'Payee limit error - Emulated scheme: invalid incoming amount').

- **Test for Max Payee Outgoing in Regional Scheme**  
  - Ensure enforcement of COMESA scheme rules for regional scheme.  
  - **Expected Result**: Transfer rejected (Error Code 4200, 'Payer limit error - Regional scheme: amount limit exceeded').  

