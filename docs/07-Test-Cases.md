## Test Cases and Validation Scenarios

### 1. Purpose

This document defines test scenarios for validating the BrightPath Training Institute CRM implementation in Zoho CRM.

Each test case includes preconditions, execution steps, expected results and actual results.

### 2. Test Case Status Definitions

| Status | Description |
|---|---|
| Not Executed | Test has not been performed |
| Pass | Actual result matches expected result |
| Fail | Actual result differs from expected result |
| Blocked | Testing cannot proceed due to a dependency or limitation |

### 3. User Management Test Cases

| Test ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC-001 | Verify Administrator account | Administrator can access CRM configuration | Not Executed |
| TC-002 | Verify Manager account | Manager has the configured team-management access | Not Executed |
| TC-003 | Verify Counsellor account | Counsellor can access permitted lead records | Not Executed |

### 4. Lead Management Test Cases

| Test ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC-004 | Create a new lead | Lead record is created successfully | Pass |
| TC-005 | Update Lead Owner manually | Selected user becomes the Lead Owner | Pass |
| TC-006 | Create a lead without required information | CRM validates mandatory fields | Not Executed |
| TC-007 | Reopen a lead record | Saved lead information is displayed correctly | Not Executed |

### 5. Lead Assignment Test Cases

| Test ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC-008 | Create Website lead using assignment rule without manually changing owner | Lead is automatically assigned to Priya | Not Executed |
| TC-009 | Create lead with a different source | Website-specific rule does not assign the lead to Priya | Not Executed |
| TC-010 | Verify assignment rule configuration | Rule criteria and target user are configured correctly | Pass |

Note: TC-010 validates rule configuration only. It does not establish that automatic assignment works.

### 6. Lead Conversion Test Cases

| Test ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC-011 | Convert an eligible lead | Lead conversion completes successfully | Pass |
| TC-012 | Verify converted records | Relevant Contact, Account or Deal records are available as configured | Not Executed |
| TC-013 | Verify converted lead handling | Converted lead is no longer handled as an ordinary open enquiry | Not Executed |

### 7. Follow-up Task Test Cases

| Test ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC-014 | Create a follow-up task | Task is created successfully | Pass |
| TC-015 | Mark a task as completed | Task status changes to completed | Pass |
| TC-016 | View tasks in Activities | Relevant task records are displayed | Pass |
| TC-017 | Create an overdue task | Overdue task can be identified | Not Executed |
| TC-018 | Verify task ownership | Task is associated with the intended owner | Not Executed |

### 8. Lead Status Test Cases

| Test ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC-019 | Update lead status to Contacted | Status is saved successfully | Not Executed |
| TC-020 | Update lead status to Interested | Status is saved successfully | Not Executed |
| TC-021 | Update lead status to Not Interested | Status is saved successfully | Not Executed |

### 9. Reporting Test Cases

| Test ID | Scenario | Expected Result | Status |
|---|---|---|---|
| TC-022 | Generate leads by source report | Lead distribution by source is displayed | Not Executed |
| TC-023 | Generate counsellor-wise lead report | Lead distribution by owner is displayed | Not Executed |
| TC-024 | Generate pending follow-up report | Open follow-up tasks are displayed | Not Executed |

### 10. End-to-End Test Scenario

**Scenario:** Student enquiry to admission tracking.

1. Create a student enquiry.
2. Assign the lead to a counsellor.
3. Update the enquiry status.
4. Create a follow-up task.
5. Complete the follow-up activity.
6. Convert the qualified lead.
7. Create or associate an admission deal, if applicable.
8. Update the admission stage.
9. Verify the relevant reports.

**Expected Result:** The CRM should support the enquiry lifecycle and provide visibility into lead ownership, follow-ups and admission progress.

### 11. Testing Summary

Test execution results will be updated as features are configured and validated in Zoho CRM.

**Project Testing Status:** In Progress

**Environment:** Zoho CRM Practice Environment

**Project:** BrightPath Training Institute CRM
