# Test Cases Summary

### Summarized Test Cases:

#### **1. `fxquotes_quotes_test_cases.json`**
- **DRPP-GP-09: FXP Timeout in Currency Conversion**
  - **Objective:** Validate FXP timeout handling across interscheme combinations.
  - **Expected Result:** Transfer fails with a timeout error; logged, monitored, and the payer FSP is notified.

- **DRPP-GP-10: FXP Processing Errors in Currency Conversion**
  - **Objective:** Validate FXP processing error handling across interscheme combinations.
  - **Expected Result:** Transfer fails with a processing error; logged, monitored, and the payer FSP is notified.

- **DRPP-GP-13: Quoting Service Timeout**
  - **Objective:** Validate Quoting Service timeout handling for each scheme.
  - **Expected Result:** Transfer fails with a timeout error; logged, monitored, and the payer FSP is notified.

- **DRPP-GP-14: Quoting Service Processing Error**
  - **Objective:** Validate Quoting Service processing errors for each scheme.
  - **Expected Result:** Transfer fails with a processing error; logged, monitored, and the payer FSP is notified.

---

#### **2. `fxtransfers_transfers_test_cases.json`**
- **DRPP-GP-15: FXP Timeout in Transfer Process**
  - **Objective:** Validate FXP timeout handling across interscheme combinations.
  - **Expected Result:** Timeout error in FXP response without impacting DFSP positions.

- **DRPP-GP-16: FXP Processing Errors in Transfer Process**
  - **Objective:** Validate FXP processing error handling across interscheme combinations.
  - **Expected Result:** Processing error in FXP response without impacting DFSP positions.

- **DRPP-GP-17: FXP Sends ABORTED State in Transfer Process**
  - **Objective:** Validate FXP service ABORTED state response across interscheme combinations.
  - **Expected Result:** ABORTED state in FXP response without impacting DFSP positions.

- **DRPP-GP-18: Transfer Service Timeout**
  - **Objective:** Validate transfer service timeout handling across interscheme combinations.
  - **Expected Result:** Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-19: Transfer Service Processing Error**
  - **Objective:** Validate transfer service processing errors across interscheme combinations.
  - **Expected Result:** Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-20: Transfer Service Sends ABORTED State**
  - **Objective:** Validate Transfer service ABORTED state response across interscheme combinations.
  - **Expected Result:** ABORTED state in transfer service response without impacting DFSP positions.

- **DRPP-GP-21: Payee Transfer Service Timeout for Merchant Payment**
  - **Objective:** Validate Merchant Payment Transfer service timeout handling.
  - **Expected Result:** Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-22: Payee Transfer Service Processing Error for Merchant Payment**
  - **Objective:** Validate Merchant Payment Transfer service processing errors.
  - **Expected Result:** Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-23: Payee Transfer Service Sends ABORTED State for Merchant Payment**
  - **Objective:** Validate Merchant Payment Transfer service ABORTED state response.
  - **Expected Result:** ABORTED state in transfer service response without impacting DFSP positions.

---

#### **3. `happy-path.json`**
- **DRPP-GP-01: Send Money (Source Currency, Multiple FXPs)**
  - **Objective:** Validate successful transaction completion across interscheme combinations.
  - **Expected Result:** Successful transaction completion.

- **DRPP-GP-03: Merchant Payment (Target Currency, Multiple FXPs)**
  - **Objective:** Validate successful merchant transaction completion across interscheme combinations.
  - **Expected Result:** Successful merchant transaction completion.

---

#### **4. `parties_test_cases.json`**
- **DRPP-GP-04: Party Does Not Exist in Any Scheme**
  - **Objective:** Ensure correct party resolution and error handling.
  - **Expected Result:** Appropriate error: *Party Not Found*.

- **DRPP-GP-05: Party Exists in Multiple Schemes Under Different Currencies**
  - **Objective:** Ensure correct party resolution and currency handling.
  - **Expected Result:** Correct party resolution with currencies returned.

- **DRPP-GP-06: Party Moves Between DFSPs in a Single Scheme**
  - **Objective:** Ensure correct party resolution upon change.
  - **Expected Result:** Smooth transition and correct DFSP returned.

- **DRPP-GP-08: DFSP Has Processing Error While Others Return Party Not Found**
  - **Objective:** Ensure correct error handling between DFSPs.
  - **Expected Result:** Proper error returned to the payer.

---

#### **5. `scheme_tests.json`**
- **DRPP-GP-12: COMESA Scheme Rule: Test Payer for Max Outgoing**
  - **Objective:** Enforce COMESA scheme rules for outgoing amounts.
  - **Expected Result:** Transfer rejected with error code *4200*: 'Payer limit error - Emulated scheme: invalid outgoing amount'.

- **DRPP-GP-11: COMESA Scheme Rule: Test Payee for Max Incoming**
  - **Objective:** Enforce COMESA scheme rules for incoming limits.
  - **Expected Result:** Transfer rejected with error code *4200*: 'Payee limit error - Emulated scheme: invalid incoming amount'.

- **COMESA Scheme Rule: Test for Max Payee Outgoing in Regional Scheme**
  - **Objective:** Enforce COMESA scheme rules for regional outgoing limits.
  - **Expected Result:** Transfer rejected with error code *4200*: 'Payer limit error - Regional scheme: amount limit exceeded'.

