# Test Cases Summary

Here is a summarized version of the test cases in bullet points:

### **FX Quotes Test Cases**
- **DRPP-GP-09 FXP timeout in currency conversion**  
  - Objective: Validate FXP timeout handling across interscheme combinations  
  - Expected Result: Transfer fails with a timeout error, logged/monitored, and payer FSP notified.  
- **DRPP-GP-10 FXP processing errors in currency conversion**  
  - Objective: Validate FXP processing error handling across interscheme combinations  
  - Expected Result: Transfer fails with a processing error, logged/monitored, and payer FSP notified.  
- **DRPP-GP-13 Quoting Service Timeout**  
  - Objective: Validate Quoting Service timeout handling for each scheme  
  - Expected Result: Transfer fails with a timeout error, logged/monitored, and payer FSP notified.  
- **DRPP-GP-14 Quoting Service Processing Error**  
  - Objective: Validate Quoting Service processing errors for each scheme  
  - Expected Result: Transfer fails with a processing error, logged/monitored, and payer FSP notified.  

### **FX Transfers Test Cases**
- **DRPP-GP-15 FXP timeout in transfer process**  
  - Objective: Validate FXP timeout handling across interscheme combinations  
  - Expected Result: Timeout error in FXP response without impacting DFSP positions.  
- **DRPP-GP-16 FXP processing errors in transfer process**  
  - Objective: Validate FXP processing error handling across interscheme combinations  
  - Expected Result: Processing error in FXP response without impacting DFSP positions.  
- **DRPP-GP-17 FXP sends ABORTED state in transfer process**  
  - Objective: Validate FXP service ABORTED state response across interscheme combinations  
  - Expected Result: ABORTED state in FXP response without impacting DFSP positions.  
- **DRPP-GP-18 Transfer Service Timeout**  
  - Objective: Validate transfer service timeout handling across interscheme combinations  
  - Expected Result: Timeout error in transfer service response without impacting DFSP positions.  
- **DRPP-GP-19 Transfer Service Processing Error**  
  - Objective: Validate transfer service processing errors across interscheme combinations  
  - Expected Result: Processing error in transfer service response without impacting DFSP positions.  
- **DRPP-GP-20 Transfer Service sends ABORTED state**  
  - Objective: Validate Transfer service ABORTED state response across interscheme combinations  
  - Expected Result: ABORTED state in transfer service response without impacting DFSP positions.  
- **DRPP-GP-21 Payee Transfer Service Timeout for Merchant Payment**  
  - Objective: Validate Merchant Payment Transfer service timeout handling across interscheme combinations  
  - Expected Result: Timeout error in transfer service response without impacting DFSP positions.  
- **DRPP-GP-22 Payee Transfer Service Processing Error for Merchant Payment**  
  - Objective: Validate Merchant Payment Transfer service processing errors across interscheme combinations  
  - Expected Result: Processing error in transfer service response without impacting DFSP positions.  
- **DRPP-GP-23 Payee Transfer Service sends ABORTED state for Merchant Payment**  
  - Objective: Validate Merchant Payment Transfer service ABORTED state response across interscheme combinations  
  - Expected Result: ABORTED state in transfer service response without impacting DFSP positions.  

### **Happy Path Test Cases**
- **DRPP-GP-01 Send Money (Source Currency, Multiple FXPs)**  
  - Objective: Validate successful transaction completion across interscheme combinations  
  - Expected Result: Successful transaction completion.  
- **DRPP-GP-03 Merchant Payment (Target Currency, Multiple FXPs)**  
  - Objective: Validate successful merchant transaction completion across interscheme combinations  
  - Expected Result: Successful merchant transaction completion.  

### **Parties Test Cases**
- **DRPP-GP-04 Party does not exist in any scheme**  
  - Objective: Ensure correct party resolution and error handling across interscheme combinations  
  - Expected Result: Appropriate error: Party Not Found.  
- **DRPP-GP-05 Party exists in multiple schemes under different currencies**  
  - Objective: Ensure correct party resolution and error handling across interscheme combinations  
  - Expected Result: Correct party resolution with configured currencies returned.  
- **DRPP-GP-06 Party moves from one DFSP to another DFSP in a single scheme**  
  - Objective: Ensure correct party resolution across interscheme combination  
  - Expected Result: Smooth transition and correct DFSP returned.  
- **DRPP-GP-08 The DFSP that has the Party throws processing error while the other DFSPs return Party Not Found error**  
  - Objective: Ensure correct party resolution and error handling across interscheme combinations  
  - Expected Result: Proper error handling; error returned to Payer.  

### **Scheme Tests**
- **DRPP-GP-11 COMESA Scheme Rule: Test Payee for Max incoming**  
  - Objective: Ensure enforcement of COMESA scheme rules for each scheme  
  - Expected Result: Transfer rejected with error code 4200 ('Payee limit error').  
- **DRPP-GP-12 COMESA Scheme Rule: Test Payer for Max outgoing**  
  - Objective: Ensure enforcement of COMESA scheme rules for outgoing amounts  
  - Expected Result: Transfer rejected with error code 4200 ('Payer limit error').  
- **COMESA Scheme Rule: Test for Max Payee Outgoing in region scheme**  
  - Objective: Ensure enforcement of COMESA scheme rules for regional schemes  
  - Expected Result: Transfer rejected with error code 4200 ('Payer limit error - Regional scheme').  

