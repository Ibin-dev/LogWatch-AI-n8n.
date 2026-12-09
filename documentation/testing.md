# Testing and Validation

## Test Cases

| Test ID | Event Type | Expected Severity | Expected Result |
|---|---|---|---|
| TC-01 | successful_login | Low | Logged to Google Sheets without AI analysis |
| TC-02 | failed_login | Medium | Logged to Google Sheets without AI analysis |
| TC-03 | unauthorized_access | High | Analysed by Gemini and logged to Google Sheets |

## Test Results

All three test cases were executed successfully using synthetic security event data.

- Low severity: Passed
- Medium severity: Passed
- High severity: Passed

## Validation

The workflow successfully classified events, routed high-severity events to the Gemini AI analysis branch, and recorded incident reports in Google Sheets.

## Note

These tests demonstrate the prototype's workflow logic. They do not represent detection of actual live security incidents.
