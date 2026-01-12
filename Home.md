# Test Cases Summary

### Summary of Test Cases

#### **FXQuotes Quotes Test Cases**
- **DRPP-GP-09**: FXP timeout in currency conversion.  
  - Validate FXP timeout handling across interscheme combinations.  
  - Expected: Transfer fails with timeout error, logged and monitored, payer FSP notified.
- **DRPP-GP-10**: FXP processing errors in currency conversion.  
  - Validate FXP processing error handling across interscheme combinations.  
  - Expected: Transfer fails with processing error, logged and monitored, payer FSP notified.
- **DRPP-GP-13**: Quoting Service Timeout.  
  - Validate Quoting Service timeout handling per scheme.  
  - Expected: Transfer fails with timeout error, logged and monitored, payer FSP notified.
- **DRPP-GP-14**: Quoting Service Processing Error.  
  - Validate Quoting Service processing error handling per scheme.  
  - Expected: Transfer fails with processing error, logged and monitored, payer FSP notified.

---

#### **FXTransfers Transfers Test Cases**
- **DRPP-GP-15**: FXP timeout in transfer process.  
  - Validate FXP timeout handling across interscheme combinations.  
  - Expected: Timeout error in FXP response, DFSP positions unaffected.
- **DRPP-GP-16**: FXP processing errors in transfer process.  
  - Validate FXP processing error handling across interscheme combinations.  
  - Expected: Processing error in FXP response, DFSP positions unaffected.
- **DRPP-GP-17**: FXP sends ABORTED state in transfer process.  
  - Validate FXP service ABORTED state response across interscheme combinations.  
  - Expected: ABORTED state in FXP response, DFSP positions unaffected.
- **DRPP-GP-18**: Transfer Service Timeout.  
  - Validate transfer service timeout handling across interscheme combinations.  
  - Expected: Timeout error in service response, DFSP positions unaffected.
- **DRPP-GP-19**: Transfer Service Processing Error.  
  - Validate transfer service processing error handling across interscheme combinations.  
  - Expected: Processing error in service response, DFSP positions unaffected.
- **DRPP-GP-20**: Transfer Service sends ABORTED state.  
  - Validate transfer service ABORTED state response across interscheme combinations.  
  - Expected: ABORTED state in service response, DFSP positions unaffected.
- **DRPP-GP-21**: Payee Transfer Service Timeout for Merchant Payment.  
  - Validate Merchant Payment Transfer service timeout handling across interscheme combinations.  
  - Expected: Timeout error in service response, DFSP positions unaffected.
- **DRPP-GP-22**: Payee Transfer Service Processing Error for Merchant Payment.  
  - Validate Merchant Payment Transfer service processing error handling across interscheme combinations.  
  - Expected: Processing error in service response, DFSP positions unaffected.
- **DRPP-GP-23**: Payee Transfer Service sends ABORTED state for Merchant Payment.  
  - Validate Merchant Payment Transfer service ABORTED state response across interscheme combinations.  
  - Expected: ABORTED state in service response, DFSP positions unaffected.

---

#### **Happy Path Test Cases**
- **DRPP-GP-01**: Send Money (Source Currency, Multiple FXPs).  
  - Validate successful transaction completion across interscheme combinations.  
  - Expected: Successful transaction completion.
- **DRPP-GP-03**: Merchant Payment (Target Currency, Multiple FXPs).  
  - Validate successful merchant transaction completion across interscheme combinations.  
  - Expected: Successful merchant transaction completion.

---

#### **Parties Test Cases**
- **DRPP-GP-04**: Party does not exist in any scheme.  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - Expected: Appropriate error: Party Not Found.
- **DRPP-GP-05**: Party exists in multiple schemes under different currencies.  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - Expected: Correct party resolution with configured currencies returned.
- **DRPP-GP-06**: Party moves from one DFSP to another DFSP in a single scheme.  
  - Ensure correct party resolution across interscheme combinations.  
  - Expected: Smooth transition and correct DFSP returned.
- **DRPP-GP-08**: DFSP holding the Party throws processing error while others return Party Not Found error.  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - Expected: Proper error handling; error returned to payer.

---

#### **Scheme Tests**
- **DRPP-GP-12**: COMESA Scheme Rule - Test Payer for Max outgoing.  
  - Ensure enforcement of COMESA scheme rules for outgoing amounts.  
  - Expected: Transfer rejected with error code 4200, description: "Payer limit error - Emulated scheme: invalid outgoing amount".
- **DRPP-GP-11**: COMESA Scheme Rule - Test Payee for Max incoming.  
  - Ensure enforcement of COMESA scheme rules for incoming amounts.  
  - Expected: Transfer rejected with error code 4200, description: "Payee limit error - Emulated scheme: invalid incoming amount".
- **COMESA Scheme Rule - Max Payee Outgoing in Region Scheme**.  
  - Ensure enforcement of COMESA scheme rules for regional schemes.  
  - Expected: Transfer rejected with error code 4200, description: "Payer limit error - Regional scheme: amount limit exceeded."

