# Test Cases Summary

### Summarized Test Cases

#### **File: fxquotes_quotes_test_cases.json**
- **DRPP-GP-09 FXP Timeout in Currency Conversion**
  - **Objective:** Validate FXP timeout handling across interscheme combinations.
  - **Expected Result:** Transfer fails with a timeout error, logged/monitored; payer FSP notified.
- **DRPP-GP-10 FXP Processing Errors in Currency Conversion**
  - **Objective:** Validate FXP processing error handling across interscheme combinations.
  - **Expected Result:** Transfer fails with a processing error, logged/monitored; payer FSP notified.
- **DRPP-GP-13 Quoting Service Timeout**
  - **Objective:** Validate quoting service timeout handling for each scheme.
  - **Expected Result:** Transfer fails with a timeout error, logged/monitored; payer FSP notified.
- **DRPP-GP-14 Quoting Service Processing Error**
  - **Objective:** Validate quoting service processing errors for each scheme.
  - **Expected Result:** Transfer fails with a processing error, logged/monitored; payer FSP notified.

#### **File: fxtransfers_transfers_test_cases.json**
- **DRPP-GP-15 FXP Timeout in Transfer Process**
  - **Objective:** Validate FXP timeout handling for transfer process.
  - **Expected Result:** Timeout error in FXP response; DFSP positions unaffected.
- **DRPP-GP-16 FXP Processing Errors in Transfer Process**
  - **Objective:** Validate FXP processing errors during transfer.
  - **Expected Result:** Processing error in FXP response; DFSP positions unaffected.
- **DRPP-GP-17 FXP Sends ABORTED State in Transfer Process**
  - **Objective:** Validate FXP service ABORTED state handling.
  - **Expected Result:** ABORTED state in FXP response; DFSP positions unaffected.
- **DRPP-GP-18 Transfer Service Timeout**
  - **Objective:** Validate timeout handling in transfer service.
  - **Expected Result:** Timeout error in transfer service response; DFSP positions unaffected.
- **DRPP-GP-19 Transfer Service Processing Error**
  - **Objective:** Validate processing errors in transfer service.
  - **Expected Result:** Processing error in transfer service response; DFSP positions unaffected.
- **DRPP-GP-20 Transfer Service Sends ABORTED State**
  - **Objective:** Validate transfer service ABORTED state handling.
  - **Expected Result:** ABORTED state in transfer service response; DFSP positions unaffected.
- **DRPP-GP-21 Payee Transfer Service Timeout for Merchant Payment**
  - **Objective:** Validate timeout handling for merchant payment transfer service.
  - **Expected Result:** Timeout error in transfer service response; DFSP positions unaffected.
- **DRPP-GP-22 Payee Transfer Service Processing Error for Merchant Payment**
  - **Objective:** Validate processing errors for merchant payment transfer service.
  - **Expected Result:** Processing error in transfer service response; DFSP positions unaffected.
- **DRPP-GP-23 Payee Transfer Service Sends ABORTED State for Merchant Payment**
  - **Objective:** Validate ABORTED state handling in merchant payment transfer service.
  - **Expected Result:** ABORTED state in transfer service response; DFSP positions unaffected.

#### **File: happy-path.json**
- **DRPP-GP-01 Send Money (Source Currency, Multiple FXPs)**
  - **Objective:** Validate successful transaction completion across interscheme combinations.
  - **Expected Result:** Successful transaction completion.
- **DRPP-GP-03 Merchant Payment (Target Currency, Multiple FXPs)**
  - **Objective:** Validate successful merchant transaction completion across interscheme combinations.
  - **Expected Result:** Successful merchant transaction completion.

#### **File: parties_test_cases.json**
- **DRPP-GP-04 Party Does Not Exist in Any Scheme**
  - **Objective:** Ensure correct party resolution and error handling.
  - **Expected Result:** Appropriate error: Party Not Found.
- **DRPP-GP-05 Party Exists in Multiple Schemes Under Different Currencies**
  - **Objective:** Ensure correct party resolution and currency handling.
  - **Expected Result:** Correct party resolution with configured currencies returned.
- **DRPP-GP-06 Party Moves from One DFSP to Another**
  - **Objective:** Ensure correct party resolution during transition.
  - **Expected Result:** Smooth transition; correct DFSP returned.
- **DRPP-GP-08 DFSP Throws Processing Error While Others Return Party Not Found**
  - **Objective:** Ensure correct party resolution and error handling.
  - **Expected Result:** Proper error handling; error returned to payer.

#### **File: scheme_tests.json**
- **DRPP-GP-12 COMESA Scheme Rule: Test Payer for Max Outgoing**
  - **Objective:** Ensure enforcement of COMESA scheme rules for outgoing amounts.
  - **Expected Result:** Transfer rejected with error code 4200; description: 'Payer limit error - Emulated scheme: invalid outgoing amount.'
- **DRPP-GP-11 COMESA Scheme Rule: Test Payee for Max Incoming**
  - **Objective:** Ensure enforcement of COMESA scheme rules for max incoming amounts.
  - **Expected Result:** Transfer rejected with error code 4200; description: 'Payee limit error - Emulated scheme: invalid incoming amount.'
- **COMESA Scheme Rule: Test for Max Payee Outgoing in Regional Scheme**
  - **Objective:** Ensure enforcement of COMESA rules for regional scheme.
  - **Expected Result:** Transfer rejected with error code 4200; description: 'Payer limit error - Regional scheme: amount limit exceeded.'

