# Test Cases Summary

### Summary of Test Cases:

#### **FX Quotes Test Cases (File: fxquotes_quotes_test_cases.json)**
- **DRPP-GP-09 (FXP Timeout in Currency Conversion)**
  - Validate FXP timeout handling across interscheme combinations.
  - Expected Result: Transfer fails with a timeout error, error is logged, monitored, and the payer FSP is notified.
- **DRPP-GP-10 (FXP Processing Errors in Currency Conversion)**
  - Validate FXP processing error handling across interscheme combinations.
  - Expected Result: Transfer fails with a processing error, error is logged, monitored, and the payer FSP is notified.
- **DRPP-GP-13 (Quoting Service Timeout)**
  - Validate Quoting Service timeout handling for each scheme.
  - Expected Result: Transfer fails with a timeout error, error is logged, monitored, and the payer FSP is notified.
- **DRPP-GP-14 (Quoting Service Processing Error)**
  - Validate Quoting Service processing errors for each scheme.
  - Expected Result: Transfer fails with a processing error, error is logged, monitored, and the payer FSP is notified.

#### **FX Transfers Test Cases (File: fxtransfers_transfers_test_cases.json)**
- **DRPP-GP-15 (FXP Timeout in Transfer Process)**
  - Validate FXP timeout handling across interscheme combinations.
  - Expected Result: Timeout error in FXP response without impacting DFSP positions.
- **DRPP-GP-16 (FXP Processing Errors in Transfer Process)**
  - Validate FXP processing error handling across interscheme combinations.
  - Expected Result: Processing error in FXP response without impacting DFSP positions.
- **DRPP-GP-17 (FXP Sends ABORTED State in Transfer Process)**
  - Validate FXP service ABORTED state response across interscheme combinations.
  - Expected Result: ABORTED state in FXP response without impacting DFSP positions.
- **DRPP-GP-18 (Transfer Service Timeout)**
  - Validate transfer service timeout handling across interscheme combinations.
  - Expected Result: Timeout error in transfer service response without impacting DFSP positions.
- **DRPP-GP-19 (Transfer Service Processing Error)**
  - Validate transfer service processing errors across interscheme combinations.
  - Expected Result: Processing error in transfer service response without impacting DFSP positions.
- **DRPP-GP-20 (Transfer Service Sends ABORTED State)**
  - Validate transfer service ABORTED state response across interscheme combinations.
  - Expected Result: ABORTED state in transfer service response without impacting DFSP positions.
- **DRPP-GP-21 (Payee Transfer Service Timeout for Merchant Payment)**
  - Validate Merchant Payment transfer service timeout handling across interscheme combinations.
  - Expected Result: Timeout error in transfer service response without impacting DFSP positions.
- **DRPP-GP-22 (Payee Transfer Service Processing Error for Merchant Payment)**
  - Validate Merchant Payment transfer service processing errors across interscheme combinations.
  - Expected Result: Processing error in transfer service response without impacting DFSP positions.
- **DRPP-GP-23 (Payee Transfer Service Sends ABORTED State for Merchant Payment)**
  - Validate Merchant Payment transfer service ABORTED state response across interscheme combinations.
  - Expected Result: ABORTED state in transfer service response without impacting DFSP positions.

#### **Happy Path Test Cases (File: happy-path.json)**
- **DRPP-GP-01 (Send Money - Source Currency, Multiple FXPs)**
  - Validate successful transaction completion across interscheme combinations.
  - Expected Result: Successful transaction completion.
- **DRPP-GP-03 (Merchant Payment - Target Currency, Multiple FXPs)**
  - Validate successful merchant transaction completion across interscheme combinations.
  - Expected Result: Successful merchant transaction completion.

#### **Parties Test Cases (File: parties_test_cases.json)**
- **DRPP-GP-04 (Party Does Not Exist in Any Scheme)**
  - Ensure correct party resolution and error handling across interscheme combinations.
  - Expected Result: Appropriate error: "Party Not Found."
- **DRPP-GP-05 (Party Exists in Multiple Schemes with Different Currencies)**
  - Ensure correct party resolution and error handling across interscheme combinations.
  - Expected Result: Correct party resolution with configured currencies returned.
- **DRPP-GP-06 (Party Moves from One DFSP to Another in a Single Scheme)**
  - Ensure correct party resolution across interscheme combinations.
  - Expected Result: Smooth transition and correct DFSP returned.
- **DRPP-GP-08 (Processing Error by DFSP with Party, Others Return 'Party Not Found')**
  - Ensure correct party resolution and error handling across interscheme combinations.
  - Expected Result: Proper error handling and error returned to payer.

#### **Scheme Tests (File: scheme_tests.json)**
- **DRPP-GP-11 (COMESA Scheme Rule - Test Payee Max Incoming)**
  - Ensure enforcement of COMESA scheme rules for max incoming amounts.
  - Expected Result: Transfer rejected with error code 4200 and description: "Payee limit error - Emulated scheme: invalid incoming amount."
- **DRPP-GP-12 (COMESA Scheme Rule - Test Payer Max Outgoing)**
  - Ensure enforcement of COMESA scheme rules for max outgoing amounts.
  - Expected Result: Transfer rejected with error code 4200 and description: "Payer limit error - Emulated scheme: invalid outgoing amount."
- **COMESA Scheme Rule (Test for Max Payee Outgoing in Regional Scheme)**
  - Ensure enforcement of COMESA scheme rules for regional schemes.
  - Expected Result: Transfer rejected with error code 4200 and description: "Payer limit error - Regional scheme: amount limit exceeded."

