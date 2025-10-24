# Test Cases Summary

### Summarized Test Cases:

- **fxquotes_quotes_test_cases.json:**
  - **DRPP-GP-09:** Validate FXP timeout handling in currency conversion.  
    *Expected:* Transfer fails with a timeout error, logged, monitored, and payer notified.
  - **DRPP-GP-10:** Validate FXP processing error handling in currency conversion.  
    *Expected:* Transfer fails with a processing error, logged, monitored, and payer notified.
  - **DRPP-GP-13:** Validate Quoting Service timeout handling per scheme.  
    *Expected:* Transfer fails with a timeout error, logged, monitored, and payer notified.
  - **DRPP-GP-14:** Validate Quoting Service processing error handling per scheme.  
    *Expected:* Transfer fails with a processing error, logged, monitored, and payer notified.

- **fxtransfers_transfers_test_cases.json:**
  - **DRPP-GP-15:** Validate FXP timeout handling in transfer process.  
    *Expected:* Timeout error in FXP response without affecting DFSP positions.
  - **DRPP-GP-16:** Validate FXP processing error handling in transfer process.  
    *Expected:* Processing error in FXP response without affecting DFSP positions.
  - **DRPP-GP-17:** Validate FXP service ABORTED state response.  
    *Expected:* ABORTED state in FXP response without affecting DFSP positions.
  - **DRPP-GP-18:** Validate Transfer Service timeout handling.  
    *Expected:* Timeout error in response without affecting DFSP positions.
  - **DRPP-GP-19:** Validate Transfer Service processing error handling.  
    *Expected:* Processing error in response without affecting DFSP positions.
  - **DRPP-GP-20:** Validate Transfer Service ABORTED state response.  
    *Expected:* ABORTED state in response without affecting DFSP positions.
  - **DRPP-GP-21:** Validate Merchant Payment Transfer Service timeout handling.  
    *Expected:* Timeout error in response without affecting DFSP positions.
  - **DRPP-GP-22:** Validate Merchant Payment Transfer Service processing error handling.  
    *Expected:* Processing error in response without affecting DFSP positions.
  - **DRPP-GP-23:** Validate Merchant Payment Transfer Service ABORTED state response.  
    *Expected:* ABORTED state in response without affecting DFSP positions.

- **happy-path.json:**
  - **DRPP-GP-01:** Validate successful transaction (source currency, multiple FXPs).  
    *Expected:* Successful transaction completion.
  - **DRPP-GP-03:** Validate successful merchant transaction (target currency, multiple FXPs).  
    *Expected:* Successful merchant transaction completion.

- **parties_test_cases.json:**
  - **DRPP-GP-04:** Validate error handling when party does not exist in any scheme.  
    *Expected:* Error: Party Not Found.
  - **DRPP-GP-05:** Validate correct party resolution when party exists in multiple schemes.  
    *Expected:* Correct resolution, configured currencies returned.
  - **DRPP-GP-06:** Validate smooth transition when a party moves between DFSPs in a scheme.  
    *Expected:* Smooth transition, correct DFSP returned.
  - **DRPP-GP-08:** Validate error handling when a DFSP holding the party returns a processing error.  
    *Expected:* Proper error handling, error returned to payer.

- **scheme_tests.json:**
  - **DRPP-GP-11:** Validate COMESA Scheme Rule for Payee max incoming amounts.  
    *Expected:* Transfer rejected with code 4200, "Payee limit error - Emulated scheme."
  - **DRPP-GP-12:** Validate COMESA Scheme Rule for Payer max outgoing amounts.  
    *Expected:* Transfer rejected with code 4200, "Payer limit error - Emulated scheme."
  - **COMESA Scheme Rule:** Test Payee max outgoing limit in regional scheme.  
    *Expected:* Transfer rejected with code 4200, "Payer limit error - Regional scheme."

