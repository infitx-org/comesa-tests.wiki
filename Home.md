# Test Cases Summary

Here is a summarized version of the given test cases as bullet points:

### FX Quotes Test Cases (fxquotes_quotes_test_cases.json)
- **DRPP-GP-09 FXP Timeout in Currency Conversion**  
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result**: Transfer fails with timeout error, logged/monitored, payer FSP notified.

- **DRPP-GP-10 FXP Processing Errors in Currency Conversion**  
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result**: Transfer fails with processing error, logged/monitored, payer FSP notified.

- **DRPP-GP-13 Quoting Service Timeout**  
  - Validate Quoting Service timeout handling for each scheme.  
  - **Expected Result**: Transfer fails with timeout error, logged/monitored, payer FSP notified.

- **DRPP-GP-14 Quoting Service Processing Error**  
  - Validate Quoting Service processing errors for each scheme.  
  - **Expected Result**: Transfer fails with processing error, logged/monitored, payer FSP notified.

---

### FX Transfers Test Cases (fxtransfers_transfers_test_cases.json)
- **DRPP-GP-15 FXP Timeout in Transfer Process**  
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in FXP response without impacting DFSP positions.

- **DRPP-GP-16 FXP Processing Errors in Transfer Process**  
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result**: Processing error in FXP response without impacting DFSP positions.

- **DRPP-GP-17 FXP Sends ABORTED State in Transfer Process**  
  - Validate FXP service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in FXP response without impacting DFSP positions.

- **DRPP-GP-18 Transfer Service Timeout**  
  - Validate transfer service timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-19 Transfer Service Processing Error**  
  - Validate transfer service processing errors across interscheme combinations.  
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-20 Transfer Service Sends ABORTED State**  
  - Validate Transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

- **DRPP-GP-21 Payee Transfer Service Timeout (Merchant Payment)**  
  - Validate Merchant Payment Transfer service timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-22 Payee Transfer Service Processing Error (Merchant Payment)**  
  - Validate Merchant Payment Transfer service processing errors across interscheme combinations.  
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-23 Payee Transfer Service Sends ABORTED State (Merchant Payment)**  
  - Validate Merchant Payment Transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

---

### Happy Path Test Cases (happy-path.json)
- **DRPP-GP-01 Send Money (Source Currency, Multiple FXPs)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result**: Successful transaction completion.

- **DRPP-GP-03 Merchant Payment (Target Currency, Multiple FXPs)**  
  - Validate successful merchant transaction completion across interscheme combinations.  
  - **Expected Result**: Successful merchant transaction completion.

---

### Parties Test Cases (parties_test_cases.json)
- **DRPP-GP-04 Party Does Not Exist in Any Scheme**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Appropriate error (Party Not Found).

- **DRPP-GP-05 Party Exists in Multiple Schemes Under Different Currencies**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Correct party resolution with configured currencies returned.

- **DRPP-GP-06 Party Moves From One DFSP to Another DFSP in a Single Scheme**  
  - Ensure correct party resolution across interscheme combinations.  
  - **Expected Result**: Smooth transition and correct DFSP returned.

- **DRPP-GP-08 DFSP Has Processing Error, Other DFSPs Return Party Not Found**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Proper error handling; error returned to payer.

---

### Scheme Test Cases (scheme_tests.json)
- **DRPP-GP-12 COMESA Scheme Rule: Test Payer for Max Outgoing**  
  - Ensure enforcement of COMESA scheme rules for outgoing amounts.  
  - **Expected Result**: Transfer rejected with error code 4200 and description: 'Payer limit error - Emulated scheme: invalid outgoing amount.'

- **DRPP-GP-11 COMESA Scheme Rule: Test Payee for Max Incoming**  
  - Ensure enforcement of COMESA scheme rules for incoming amounts.  
  - **Expected Result**: Transfer rejected with error code 4200 and description: 'Payee limit error - Emulated scheme: invalid incoming amount.'

- **COMESA Scheme Rule: Test for Max Payee Outgoing in Regional Scheme**  
  - Ensure enforcement of COMESA scheme rules for regional payee outgoing limits.  
  - **Expected Result**: Transfer rejected with error code 4200 and description: 'Payer limit error - Regional scheme: amount limit exceeded.'

--- 

This provides a structured overview of the test cases, their objectives, and expected results, organized by file type.

