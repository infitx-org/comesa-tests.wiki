# Test Cases Summary

### Summarized Test Cases

#### FX Quotes Test Cases (`fxquotes_quotes_test_cases.json`)
- **DRPP-GP-09**: Validate FXP timeout handling across interscheme combinations.
  - **Expected Result**: Transfer fails with timeout error; logged, monitored, and payer FSP notified of failure.

- **DRPP-GP-10**: Validate FXP processing error handling across interscheme combinations.
  - **Expected Result**: Transfer fails with processing error; logged, monitored, and payer FSP notified of failure.

- **DRPP-GP-13**: Validate quoting service timeout handling for each scheme.
  - **Expected Result**: Transfer fails with timeout error; logged, monitored, and payer FSP notified of failure.

- **DRPP-GP-14**: Validate quoting service processing errors for each scheme.
  - **Expected Result**: Transfer fails with processing error; logged, monitored, and payer FSP notified of failure.

#### FX Transfers Test Cases (`fxtransfers_transfers_test_cases.json`)
- **DRPP-GP-15**: Validate FXP timeout handling in transfer process.
  - **Expected Result**: Timeout error in FXP response without impacting DFSP positions.

- **DRPP-GP-16**: Validate FXP processing error handling in transfer process.
  - **Expected Result**: Processing error in FXP response without impacting DFSP positions.

- **DRPP-GP-17**: Validate FXP service ABORTED state response in transfer process.
  - **Expected Result**: ABORTED state in FXP response without impacting DFSP positions.

- **DRPP-GP-18**: Validate transfer service timeout handling across interscheme combinations.
  - **Expected Result**: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-19**: Validate transfer service processing errors across interscheme combinations.
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-20**: Validate transfer service ABORTED state response across interscheme combinations.
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

- **DRPP-GP-21**: Validate merchant payment transfer service timeout handling.
  - **Expected Result**: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-22**: Validate merchant payment transfer service processing errors.
  - **Expected Result**: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-23**: Validate merchant payment transfer service ABORTED state response.
  - **Expected Result**: ABORTED state in transfer service response without impacting DFSP positions.

#### Happy Path Test Cases (`happy-path.json`)
- **DRPP-GP-01**: Validate successful transaction completion across interscheme combinations.
  - **Expected Result**: Successful transaction completion.

- **DRPP-GP-03**: Validate successful merchant transaction completion across interscheme combinations.
  - **Expected Result**: Successful merchant transaction completion.

#### Parties Test Cases (`parties_test_cases.json`)
- **DRPP-GP-04**: Ensure correct party resolution and error handling when party does not exist in any scheme.
  - **Expected Result**: Appropriate error: Party Not Found.

- **DRPP-GP-05**: Ensure correct party resolution when a party exists in multiple schemes under different currencies.
  - **Expected Result**: Correct party resolution with configured currencies returned.

- **DRPP-GP-06**: Ensure correct party resolution when a party moves between DFSPs within a single scheme.
  - **Expected Result**: Smooth transition and correct DFSP returned.

- **DRPP-GP-08**: Handle errors when one DFSP throws a processing error and others return Party Not Found.
  - **Expected Result**: Proper error handling; error returned to payer.

#### Scheme Test Cases (`scheme_tests.json`)
- **DRPP-GP-12**: Enforce COMESA scheme rules for payer max outgoing amounts.
  - **Expected Result**: Transfer rejected with error code 4200 and description: 'Payer limit error - Emulated scheme: invalid outgoing amount'.

- **DRPP-GP-11**: Enforce COMESA scheme rules for payee max incoming amounts.
  - **Expected Result**: Transfer rejected with error code 4200 and description: 'Payee limit error - Emulated scheme: invalid incoming amount'.

- **COMESA Scheme Rule - Test for max payee outgoing**: Enforce regional COMESA scheme rules for payee outgoing amounts.
  - **Expected Result**: Transfer rejected with error code 4200 and description: 'Payer limit error - Regional scheme: amount limit exceeded'.

