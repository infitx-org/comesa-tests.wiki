# Test Cases Summary

### Summary of Test Cases  

#### **FX Quotes Test Cases (fxquotes_quotes_test_cases.json):**
- **DRPP-GP-09: FXP timeout in currency conversion**  
   - Objective: Validate FXP timeout handling across interscheme combinations.  
   - Expected: Transfer fails with timeout error; error logged, monitored, and payer FSP notified.  

- **DRPP-GP-10: FXP processing errors in currency conversion**  
   - Objective: Validate FXP processing error handling across interscheme combinations.  
   - Expected: Transfer fails with processing error; error logged, monitored, and payer FSP notified.  

- **DRPP-GP-13: Quoting Service Timeout**  
   - Objective: Validate Quoting Service timeout handling for each scheme.  
   - Expected: Transfer fails with timeout error; error logged, monitored, and payer FSP notified.  

- **DRPP-GP-14: Quoting Service Processing Error**  
   - Objective: Validate Quoting Service processing errors for each scheme.  
   - Expected: Transfer fails with processing error; error logged, monitored, and payer FSP notified.  

---

#### **FX Transfers Test Cases (fxtransfers_transfers_test_cases.json):**
- **DRPP-GP-15: FXP timeout in transfer process**  
   - Objective: Validate FXP timeout handling across interscheme combinations.  
   - Expected: Timeout error in FXP response without affecting DFSP positions.  

- **DRPP-GP-16: FXP processing errors in transfer process**  
   - Objective: Validate FXP processing error handling across interscheme combinations.  
   - Expected: Processing error in FXP response without affecting DFSP positions.  

- **DRPP-GP-17: FXP sends ABORTED state in transfer process**  
   - Objective: Validate FXP service ABORTED state response across interscheme combinations.  
   - Expected: ABORTED state in FXP response without affecting DFSP positions.  

- **DRPP-GP-18: Transfer Service Timeout**  
   - Objective: Validate transfer service timeout handling across interscheme combinations.  
   - Expected: Timeout error in transfer service response without impacting DFSP positions.  

- **DRPP-GP-19: Transfer Service Processing Error**  
   - Objective: Validate transfer service processing errors across interscheme combinations.  
   - Expected: Processing error in transfer service response without impacting DFSP positions.  

- **DRPP-GP-20: Transfer Service sends ABORTED state**  
   - Objective: Validate transfer service ABORTED state response across interscheme combinations.  
   - Expected: ABORTED state in transfer service response without impacting DFSP positions.  

- **DRPP-GP-21: Payee Transfer Service Timeout for Merchant Payment**  
   - Objective: Validate Merchant Payment Transfer service timeout handling across interscheme combinations.  
   - Expected: Timeout error in transfer service response without impacting DFSP positions.  

- **DRPP-GP-22: Payee Transfer Service Processing Error for Merchant Payment**  
   - Objective: Validate Merchant Payment Transfer service processing errors across interscheme combinations.  
   - Expected: Processing error in transfer service response without impacting DFSP positions.  

- **DRPP-GP-23: Payee Transfer Service sends ABORTED state for Merchant Payment**  
   - Objective: Validate Merchant Payment Transfer service ABORTED state response across interscheme combinations.  
   - Expected: ABORTED state in transfer service response without impacting DFSP positions.  

---

#### **Happy Path Test Cases (happy-path.json):**
- **DRPP-GP-01: Send Money (Source Currency, Multiple FXPs)**  
   - Objective: Validate successful transaction completion across interscheme combinations.  
   - Expected: Successful transaction completion.  

- **DRPP-GP-03: Merchant Payment (Target Currency, Multiple FXPs)**  
   - Objective: Validate successful merchant transaction completion across interscheme combinations.  
   - Expected: Successful merchant transaction completion.  

---

#### **Parties Test Cases (parties_test_cases.json):**
- **DRPP-GP-04: Party does not exist in any scheme**  
   - Objective: Ensure correct party resolution and error handling across interscheme combinations.  
   - Expected: Appropriate error: *Party Not Found*.  

- **DRPP-GP-05: Party exists in multiple schemes under different currencies**  
   - Objective: Ensure correct party resolution and error handling across interscheme combinations.  
   - Expected: Correct party resolution with configured currencies returned.  

- **DRPP-GP-06: Party moves from one DFSP to another DFSP in a single scheme**  
   - Objective: Ensure correct party resolution across interscheme combination.  
   - Expected: Smooth transition and correct DFSP returned.  

- **DRPP-GP-08: DFSP with the Party throws processing error while others return Party Not Found**  
   - Objective: Ensure correct party resolution and error handling across interscheme combinations.  
   - Expected: Proper error handling; error returned to payer.  

---

#### **Scheme Rule Test Cases (scheme_tests.json):**
- **DRPP-GP-12: COMESA Rule: Test Payer for Max Outgoing**  
   - Objective: Ensure enforcement of COMESA scheme rules for outgoing amounts.  
   - Expected: Transfer rejected with error code 4200 (*Payer limit error - Emulated scheme: invalid outgoing amount*).  

- **DRPP-GP-11: COMESA Rule: Test Payee for Max Incoming**  
   - Objective: Ensure enforcement of COMESA scheme rules for incoming amounts.  
   - Expected: Transfer rejected with error code 4200 (*Payee limit error - Emulated scheme: invalid incoming amount*).  

- **Regional Scheme: Test for Max Payee Outgoing**  
   - Objective: Ensure enforcement of COMESA scheme rules for regional schemes.  
   - Expected: Transfer rejected with error code 4200 (*Payer limit error - Regional scheme: amount limit exceeded*).  

