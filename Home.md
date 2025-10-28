# Test Cases Summary

Here is a summarized list of the test cases:

### **FX Quotes (Currency Conversion)**  
- **DRPP-GP-09**: Validate FXP timeout handling across interscheme combinations  
  - Expected Result: Transfer fails with a timeout error, error is logged, payer FSP is notified.  
- **DRPP-GP-10**: Validate FXP processing error handling across interscheme combinations  
  - Expected Result: Transfer fails with a processing error, error is logged, payer FSP is notified.  
- **DRPP-GP-13**: Validate Quoting Service timeout handling for each scheme  
  - Expected Result: Transfer fails with a timeout error, error is logged, payer FSP is notified.  
- **DRPP-GP-14**: Validate Quoting Service processing errors for each scheme  
  - Expected Result: Transfer fails with a processing error, error is logged, payer FSP is notified.  

### **FX Transfers (Transfer Processing)**  
- **DRPP-GP-15**: Validate FXP timeout handling across interscheme combinations  
  - Expected Result: Timeout error in FXP response, no impact on DFSP positions.  
- **DRPP-GP-16**: Validate FXP processing error handling across interscheme combinations  
  - Expected Result: Processing error in FXP response, no impact on DFSP positions.  
- **DRPP-GP-17**: Validate FXP service ABORTED state response across interscheme combinations  
  - Expected Result: ABORTED state in FXP response, no impact on DFSP positions.  
- **DRPP-GP-18**: Validate transfer service timeout handling across interscheme combinations  
  - Expected Result: Timeout error in transfer service response, no impact on DFSP positions.  
- **DRPP-GP-19**: Validate transfer service processing errors across interscheme combinations  
  - Expected Result: Processing error in transfer service response, no impact on DFSP positions.  
- **DRPP-GP-20**: Validate Transfer service ABORTED state response across interscheme combinations  
  - Expected Result: ABORTED state in transfer service response, no impact on DFSP positions.  
- **DRPP-GP-21**: Validate Merchant Payment transfer service timeout handling across interscheme combinations  
  - Expected Result: Timeout error in transfer service response, no impact on DFSP positions.  
- **DRPP-GP-22**: Validate Merchant Payment transfer service processing errors across interscheme combinations  
  - Expected Result: Processing error in transfer service response, no impact on DFSP positions.  
- **DRPP-GP-23**: Validate Merchant Payment transfer service ABORTED state response across interscheme combinations  
  - Expected Result: ABORTED state in transfer service response, no impact on DFSP positions.  

### **Happy Path Scenarios**  
- **DRPP-GP-01**: Validate successful transaction completion across interscheme combinations  
  - Expected Result: Successful transaction completion.  
- **DRPP-GP-03**: Validate successful merchant transaction completion across interscheme combinations  
  - Expected Result: Successful merchant transaction completion.  

### **Parties Resolution**  
- **DRPP-GP-04**: Ensure correct party resolution and error handling when the party does not exist in any scheme  
  - Expected Result: Error returned: "Party Not Found."  
- **DRPP-GP-05**: Ensure correct party resolution for a party in multiple schemes under different currencies  
  - Expected Result: Correct party resolution with configured currencies returned.  
- **DRPP-GP-06**: Ensure correct party resolution when a party moves from one DFSP to another in a single scheme  
  - Expected Result: Smooth transition with correct DFSP returned.  
- **DRPP-GP-08**: Handle processing errors when one DFSP reports it and others return "Party Not Found"  
  - Expected Result: Proper error handling with error returned to payer.  

### **Scheme Rules (COMESA)**  
- **DRPP-GP-12**: Validate "Payer" max outgoing enforcement under COMESA scheme rules  
  - Expected Result: Transfer rejected with error code 4200 and description: "Payer limit error - Emulated scheme: invalid outgoing amount."  
- **DRPP-GP-11**: Validate "Payee" max incoming enforcement under COMESA scheme rules  
  - Expected Result: Transfer rejected with error code 4200 and description: "Payee limit error - Emulated scheme: invalid incoming amount."  
- **COMESA Scheme Rule**: Test for max "Payee" outgoing in regional scheme  
  - Expected Result: Transfer rejected with error code 4200 and description: "Payer limit error - Regional scheme: amount limit exceeded."  

