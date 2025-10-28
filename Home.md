# Test Cases Summary

Here’s a summarized list of the test cases described:

### **FX Quotes Test Cases**
- **DRPP-GP-09 (FXP Timeout in Currency Conversion)**  
  - Validate FXP timeout handling across interscheme combinations.  
  - Expected: Transfer fails with a timeout error, logged and monitored, payer FSP notified.

- **DRPP-GP-10 (FXP Processing Errors in Currency Conversion)**  
  - Validate FXP processing error handling across interscheme combinations.  
  - Expected: Transfer fails with a processing error, logged and monitored, payer FSP notified.

- **DRPP-GP-13 (Quoting Service Timeout)**  
  - Validate quoting service timeout handling for each scheme.  
  - Expected: Transfer fails with a timeout error, logged and monitored, payer FSP notified.

- **DRPP-GP-14 (Quoting Service Processing Error)**  
  - Validate quoting service processing error handling for each scheme.  
  - Expected: Transfer fails with a processing error, logged and monitored, payer FSP notified.

---

### **FX Transfers Test Cases**
- **DRPP-GP-15 (FXP Timeout in Transfer Process)**  
  - Validate FXP timeout handling during transfer.  
  - Expected: Timeout error in FXP response without impacting DFSP positions.

- **DRPP-GP-16 (FXP Processing Errors in Transfer Process)**  
  - Validate FXP processing error handling during transfer.  
  - Expected: Processing error in FXP response without impacting DFSP positions.

- **DRPP-GP-17 (FXP Sends ABORTED State in Transfer Process)**  
  - Validate FXP ABORTED state response.  
  - Expected: ABORTED state in FXP response without impacting DFSP positions.

- **DRPP-GP-18 (Transfer Service Timeout)**  
  - Validate transfer service timeout handling.  
  - Expected: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-19 (Transfer Service Processing Error)**  
  - Validate transfer service processing error handling.  
  - Expected: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-20 (Transfer Service Sends ABORTED State)**  
  - Validate transfer service ABORTED state response.  
  - Expected: ABORTED state in transfer service response without impacting DFSP positions.

- **DRPP-GP-21 (Payee Transfer Service Timeout for Merchant Payment)**  
  - Validate merchant payment transfer service timeout handling.  
  - Expected: Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-22 (Payee Transfer Service Processing Error for Merchant Payment)**  
  - Validate merchant payment transfer service processing error handling.  
  - Expected: Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-23 (Payee Transfer Service Sends ABORTED State for Merchant Payment)**  
  - Validate merchant payment transfer service ABORTED state response.  
  - Expected: ABORTED state in transfer service response without impacting DFSP positions.

---

### **Happy Path Test Cases**
- **DRPP-GP-01 (Send Money - Source Currency, Multiple FXPs)**  
  - Validate successful transaction completion across interscheme combinations.  
  - Expected: Successful transaction completion.

- **DRPP-GP-03 (Merchant Payment - Target Currency, Multiple FXPs)**  
  - Validate successful merchant transaction completion across interscheme combinations.  
  - Expected: Successful merchant transaction completion.

---

### **Parties Test Cases**
- **DRPP-GP-04 (Party Does Not Exist)**  
  - Ensure correct error handling when party is not in any scheme.  
  - Expected: Appropriate error: Party Not Found.

- **DRPP-GP-05 (Party in Multiple Schemes with Different Currencies)**  
  - Ensure correct party resolution and currency configuration.  
  - Expected: Correct party resolution with configured currencies returned.

- **DRPP-GP-06 (Party Moves Between DFSPs in a Single Scheme)**  
  - Ensure smooth transition of party resolution.  
  - Expected: Smooth transition and correct DFSP returned.

- **DRPP-GP-08 (DFSP Error and Other DFSPs Return 'Party Not Found')**  
  - Validate error handling across interscheme interactions.  
  - Expected: Proper error returned to payer.

---

### **Scheme Rules Test Cases**
- **DRPP-GP-12 (COMESA Scheme Rule: Payer Max Outgoing)**  
  - Validate enforcement of COMESA scheme rules for max outgoing amounts.  
  - Expected: Transfer rejected with error code 4200: 'Payer limit error - Emulated scheme: invalid outgoing amount.'

- **DRPP-GP-11 (COMESA Scheme Rule: Payee Max Incoming)**  
  - Validate enforcement of COMESA scheme rules for max incoming amounts.  
  - Expected: Transfer rejected with error code 4200: 'Payee limit error - Emulated scheme: invalid incoming amount.'

- **COMESA Scheme Rule: Max Payee Outgoing in Regional Scheme**  
  - Validate enforcement of COMESA scheme rules for regional outgoing amounts.  
  - Expected: Transfer rejected with error code 4200: 'Payer limit error - Regional scheme: amount limit exceeded.'  

