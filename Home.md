# Test Cases Summary

Here is a summarized list of the test cases you shared:

### **FXQuotes Test Cases**
- **DRPP-GP-09:** Validate handling of FXP timeout in currency conversion  
  - Expected: Transfer fails with timeout error, logged, and payer FSP notified.
- **DRPP-GP-10:** Validate handling of FXP processing errors in currency conversion  
  - Expected: Transfer fails with processing error, logged, and payer FSP notified.
- **DRPP-GP-13:** Validate Quoting Service timeout handling  
  - Expected: Transfer fails with timeout error, logged, and payer FSP notified.
- **DRPP-GP-14:** Validate Quoting Service processing errors  
  - Expected: Transfer fails with processing error, logged, and payer FSP notified.

---

### **FXTransfers Test Cases**
- **DRPP-GP-15:** Validate FXP timeout handling in transfer process  
  - Expected: Timeout error in FXP response; DFSP positions not impacted.
- **DRPP-GP-16:** Validate FXP processing errors in transfer process  
  - Expected: Processing error in FXP response; DFSP positions not impacted.
- **DRPP-GP-17:** Validate FXP sends ABORTED state  
  - Expected: ABORTED state in FXP response; DFSP positions not impacted.
- **DRPP-GP-18:** Validate transfer service timeout handling  
  - Expected: Timeout error; DFSP positions not impacted.
- **DRPP-GP-19:** Validate transfer service processing errors  
  - Expected: Processing error; DFSP positions not impacted.
- **DRPP-GP-20:** Validate Transfer service sends ABORTED state  
  - Expected: ABORTED state; DFSP positions not impacted.
- **DRPP-GP-21:** Validate Merchant Payment transfer timeout for payee  
  - Expected: Timeout error; DFSP positions not impacted.
- **DRPP-GP-22:** Validate Merchant Payment transfer processing errors for payee  
  - Expected: Processing error; DFSP positions not impacted.
- **DRPP-GP-23:** Validate Merchant Payment Transfer sends ABORTED state for payee  
  - Expected: ABORTED state; DFSP positions not impacted.

---

### **Happy Path Test Cases**
- **DRPP-GP-01:** Validate successful "Send Money" transaction completion across interscheme combinations  
  - Expected: Successful transaction completion.
- **DRPP-GP-03:** Validate successful merchant payment transaction with multiple FXPs  
  - Expected: Successful merchant transaction completion.

---

### **Parties Test Cases**
- **DRPP-GP-04:** Test scenario where the party does not exist in any scheme  
  - Expected: Error "Party Not Found."
- **DRPP-GP-05:** Validate resolution for a party existing in multiple schemes with different currencies  
  - Expected: Correct party resolution with configured currencies.
- **DRPP-GP-06:** Validate party moving from one DFSP to another within a single scheme  
  - Expected: Smooth transition and correct DFSP returned.
- **DRPP-GP-08:** Test scenario where one DFSP throws a processing error while others return "Party Not Found"  
  - Expected: Proper error handling; error returned to payer.

---

### **Scheme Tests**
- **DRPP-GP-11:** Validate Payee max incoming enforcement for COMESA Scheme Rule  
  - Expected: Rejected with error code 4200 and message "Payee limit error - Emulated scheme: invalid incoming amount."
- **DRPP-GP-12:** Validate Payer max outgoing enforcement for COMESA Scheme Rule  
  - Expected: Rejected with error code 4200 and message "Payer limit error - Emulated scheme: invalid outgoing amount."
- **COMESA Scheme Rule:** Test for Max Payee Outgoing in regional scheme  
  - Expected: Rejected with error code 4200 and message "Payer limit error - Regional scheme: amount limit exceeded."

