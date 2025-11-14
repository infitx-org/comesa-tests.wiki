# Test Cases Summary

Here is a summarized bullet-point list of the test cases:

### **FXQuotes Test Cases** _(file: fxquotes_quotes_test_cases.json)_:
- **DRPP-GP-09 FXP Timeout in Currency Conversion**  
  - **Objective**: Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result**: Transfer fails with a timeout error, logged and monitored, payer FSP notified.

- **DRPP-GP-10 FXP Processing Errors in Currency Conversion**  
  - **Objective**: Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result**: Transfer fails with processing error, logged and monitored, payer FSP notified.

- **DRPP-GP-13 Quoting Service Timeout**  
  - **Objective**: Validate quoting service timeout handling for each scheme.  
  - **Expected Result**: Transfer fails with a timeout error, logged and monitored, payer FSP notified.

- **DRPP-GP-14 Quoting Service Processing Error**  
  - **Objective**: Validate quoting service processing errors for each scheme.  
  - **Expected Result**: Transfer fails with a processing error, logged and monitored, payer FSP notified.

---

### **FXTransfers Test Cases** _(file: fxtransfers_transfers_test_cases.json)_:
- **DRPP-GP-15 FXP Timeout in Transfer Process**  
  - **Objective**: Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in FXP response without impacting DFSP positions.

- **DRPP-GP-16 FXP Processing Errors in Transfer Process**  
  - **Objective**: Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result**: Processing error in FXP response without impacting DFSP positions.

- **DRPP-GP-17 FXP Sends ABORTED State in Transfer Process**  
  - **Objective**: Validate FXP service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in FXP response without impacting DFSP positions.

- **DRPP-GP-18 Transfer Service Timeout**  
  - **Objective**: Validate transfer service timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-19 Transfer Service Processing Error**  
  - **Objective**: Validate transfer service processing errors across interscheme combinations.  
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-20 Transfer Service Sends ABORTED State**  
  - **Objective**: Validate transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

- **DRPP-GP-21 Payee Transfer Service Timeout for Merchant Payment**  
  - **Objective**: Validate merchant payment transfer service timeout handling across interscheme combinations.  
  - **Expected Result**: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-22 Payee Transfer Service Processing Error for Merchant Payment**  
  - **Objective**: Validate merchant payment transfer service processing errors across interscheme combinations.  
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-23 Payee Transfer Service Sends ABORTED State for Merchant Payment**  
  - **Objective**: Validate merchant payment transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

---

### **Happy Path Test Cases** _(file: happy-path.json)_:
- **DRPP-GP-01 Send Money (Source Currency, Multiple FXPs)**  
  - **Objective**: Validate successful transaction completion across interscheme combinations.  
  - **Expected Result**: Successful transaction completion.

- **DRPP-GP-03 Merchant Payment (Target Currency, Multiple FXPs)**  
  - **Objective**: Validate successful merchant transaction completion across interscheme combinations.  
  - **Expected Result**: Successful merchant transaction completion.

---

### **Parties Test Cases** _(file: parties_test_cases.json)_:
- **DRPP-GP-04 Party Does Not Exist in Any Scheme**  
  - **Objective**: Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Appropriate error: Party Not Found.

- **DRPP-GP-05 Party Exists in Multiple Schemes Under Different Currencies**  
  - **Objective**: Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Correct party resolution with configured currencies returned.

- **DRPP-GP-06 Party Moves from One DFSP to Another DFSP in a Single Scheme**  
  - **Objective**: Ensure correct party resolution across interscheme combinations.  
  - **Expected Result**: Smooth transition and correct DFSP returned.

- **DRPP-GP-08 DFSP with the Party Throws Processing Error While Others Return Party Not Found**  
  - **Objective**: Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result**: Proper error handling; error returned to Payer.

---

### **Scheme Test Cases** _(file: scheme_tests.json)_:
- **DRPP-GP-12 COMESA Scheme Rule: Test Payer for Max Outgoing**  
  - **Objective**: Ensure enforcement of COMESA scheme rules for outgoing amounts.  
  - **Expected Result**: Transfer rejected with error code `4200`, description: "Payer limit error - Emulated scheme: invalid outgoing amount."

- **DRPP-GP-11 COMESA Scheme Rule: Test Payee for Max Incoming**  
  - **Objective**: Ensure enforcement of COMESA scheme rules for incoming amounts.  
  - **Expected Result**: Transfer rejected with error code `4200`, description: "Payee limit error - Emulated scheme: invalid incoming amount."

- **COMESA Scheme Rule: Test for Max Payee Outgoing in Regional Scheme**  
  - **Objective**: Ensure enforcement of COMESA scheme rules for regional scheme.  
  - **Expected Result**: Transfer rejected with error code `4200`, description: "Payer limit error - Regional scheme: amount limit exceeded."

