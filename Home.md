# Test Cases Summary

Here is a summarized list of the test cases:

**FXQuotes - Currency Conversion Errors**
- **DRPP-GP-09**: Validate FXP timeout handling in currency conversion.
  - **Expected**: Transfer fails with a timeout error, logged, monitored, and notified to payer FSP.
- **DRPP-GP-10**: Validate FXP processing error handling in currency conversion.
  - **Expected**: Transfer fails with a processing error, logged, monitored, and notified to payer FSP.
- **DRPP-GP-13**: Validate Quoting Service timeout handling.
  - **Expected**: Transfer fails with a timeout error, logged, monitored, and notified to payer FSP.
- **DRPP-GP-14**: Validate Quoting Service processing errors.
  - **Expected**: Transfer fails with a processing error, logged, monitored, and notified to payer FSP.

---

**FXTransfers - Transfer Process Errors**
- **DRPP-GP-15**: Validate FXP timeout handling in the transfer process.
  - **Expected**: Timeout error in FXP response without impacting DFSP positions.
- **DRPP-GP-16**: Validate FXP processing error handling in the transfer process.
  - **Expected**: Processing error in FXP response without impacting DFSP positions.
- **DRPP-GP-17**: Validate FXP "ABORTED" state response in the transfer process.
  - **Expected**: ABORTED state in FXP response without affecting DFSP positions.
- **DRPP-GP-18**: Validate transfer service timeout handling.
  - **Expected**: Timeout error in transfer service response, no impact on DFSP positions.
- **DRPP-GP-19**: Validate transfer service processing errors.
  - **Expected**: Processing error in transfer service response, no impact on DFSP positions.
- **DRPP-GP-20**: Validate transfer service "ABORTED" state response.
  - **Expected**: ABORTED state in transfer service response, no impact on DFSP positions.
- **DRPP-GP-21**: Validate Payee Transfer Service timeout for merchant payments.
  - **Expected**: Timeout error in transfer service response, no impact on DFSP positions.
- **DRPP-GP-22**: Validate Payee Transfer Service processing errors for merchant payments.
  - **Expected**: Processing error in transfer service response, no impact on DFSP positions.
- **DRPP-GP-23**: Validate Payee Transfer Service "ABORTED" state for merchant payments.
  - **Expected**: ABORTED state in transfer service response, no impact on DFSP positions.

---

**Happy Path - Successful Transactions**
- **DRPP-GP-01**: Validate successful transaction completion for Source Currency across multiple FXPs.
  - **Expected**: Successful transaction completion.
- **DRPP-GP-03**: Validate successful merchant transaction completion for Target Currency across multiple FXPs.
  - **Expected**: Successful merchant transaction completion.

---

**Parties - Correct Resolution & Error Handling**
- **DRPP-GP-04**: Ensure handling of non-existent party across schemes.
  - **Expected**: "Party Not Found" error returned.
- **DRPP-GP-05**: Ensure resolution for parties in multiple schemes and currencies.
  - **Expected**: Correct resolution with configured currencies returned.
- **DRPP-GP-06**: Handle party transition (one DFSP to another within a single scheme).
  - **Expected**: Smooth transition, correct DFSP returned.
- **DRPP-GP-08**: Handle processing error from one DFSP and "Party Not Found" error from others.
  - **Expected**: Proper error returned to payer.

---

**Scheme Rules - COMESA Enforcement**
- **DRPP-GP-11**: Test Payee for maximum incoming under COMESA scheme.
  - **Expected**: Transfer rejected with error code 4200 and "Payee limit error - invalid incoming amount."
- **DRPP-GP-12**: Test Payer for maximum outgoing under COMESA scheme.
  - **Expected**: Transfer rejected with error code 4200 and "Payer limit error - invalid outgoing amount."
- **COMESA Scheme Rule - Payee Outgoing (Regional)**:
  - **Objective**: Enforce max payee outgoing in regional schemes.
  - **Expected**: Transfer rejected with error code 4200 and "Payer limit error - Regional scheme: amount limit exceeded."

