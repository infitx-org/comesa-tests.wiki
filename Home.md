# Test Cases Summary

### Summarized Test Cases:

#### **FX Quotes (Currency Conversion)**  
- **DRPP-GP-09 FXP Timeout in Currency Conversion**
  - **Objective**: Validate FXP timeout handling across interscheme combinations.
  - **Expected Result**: Transfer fails with timeout error. Error is logged, monitored, and payer FSP is notified.

- **DRPP-GP-10 FXP Processing Errors in Currency Conversion**
  - **Objective**: Validate FXP processing error handling across interscheme combinations.
  - **Expected Result**: Transfer fails with processing error. Error is logged, monitored, and payer FSP is notified.

- **DRPP-GP-13 Quoting Service Timeout**
  - **Objective**: Validate Quoting Service timeout handling for each scheme.
  - **Expected Result**: Transfer fails with timeout error. Error is logged, monitored, and payer FSP is notified.

- **DRPP-GP-14 Quoting Service Processing Error**
  - **Objective**: Validate Quoting Service processing error handling for each scheme.
  - **Expected Result**: Transfer fails with processing error. Error is logged, monitored, and payer FSP is notified.

---

#### **FX Transfers (Transfer Process)**  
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
  - **Objective**: Validate transfer service processing error handling across interscheme combinations.
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-20 Transfer Service Sends ABORTED State**
  - **Objective**: Validate transfer service ABORTED state response across interscheme combinations.
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

- **DRPP-GP-21 Payee Transfer Service Timeout for Merchant Payment**
  - **Objective**: Validate Merchant Payment Transfer service timeout handling across interscheme combinations.
  - **Expected Result**: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-22 Payee Transfer Service Processing Error for Merchant Payment**
  - **Objective**: Validate Merchant Payment Transfer service processing error handling across interscheme combinations.
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-23 Payee Transfer Service Sends ABORTED State for Merchant Payment**
  - **Objective**: Validate Merchant Payment Transfer service ABORTED state response across interscheme combinations.
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

---

#### **Happy Path (Successful Transactions)**  
- **DRPP-GP-01 Send Money (Source Currency, Multiple FXPs)**
  - **Objective**: Validate successful transaction completion across interscheme combinations.
  - **Expected Result**: Successful transaction completion.

- **DRPP-GP-03 Merchant Payment (Target Currency, Multiple FXPs)**
  - **Objective**: Validate successful merchant transaction completion across interscheme combinations.
  - **Expected Result**: Successful merchant transaction completion.

---

#### **Parties (Party Resolution)**  
- **DRPP-GP-04 Party Does Not Exist in Any Scheme**
  - **Objective**: Ensure correct party resolution and error handling across interscheme combinations.
  - **Expected Result**: Error: “Party Not Found.”

- **DRPP-GP-05 Party Exists in Multiple Schemes under Different Currencies**
  - **Objective**: Ensure correct party resolution and error handling across interscheme combinations.
  - **Expected Result**: Correct party resolution, configured currencies are returned.

- **DRPP-GP-06 Party Moves from One DFSP to Another within a Single Scheme**
  - **Objective**: Ensure correct party resolution across interscheme combinations.
  - **Expected Result**: Smooth transition, correct DFSP is returned.

- **DRPP-GP-08 DFSP Hosting Party Throws a Processing Error While Others Return “Party Not Found”**
  - **Objective**: Ensure proper party resolution and error handling.
  - **Expected Result**: Proper error handling; error returned to payer.

---

#### **Scheme Tests (COMESA Rules)**  
- **DRPP-GP-12 COMESA Scheme Rule: Test Payer for Max Outgoing**
  - **Objective**: Validate enforcement of COMESA scheme rules for max outgoing amounts.
  - **Expected Result**: Transfer rejected with error code 4200, description: "Payer limit error - Emulated scheme: invalid outgoing amount."

- **DRPP-GP-11 COMESA Scheme Rule: Test Payee for Max Incoming**
  - **Objective**: Validate enforcement of COMESA scheme rules for max incoming amounts.
  - **Expected Result**: Transfer rejected with error code 4200, description: "Payee limit error - Emulated scheme: invalid incoming amount."

- **COMESA Scheme Rule: Test for Max Payee Outgoing in Regional Scheme**
  - **Objective**: Validate enforcement of COMESA rules for max payee outgoing amounts in regional schemes.
  - **Expected Result**: Transfer rejected with error code 4200, description: "Payer limit error - Regional scheme: amount limit exceeded."

