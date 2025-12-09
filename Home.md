# Test Cases Summary

Here’s a summarized version of the test cases provided:

### **FXP Handling Test Cases**
- **DRPP-GP-09**: FXP timeout in currency conversion  
  - Validate FXP timeout handling across interscheme combinations.  
  - Expected Result: Transfer fails with a timeout error, logged/monitored, payer FSP notified.

- **DRPP-GP-10**: FXP processing errors in currency conversion  
  - Validate FXP processing error handling across interscheme combinations.  
  - Expected Result: Transfer fails with a processing error, logged/monitored, payer FSP notified.

### **Quoting Service Test Cases**
- **DRPP-GP-13**: Quoting Service timeout  
  - Validate Quoting Service timeout handling per scheme.  
  - Expected Result: Transfer fails with a timeout error, logged/monitored, payer FSP notified.

- **DRPP-GP-14**: Quoting Service processing error  
  - Validate Quoting Service processing errors per scheme.  
  - Expected Result: Transfer fails with a processing error, logged/monitored, payer FSP notified.

### **FXP Transfer Test Cases**
- **DRPP-GP-15**: FXP timeout in transfer process  
  - Validate timeout handling across interscheme combinations.  
  - Expected Result: Timeout error without impacting DFSP positions.

- **DRPP-GP-16**: FXP processing errors in transfer process  
  - Validate processing error handling across interscheme combinations.  
  - Expected Result: Processing error without impacting DFSP positions.

- **DRPP-GP-17**: FXP sends ABORTED state in transfer process  
  - Validate FXP service ABORTED response across interscheme combinations.  
  - Expected Result: ABORTED state without impacting DFSP positions.

### **Transfer Service Test Cases**
- **DRPP-GP-18**: Transfer Service timeout  
  - Validate timeout handling across interscheme combinations.  
  - Expected Result: Timeout error without impacting DFSP positions.

- **DRPP-GP-19**: Transfer Service processing error  
  - Validate processing error handling across interscheme combinations.  
  - Expected Result: Processing error without impacting DFSP positions.

- **DRPP-GP-20**: Transfer Service sends ABORTED state  
  - Validate ABORTED state handling across interscheme combinations.  
  - Expected Result: ABORTED state without impacting DFSP positions.

### **Merchant Payment Test Cases**
- **DRPP-GP-21**: Payee Transfer Service timeout for Merchant Payment  
  - Validate Merchant Payment Transfer service timeout handling.  
  - Expected Result: Timeout error without impacting DFSP positions.

- **DRPP-GP-22**: Payee Transfer Service processing error for Merchant Payment  
  - Validate processing error handling for Merchant Payment.  
  - Expected Result: Processing error without impacting DFSP positions.

- **DRPP-GP-23**: Payee Transfer Service sends ABORTED state for Merchant Payment  
  - Validate ABORTED state handling for Merchant Payment.  
  - Expected Result: ABORTED state without impacting DFSP positions.

### **Happy Path Test Cases**
- **DRPP-GP-01**: Send Money (Source Currency, Multiple FXPs)  
  - Validate successful transaction completion across interscheme combinations.  
  - Expected Result: Successful transaction completion.

- **DRPP-GP-03**: Merchant Payment (Target Currency, Multiple FXPs)  
  - Validate successful Merchant Payment across interscheme combinations.  
  - Expected Result: Successful merchant transaction completion.

### **Party Resolution Test Cases**
- **DRPP-GP-04**: Party does not exist in any scheme  
  - Ensure correct party resolution and handling if a party doesn't exist.  
  - Expected Result: Appropriate error: "Party Not Found."

- **DRPP-GP-05**: Party exists in multiple schemes under different currencies  
  - Validate party resolution among schemes with multiple currencies.  
  - Expected Result: Correct party resolution with currencies returned.

- **DRPP-GP-06**: Party moves from one DFSP to another within a single scheme  
  - Validate smooth transition for moving parties.  
  - Expected Result: Smooth transition with correct DFSP returned.

- **DRPP-GP-08**: DFSP fails with a processing error while others return "Party Not Found"  
  - Validate error handling when one DFSP fails.  
  - Expected Result: Proper error handling; error returned to payer.

### **COMESA Scheme Rule Test Cases**
- **DRPP-GP-12**: Test Payer for Max Outgoing  
  - Validate enforcement of maximum outgoing amount rules.  
  - Expected Result: Transfer rejected with error code `4200`, description: "Payer limit error."

- **DRPP-GP-11**: Test Payee for Max Incoming  
  - Validate enforcement of maximum incoming amount rules.  
  - Expected Result: Transfer rejected with error code `4200`, description: "Payee limit error."

- **Test for Max Payee Outgoing in regional scheme**  
  - Validate payer limit enforcement in regional schemes.  
  - Expected Result: Transfer rejected with error code `4200`, description: "Payer limit exceeded."

