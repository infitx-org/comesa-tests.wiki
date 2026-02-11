# Test Cases Summary

Here is a summarized list of all the test cases in the provided JSON files:

### **FX Quotes Test Cases**
- **DRPP-GP-09 FXP Timeout in Currency Conversion**  
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result:** Transfer fails with a timeout error, logged, monitored, and payer FSP notified.

- **DRPP-GP-10 FXP Processing Errors in Currency Conversion**  
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result:** Transfer fails with a processing error, logged, monitored, and payer FSP notified.

- **DRPP-GP-13 Quoting Service Timeout**  
  - Validate quoting service timeout handling for each scheme.  
  - **Expected Result:** Transfer fails with a timeout error, logged, monitored, and payer FSP notified.

- **DRPP-GP-14 Quoting Service Processing Error**  
  - Validate quoting service processing errors for each scheme.  
  - **Expected Result:** Transfer fails with a processing error, logged, monitored, and payer FSP notified.

---

### **FX Transfers Test Cases**
- **DRPP-GP-15 FXP Timeout in Transfer Process**  
  - Validate FXP timeout handling across interscheme combinations.  
  - **Expected Result:** Timeout error in FXP response without impacting DFSP positions.

- **DRPP-GP-16 FXP Processing Errors in Transfer Process**  
  - Validate FXP processing error handling across interscheme combinations.  
  - **Expected Result:** Processing error in FXP response without impacting DFSP positions.

- **DRPP-GP-17 FXP Sends ABORTED State in Transfer Process**  
  - Validate FXP service ABORTED state response across interscheme combinations.  
  - **Expected Result:** ABORTED state in FXP response without impacting DFSP positions.

- **DRPP-GP-18 Transfer Service Timeout**  
  - Validate transfer service timeout handling across interscheme combinations.  
  - **Expected Result:** Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-19 Transfer Service Processing Error**  
  - Validate transfer service processing errors across interscheme combinations.  
  - **Expected Result:** Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-20 Transfer Service Sends ABORTED State**  
  - Validate transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result:** ABORTED state in transfer service response without impacting DFSP positions.

- **DRPP-GP-21 Payee Transfer Service Timeout for Merchant Payment**  
  - Validate merchant payment transfer service timeout handling across interscheme combinations.  
  - **Expected Result:** Timeout error in transfer service response without impacting DFSP positions.

- **DRPP-GP-22 Payee Transfer Service Processing Error for Merchant Payment**  
  - Validate merchant payment transfer service processing errors across interscheme combinations.  
  - **Expected Result:** Processing error in transfer service response without impacting DFSP positions.

- **DRPP-GP-23 Payee Transfer Service Sends ABORTED State for Merchant Payment**  
  - Validate merchant payment transfer service ABORTED state response across interscheme combinations.  
  - **Expected Result:** ABORTED state in transfer service response without impacting DFSP positions.

---

### **Happy Path Test Cases**
- **DRPP-GP-01 Send Money (Source Currency, Multiple FXPs)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** Successful transaction completion.

- **DRPP-GP-03 Merchant Payment (Target Currency, Multiple FXPs)**  
  - Validate successful merchant transaction completion across interscheme combinations.  
  - **Expected Result:** Successful merchant transaction completion.

---

### **Party Test Cases**
- **DRPP-GP-04 Party Does Not Exist in Any Scheme**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result:** Appropriate error ("Party Not Found") returned.

- **DRPP-GP-05 Party Exists in Multiple Schemes Under Different Currencies**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result:** Correct party resolution with configured currencies returned.

- **DRPP-GP-06 Party Moves from One DFSP to Another DFSP**  
  - Ensure correct party resolution across interscheme combinations.  
  - **Expected Result:** Smooth transition and correct DFSP returned.

- **DRPP-GP-08 DFSP Throws Processing Error While Others Return "Party Not Found"**  
  - Ensure correct party resolution and error handling across interscheme combinations.  
  - **Expected Result:** Proper error handling, error returned to payer.

---

### **Scheme Rule Test Cases**
- **DRPP-GP-11 COMESA Scheme Rule: Payee Max Incoming**  
  - Ensure enforcement of COMESA scheme rules for each scheme.  
  - **Expected Result:** Transfer rejected with error code 4200 ("Payee limit error - Emulated scheme: invalid incoming amount").

- **DRPP-GP-12 COMESA Scheme Rule: Payer Max Outgoing**  
  - Ensure enforcement of COMESA scheme rules for outgoing amounts.  
  - **Expected Result:** Transfer rejected with error code 4200 ("Payer limit error - Emulated scheme: invalid outgoing amount").

- **COMESA Scheme Rule: Max Payee Outgoing in Regional Scheme**  
  - Ensure enforcement of COMESA scheme rules for regional schemes.  
  - **Expected Result:** Transfer rejected with error code 4200 ("Payer limit error - Regional scheme: amount limit exceeded").

---

### **Self-Heal Test Cases**
- **DRPP-GP-24 Self-Heal: Payer Stuck in RESERVED FORWARDED - ABORTED ERROR State (FXP Scheme)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** System self-heals; transaction completes successfully.

- **DRPP-GP-25 Self-Heal: Payer Stuck in RESERVED FORWARDED - ABORTED ERROR State (Payee Scheme)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** Successful error callback to payer with correct error code and transfer state.

- **DRPP-GP-26 Self-Heal: Payer Stuck in RESERVED FORWARDED - COMMITTED State (Payee + Regional Scheme)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** System self-heals; transaction completes successfully.

- **DRPP-GP-27 Self-Heal: Payer Stuck in RESERVED FORWARDED - ABORTED ERROR State (Payee + Regional Scheme)**  
  - Validate successful transaction completion across interscheme combinations.  
  - **Expected Result:** Successful error callback to payer with correct error code and transfer state.

