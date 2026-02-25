# Test Cases Summary

Here is a summarized list of the test cases provided:

### FX Quotes Test Cases
- **DRPP-GP-09 FXP timeout in currency conversion**
  - Validate handling of FXP timeout across schemes.
  - **Expected**: Transfer fails with timeout error; error logged, monitored, and payer FSP notified.
- **DRPP-GP-10 FXP processing errors in currency conversion**
  - Validate handling of FXP processing errors across schemes.
  - **Expected**: Transfer fails with processing error; error logged, monitored, and payer FSP notified.
- **DRPP-GP-13 Quoting Service Timeout**
  - Validate handling of Quoting Service timeout per scheme.
  - **Expected**: Transfer fails with timeout error; error logged, monitored, and payer FSP notified.
- **DRPP-GP-14 Quoting Service Processing Error**
  - Validate handling of Quoting Service processing errors per scheme.
  - **Expected**: Transfer fails with processing error; error logged, monitored, and payer FSP notified.

---

### FX Transfers Self-Heal Test Cases
- **DRPP-GP-28 Self-Heal Fx Transfer Flow PAYER in RESERVED FORWARDED - ABORTED ERROR (in FXP scheme)**
  - Validate self-healing and successful transaction completion across schemes.
  - **Expected**: Self-heal and successful completion of stuck transaction.
- **DRPP-GP-25 Self-Heal PAYER in RESERVED FORWARDED - ABORTED ERROR (Payee scheme)**
  - Validate error callback handling for stuck transaction.
  - **Expected**: Successful error callback with correct code and transfer state.
- **DRPP-GP-24 Self-Heal PAYER in RESERVED FORWARDED - COMMITTED State (Payee scheme)**
  - Validate self-healing and transaction completion.
  - **Expected**: Successful transaction completion.
- **DRPP-GP-26 Self-Heal PAYER stuck in RESERVED FORWARDED COMMITTED in Payee + Regional Scheme**
  - Validate self-healing and transaction completion.
  - **Expected**: Successful transaction completion.
- **DRPP-GP-27 Self-Heal PAYER stuck in RESERVED FORWARDED - ABORTED_ERROR (Payee + Regional Scheme)**
  - Validate error callback handling for stuck transaction.
  - **Expected**: Successful error callback with correct code and transfer state.
- **DRPP-GP-29 Self-Heal PAYER stuck in RESERVED FORWARDED - Regional Scheme Unaware**
  - Validate abort handling for lost transfer (due to upstream kafka data loss).
  - **Expected**: Abort the transfer and move to ABORTED finalized state.

---

### FX Transfers Test Cases
- **DRPP-GP-15 FXP Timeout in Transfer Process**
  - Validate handling of FXP timeout across schemes.
  - **Expected**: Timeout error in FXP response; DFSP positions unaffected.
- **DRPP-GP-16 FXP Processing Errors in Transfer Process**
  - Validate FXP processing error response handling across schemes.
  - **Expected**: Processing error in FXP response; DFSP positions unaffected.
- **DRPP-GP-17 FXP Sends ABORTED State in Transfer Process**
  - Validate FXP service response for ABORTED state across schemes.
  - **Expected**: ABORTED state; DFSP positions unaffected.
- **DRPP-GP-18 Transfer Service Timeout**
  - Validate handling of transfer service timeout.
  - **Expected**: Transfer fails with timeout error; DFSP positions unaffected.
- **DRPP-GP-19 Transfer Service Processing Error**
  - Validate handling of transfer service processing errors.
  - **Expected**: Transfer fails with processing error; DFSP positions unaffected.
- **DRPP-GP-20 Transfer Service Sends ABORTED State**
  - Validate handling of Transfer service ABORTED state response.
  - **Expected**: ABORTED state; DFSP positions unaffected.
- **DRPP-GP-21 Payee Transfer Service Timeout (Merchant Payment)**
  - Validate handling of Merchant Payment timeout errors.
  - **Expected**: Timeout error; DFSP positions unaffected.
- **DRPP-GP-22 Payee Transfer Service Processing Error (Merchant Payment)**
  - Validate Merchant Payment processing error handling.
  - **Expected**: Processing error; DFSP positions unaffected.
- **DRPP-GP-23 Payee Transfer Service Sends ABORTED State (Merchant Payment)**
  - Validate Merchant Payment ABORTED state response.
  - **Expected**: ABORTED state; DFSP positions unaffected.

---

### Happy Path Test Cases
- **DRPP-GP-01 Send Money (Source Currency, Multiple FXPs)**
  - Validate successful transaction completion across schemes.
  - **Expected**: Successful transaction completion.
- **DRPP-GP-03 Merchant Payment (Target Currency, Multiple FXPs)**
  - Validate successful Merchant Payment transaction across schemes.
  - **Expected**: Successful merchant transaction completion.

---

### Parties Test Cases
- **DRPP-GP-04 Party Does Not Exist in Any Scheme**
  - Ensure correct party resolution and error handling.
  - **Expected**: Error returned: "Party Not Found."
- **DRPP-GP-05 Party Exists in Multiple Schemes Under Different Currencies**
  - Ensure correct party resolution across schemes.
  - **Expected**: Return configured currencies properly.
- **DRPP-GP-06 Party Moves Between DFSPs in a Single Scheme**
  - Ensure smooth party transition.
  - **Expected**: Correct DFSP returned.
- **DRPP-GP-08 DFSP Throws Processing Error and Others Return Party Not Found**
  - Ensure correct party resolution and error handling.
  - **Expected**: Proper error handling; error returned to payer.

---

### Scheme Tests Cases
- **DRPP-GP-12 - COMESA Scheme Rule: Payer Max Outgoing**
  - Ensure enforcement of COMESA scheme rules for payer limits.
  - **Expected**: Transfer rejected with error code 4200: 'Payer limit error - invalid outgoing amount.'
- **DRPP-GP-11 - COMESA Scheme Rule: Payee Max Incoming**
  - Ensure enforcement of COMESA rules for payee limits.
  - **Expected**: Transfer rejected with error code 4200: 'Payee limit error - invalid incoming amount.'
- **COMESA Scheme Rule: Max Payee Outgoing in Regional Scheme**
  - Ensure enforcement of regional COMESA scheme rules.
  - **Expected**: Transfer rejected with error code 4200: 'Payer limit error - amount limit exceeded.'

Let me know if further details are needed!

