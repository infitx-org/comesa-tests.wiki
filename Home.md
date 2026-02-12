# Test Cases Summary

Here is a summarized list of the test cases:

### **FX Quotes Test Cases**
- **DRPP-GP-09 (FXP Timeout in Currency Conversion)**  
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result:** Transfer fails with timeout error, logged/monitored, and payer FSP notified.  

- **DRPP-GP-10 (FXP Processing Errors in Currency Conversion)**  
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result:** Transfer fails with processing error, logged/monitored, and payer FSP notified.  

- **DRPP-GP-13 (Quoting Service Timeout)**  
  - Validate quoting service timeout handling for each scheme.  
  - **Expected Result:** Transfer fails with timeout error, logged/monitored, and payer FSP notified.  

- **DRPP-GP-14 (Quoting Service Processing Error)**  
  - Validate quoting service processing errors for each scheme.  
  - **Expected Result:** Transfer fails with processing error, logged/monitored, and payer FSP notified.

---

### **FX Transfers Self-Heal Test Cases**
- **DRPP-GP-28 (Payer Stuck in RESERVED FORWARDED - ABORTED ERROR in FXP Scheme)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** Successful transaction completion.  
  - **Notes:** Simulates payer stuck in RESERVED FORWARDED due to an ABORTED ERROR state in FXP, verifying self-heal mechanism.  

---

### **FX Transfers Test Cases**
- **DRPP-GP-15 (FXP Timeout in Transfer Process)**  
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result:** Timeout error in FXP response; DFSP positions not impacted.  

- **DRPP-GP-16 (FXP Processing Errors in Transfer Process)**  
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result:** Processing error in FXP response; DFSP positions not impacted.  

- **DRPP-GP-17 (FXP Sends ABORTED State in Transfer Process)**  
  - Validate FXP service ABORTED state response across interscheme combinations.  
  - **Expected Result:** ABORTED state in FXP response; DFSP positions not impacted.  

- **DRPP-GP-18 (Transfer Service Timeout)**  
  - Validate transfer service timeout handling across interscheme combinations.  
  - **Expected Result:** Timeout error in transfer service response; DFSP positions not impacted.  

- **DRPP-GP-19 (Transfer Service Processing Error)**  
  - Validate transfer service processing errors across interscheme combinations.  
  - **Expected Result:** Processing error in transfer service response; DFSP positions not impacted.  

- **DRPP-GP-20 (Transfer Service Sends ABORTED State)**  
  - Validate transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result:** ABORTED state in service response; DFSP positions not impacted.  

- **DRPP-GP-21 (Payee Transfer Service Timeout for Merchant Payment)**  
  - Validate merchant payment transfer service timeout handling across interscheme combinations.  
  - **Expected Result:** Timeout error in transfer service response; DFSP positions not impacted.  

- **DRPP-GP-22 (Payee Transfer Service Processing Error for Merchant Payment)**  
  - Validate merchant payment transfer service processing errors across interscheme combinations.  
  - **Expected Result:** Processing error in transfer service response; DFSP positions not impacted.  

- **DRPP-GP-23 (Payee Transfer Service Sends ABORTED State for Merchant Payment)**  
  - Validate merchant payment transfer service ABORTED state handling across interscheme combinations.  
  - **Expected Result:** ABORTED state in service response; DFSP positions not impacted.

---

### **Happy Path Test Cases**
- **DRPP-GP-01 (Send Money – Source Currency, Multiple FXPs)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** Successful transaction completion.  

- **DRPP-GP-03 (Merchant Payment – Target Currency, Multiple FXPs)**  
  - Validate successful merchant transaction completion across interscheme combinations.  
  - **Expected Result:** Successful merchant transaction completion.  

---

### **Party Resolution Test Cases**
- **DRPP-GP-04 (Party Does Not Exist in Any Scheme)**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result:** Appropriate error: "Party Not Found."  

- **DRPP-GP-05 (Party Exists in Multiple Schemes with Different Currencies)**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result:** Correct party resolution with configured currencies returned.  

- **DRPP-GP-06 (Party Moves Between DFSPs in Single Scheme)**  
  - Ensure correct party resolution across interscheme combinations.  
  - **Expected Result:** Smooth transition with correct DFSP returned.  

- **DRPP-GP-08 (DFSP Throws Processing Error, Other DFSPs Return Party Not Found)**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result:** Proper error handling; error returned to payer.  

---

### **Scheme Rules Test Cases**
- **DRPP-GP-11 (COMESA Scheme Rule: Payee Max Incoming Test)**  
  - Enforce COMESA scheme rules for max incoming amounts across schemes.  
  - **Expected Result:** Transfer rejected with error code 4200 ("Payee limit error – Emulated scheme: invalid incoming amount").  

- **DRPP-GP-12 (COMESA Scheme Rule: Payer Max Outgoing Test)**  
  - Enforce COMESA scheme rules for max outgoing amounts across schemes.  
  - **Expected Result:** Transfer rejected with error code 4200 ("Payer limit error – Emulated scheme: invalid outgoing amount").  

- **COMESA Scheme Rule (Max Payee Outgoing in Regional Scheme)**  
  - Enforce COMESA scheme rules for regional scheme payee outgoing limits.  
  - **Expected Result:** Transfer rejected with error code 4200 ("Payer limit error – Regional scheme: amount limit exceeded").  

---

### **Transfers Self-Heal Test Cases**
- **DRPP-GP-24 (Self-Heal: Payer Stuck in RESERVED FORWARDED – COMMITTED State in Payee Scheme)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** Successful transaction completion.  
  - **Notes:** Simulates payer stuck due to COMMITTED state in payee scheme; verifies self-heal mechanism.  

- **DRPP-GP-25 (Self-Heal: Payer Stuck in RESERVED FORWARDED – ABORTED ERROR State in Payee Scheme)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** Successful error callback to payer with correct error code and transfer state.  
  - **Notes:** Simulates payer stuck due to an ABORTED state in payee

