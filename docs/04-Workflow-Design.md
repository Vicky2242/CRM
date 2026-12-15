# Workflow Design
## Customer & Lead Management CRM – BrightPath Training Institute

### 1. Purpose

This document describes the proposed student enquiry management workflow using Zoho CRM.

The workflow defines how enquiries are captured, assigned to counsellors, contacted, followed up and converted into potential admission opportunities.

### 2. Workflow Overview

The proposed process consists of the following stages:

1. Student enquiry received.
2. Lead created in Zoho CRM.
3. Lead assigned to a counsellor.
4. Counsellor contacts the student.
5. Enquiry status updated.
6. Follow-up scheduled for interested students.
7. Overdue follow-ups monitored.
8. Qualified leads converted into CRM records.
9. Management reviews reports.

### 3. Lead Lifecycle

| Stage | Lead Status | Responsible User | Action |
|---|---|---|---|
| Enquiry received | New | CRM User | Create lead |
| Lead assigned | New | CRM Administrator / Manager | Assign counsellor |
| Initial contact | Contacted | Counsellor | Contact student |
| Student interested | Interested | Counsellor | Schedule follow-up |
| Student not interested | Not Interested | Counsellor | Update status |
| Student qualifies | Qualified | Counsellor / Manager | Initiate conversion |

### 4. Detailed Workflow

#### Stage 1 – Lead Creation

**Trigger:** A prospective student submits an enquiry.

**System Action:**
- Create a new record in the Leads module.
- Capture student name, phone, email, course preference and enquiry source.
- Set the initial Lead Status to New.

**Expected Result:** The enquiry is stored centrally.

#### Stage 2 – Lead Assignment

**Trigger:** A new lead is created.

**System Action:**
- Assign the lead to an appropriate counsellor.
- Maintain the counsellor as the Lead Owner.

**Expected Result:** Every active enquiry has an identifiable owner.

#### Stage 3 – Initial Contact

**Trigger:** The assigned counsellor receives the lead.

**User Action:**
- Contact the student.
- Record the interaction.
- Update Lead Status to Contacted.

**Expected Result:** The CRM reflects the latest interaction.

#### Stage 4 – Interest Evaluation

**Trigger:** The student responds to the counsellor.

**Decision:**

**If Interested:**
- Update Lead Status to Interested.
- Create a follow-up task.
- Set a follow-up due date.

**If Not Interested:**
- Update Lead Status to Not Interested.
- Record the reason, where available.
- Close the active follow-up requirement.

**Expected Result:** The enquiry is classified based on the student's response.

#### Stage 5 – Follow-up Management

**Trigger:** A follow-up task is created.

**System Action:**
- Associate the task with the relevant lead.
- Assign the task to the responsible counsellor.
- Maintain the due date and task status.
- Use reminders or notifications where configured.

**Expected Result:** Counsellors can monitor pending follow-ups.

#### Stage 6 – Overdue Follow-up Management

**Trigger:** A follow-up task passes its due date without completion.

**System Action:**
- Identify the overdue task.
- Notify the responsible counsellor or manager, subject to configured functionality.
- Allow an authorised manager to review and reassign the lead when necessary.

**Expected Result:** Overdue enquiries become visible for corrective action.

#### Stage 7 – Lead Qualification and Conversion

**Trigger:** The student meets the institute's qualification criteria.

**User Action:**
- Update the lead's qualification status.
- Review the student information.
- Convert the lead into a Contact and optionally create a Deal.

**Expected Result:** The qualified prospect progresses into the customer-management process.

**Note:** Conversion does not itself confirm admission or payment.

#### Stage 8 – Management Reporting

**Trigger:** Management reviews CRM performance.

**System Action:**
- Generate reports on lead volume and status.
- Review counsellor-wise lead distribution.
- Monitor pending and overdue tasks.
- Review lead conversion performance.

**Expected Result:** Management receives visibility into enquiry operations.

### 5. Business Decision Rules

| Decision | Condition | Action |
|---|---|---|
| Lead assignment | New lead created | Assign counsellor |
| Interest evaluation | Student interested | Schedule follow-up |
| Interest evaluation | Student not interested | Update status |
| Follow-up monitoring | Task overdue | Notify responsible user |
| Counsellor availability | Assigned counsellor unavailable | Manager reviews reassignment |
| Lead qualification | Student meets criteria | Initiate conversion |

### 6. Exception Scenarios

| Scenario | Expected Handling |
|---|---|
| Duplicate enquiry | Check existing student records before creating duplicates |
| Invalid contact details | Correct the information before follow-up |
| Counsellor unavailable | Manager reassigns the lead |
| Student does not respond | Schedule another contact attempt |
| Follow-up missed | Identify overdue task and notify responsible user |
| Student already exists as Contact | Review existing record during lead conversion |

### 7. Workflow Implementation Mapping

| Workflow Stage | Zoho CRM Feature |
|---|---|
| Lead Creation | Leads Module |
| Lead Assignment | Lead Owner / Assignment Rules |
| Contact Tracking | Notes, Calls and Activities |
| Interest Tracking | Lead Status |
| Follow-up Scheduling | Tasks |
| Reminders | Task Reminders / Workflow Rules |
| Reassignment | Lead Owner Update |
| Conversion | Lead Conversion |
| Performance Monitoring | Reports and Dashboards |

### 8. Workflow Validation Criteria

The workflow will be considered successful when:

- New enquiries can be recorded.
- Leads can be assigned to counsellors.
- Counsellors can update enquiry progress.
- Interested students can have follow-up tasks created.
- Overdue tasks can be identified.
- Managers can reassign leads.
- Qualified leads can be converted.
- Management reports reflect the configured CRM data.

### 9. Document Status

**Status: Proposed Workflow – Implementation and testing pending.**

This document describes the intended business workflow. Actual automation and configuration will be validated against the available Zoho CRM features and subscription edition.
