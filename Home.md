# Test Cases Summary

Here is a summarized version of the test cases in bullet-point format:

### **FX Quotes - Currency Conversion**
- **DRPP-GP-09**: Validate FXP timeout handling:
  - Expected: Transfer fails with timeout error; error logged and payer FSP notified.
- **DRPP-GP-10**: Validate FXP processing errors:
  - Expected: Transfer fails with processing error; error logged and payer FSP notified.
- **DRPP-GP-13**: Validate Quoting Service timeout:
  - Expected: Transfer fails with timeout error; error logged and payer FSP notified.
- **DRPP-GP-14**: Validate Quoting Service processing errors:
  - Expected: Transfer fails with processing error; error logged and payer FSP notified.

---

### **FX Transfers - Transfer Process**
- **DRPP-GP-15**: Validate FXP timeout handling:
  - Expected: Timeout error without impacting DFSP positions.
- **DRPP-GP-16**: Validate FXP processing errors:
  - Expected: Processing error without impacting DFSP positions.
- **DRPP-GP-17**: Validate FXP ABORTED response:
  - Expected: ABORTED state without impacting DFSP positions.
- **DRPP-GP-18**: Validate Transfer Service timeout:
  - Expected: Timeout error without impacting DFSP positions.
- **DRPP-GP-19**: Validate Transfer Service processing errors:
  - Expected: Processing error without impacting DFSP positions.
- **DRPP-GP-20**: Validate Transfer Service ABORTED response:
  - Expected: ABORTED state without impacting DFSP positions.
- **DRPP-GP-21**: Payee Transfer Service timeout for Merchant Payment:
  - Expected: Timeout error without impacting DFSP positions.
- **DRPP-GP-22**: Payee Transfer Service processing errors for Merchant Payment:
  - Expected: Processing error without impacting DFSP positions.
- **DRPP-GP-23**: Payee Transfer Service ABORTED state for Merchant Payment:
  - Expected: ABORTED state without impacting DFSP positions.

---

### **Happy Path**
- **DRPP-GP-01**: Validate successful "Send Money" transaction:
  - Expected: Successful transaction with multiple FXPs.
- **DRPP-GP-03**: Validate successful Merchant Payment transaction:
  - Expected: Successful merchant transaction with multiple FXPs.

---

### **Parties**
- **DRPP-GP-04**: Party does not exist in any scheme:
  - Expected: Error returned - "Party Not Found."
- **DRPP-GP-05**: Party exists in multiple schemes with different currencies:
  - Expected: Correct party resolution with returned configured currencies.
- **DRPP-GP-06**: Party moves from one DFSP to another:
  - Expected: Smooth transition, correct DFSP returned.
- **DRPP-GP-08**: Party resolution with processing errors:
  - Expected: Appropriate error handling, error returned to Payer.

---

### **COMESA Scheme Rules**
- **DRPP-GP-12**: Test Payer for max outgoing amounts:
  - Expected: Transfer rejected with error code 4200, description: "Payer limit error - invalid outgoing amount."
- **DRPP-GP-11**: Test Payee for max incoming amounts:
  - Expected: Transfer rejected with error code 4200, description: "Payee limit error - invalid incoming amount."
- **COMESA Rule**: Test max Payee outgoing in regional scheme:
  - Expected: Transfer rejected with error code 4200, description: "Payer limit error - amount limit exceeded."

--- 

This summary organizes the test scenarios by functionality and expected outcomes for a clearer understanding.

