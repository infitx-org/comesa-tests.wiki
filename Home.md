# Test Cases Summary

### Summary of Test Cases

#### fxquotes_quotes_test_cases.json
- **DRPP-GP-09**: FXP timeout in currency conversion
  - Objective: Validate FXP timeout handling across interscheme combinations.
  - Expected Result: Transfer fails with a timeout error. Error to be logged, monitored, and payer FSP notified.

- **DRPP-GP-10**: FXP processing errors in currency conversion
  - Objective: Validate FXP processing error handling across interscheme combinations.
  - Expected Result: Transfer fails with a processing error. Error to be logged, monitored, and payer FSP notified.

- **DRPP-GP-13**: Quoting Service Timeout
  - Objective: Validate Quoting Service timeout handling for each scheme.
  - Expected Result: Transfer fails with a timeout error. Error to be logged, monitored, and payer FSP notified.

- **DRPP-GP-14**: Quoting Service Processing Error
  - Objective: Validate Quoting Service processing errors for each scheme.
  - Expected Result: Transfer fails with a processing error. Error to be logged, monitored, and payer FSP notified.

#### fxtransfers_transfers_test_cases.json
- **DRPP-GP-15**: FXP timeout in transfer process
  - Objective: Validate FXP timeout handling across interscheme combinations.
  - Expected Result: Timeout error in FXP response without affecting DFSP positions.

- **DRPP-GP-16**: FXP processing errors in transfer process
  - Objective: Validate FXP processing error handling across interscheme combinations.
  - Expected Result: Processing error in FXP response without affecting DFSP positions.

- **DRPP-GP-17**: FXP sends ABORTED state in transfer process
  - Objective: Validate FXP service ABORTED state response across interscheme combinations.
  - Expected Result: ABORTED state in FXP response without affecting DFSP positions.

- **DRPP-GP-18**: Transfer Service Timeout
  - Objective: Validate transfer service timeout handling across interscheme combinations.
  - Expected Result: Timeout error in transfer service without affecting DFSP positions.

- **DRPP-GP-19**: Transfer Service Processing Error
  - Objective: Validate transfer service processing errors across interscheme combinations.
  - Expected Result: Processing error in transfer service without affecting DFSP positions.

- **DRPP-GP-20**: Transfer Service sends ABORTED state
  - Objective: Validate transfer service ABORTED state response across interscheme combinations.
  - Expected Result: ABORTED state in transfer service without affecting DFSP positions.

- **DRPP-GP-21**: Payee Transfer Service Timeout for Merchant Payment
  - Objective: Validate Merchant Payment Transfer service timeout handling across schemes.
  - Expected Result: Timeout error in transfer service without affecting DFSP positions.

- **DRPP-GP-22**: Payee Transfer Service Processing Error for Merchant Payment
  - Objective: Validate Merchant Payment Transfer service processing errors across schemes.
  - Expected Result: Processing error in transfer service without affecting DFSP positions.

- **DRPP-GP-23**: Payee Transfer Service sends ABORTED state for Merchant Payment
  - Objective: Validate Merchant Payment Transfer service ABORTED state response across schemes.
  - Expected Result: ABORTED state in transfer service without affecting DFSP positions.

#### happy-path.json
- **DRPP-GP-01**: Send Money (Source Currency, Multiple FXPs)
  - Objective: Validate successful transaction completion across interscheme combinations.
  - Expected Result: Successful transaction completion.

- **DRPP-GP-03**: Merchant Payment (Target Currency, Multiple FXPs)
  - Objective: Validate successful merchant transaction completion across interscheme combinations.
  - Expected Result: Successful merchant transaction completion.

#### parties_test_cases.json
- **DRPP-GP-04**: Party does not exist in any scheme
  - Objective: Ensure proper party resolution and error handling across schemes.
  - Expected Result: Appropriate error: "Party Not Found."

- **DRPP-GP-05**: Party exists in multiple schemes with different currencies
  - Objective: Ensure proper party resolution and handling across schemes.
  - Expected Result: Correct party resolution with configured currencies returned.

- **DRPP-GP-06**: Party moves from one DFSP to another in a single scheme
  - Objective: Ensure smooth transition and proper resolution across schemes.
  - Expected Result: Smooth transition and correct DFSP returned.

- **DRPP-GP-08**: DFSP for Party throws processing error while others return "Party Not Found"
  - Objective: Ensure proper error handling across schemes.
  - Expected Result: Proper error handling with error returned to the payer.

#### scheme_tests.json
- **DRPP-GP-11**: COMESA Scheme Rule - Test Payee for Max Incoming
  - Objective: Enforce COMESA scheme rules for maximum incoming amounts.
  - Expected Result: Transfer rejected with error code "4200" and description: "Payee limit error - Emulated scheme: invalid incoming amount."

- **DRPP-GP-12**: COMESA Scheme Rule - Test Payer for Max Outgoing
  - Objective: Enforce COMESA scheme rules for maximum outgoing amounts.
  - Expected Result: Transfer rejected with error code "4200" and description: "Payer limit error - Emulated scheme: invalid outgoing amount."

- **COMESA Scheme Rule**: Max Payee Outgoing in regional scheme
  - Objective: Enforce COMESA scheme rules for regional scheme.
  - Expected Result: Transfer rejected with error code "4200" and description: "Payer limit error - Regional scheme: amount limit exceeded."

