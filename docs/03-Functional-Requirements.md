# Functional Requirements Document (FRD)
## Customer & Lead Management CRM – BrightPath Training Institute

### 1. Document Information

| Item | Details |
|---|---|
| Project Name | Customer & Lead Management CRM |
| Organisation | BrightPath Training Institute |
| CRM Platform | Zoho CRM |
| Document Type | Functional Requirements Document |
| Version | 1.0 |
| Status | Draft |
| Reference Document | Business Requirements Document |

### 2. Purpose

This document defines the functional behaviour and configuration requirements of the proposed CRM solution.

It describes how Zoho CRM should manage student enquiries, assign counsellors, track enquiry progress, schedule follow-ups, automate notifications and generate management reports.

### 3. System Overview

The proposed solution will use Zoho CRM as the central platform for managing student enquiries.

The primary CRM modules and features involved are:

- Leads
- Contacts
- Deals
- Tasks and Activities
- Workflow Rules
- Assignment Rules
- Reports and Dashboards

### 4. User Roles

| User Role | System Responsibility |
|---|---|
| CRM Administrator | Configure modules, fields, workflows and user permissions |
| Sales Manager | Monitor leads, manage assignments and review reports |
| Counsellor | Manage assigned leads, update statuses and schedule follow-ups |

### 5. Functional Requirements

#### FR-01: Lead Creation

**Description:** The system must allow users to create a new student enquiry.

**Proposed configuration:**
- Zoho CRM Leads module.
- Standard fields: First Name, Last Name, Email, Phone, Lead Source and Lead Status.
- Custom field: Course Interested.

**Expected behaviour:** A new enquiry must be saved as a Lead with the available student information.

#### FR-02: Lead Assignment

**Description:** The system must support assigning incoming enquiries to counsellors.

**Proposed configuration:**
- Lead Owner field.
- Lead Assignment Rules, where supported by the selected Zoho edition and configuration.

**Expected behaviour:** Each active enquiry should have an assigned counsellor responsible for contacting the student.

#### FR-03: Lead Status Management

**Description:** Counsellors must be able to update the progress of student enquiries.

**Proposed status values:**
- New
- Contacted
- Interested
- Not Interested
- Qualified

**Expected behaviour:** The lead status must reflect the latest enquiry progress.

*Note: Status values will be reviewed against Zoho's standard conversion process before implementation.*

#### FR-04: Follow-up Activity Management

**Description:** Counsellors must be able to schedule follow-up activities for interested students.

**Proposed configuration:**
- Zoho Tasks and Activities.
- Task subject, due date, owner and status.

**Expected behaviour:** Counsellors should be able to create and track follow-up tasks for individual student enquiries.

#### FR-05: Follow-up Reminders

**Description:** The system should help counsellors identify upcoming and overdue follow-ups.

**Proposed configuration:**
- Task due dates.
- Task reminders and notifications.
- Workflow automation where applicable.

**Expected behaviour:** The responsible counsellor should receive reminders for scheduled follow-ups, subject to the available CRM features and settings.

#### FR-06: Lead Reassignment

**Description:** An authorised manager should be able to reassign enquiries when a counsellor is unavailable.

**Proposed configuration:**
- Lead Owner field.
- User permissions.
- Manager-controlled reassignment process.

**Expected behaviour:** Reassigned leads must reflect the new owner so that responsibility is clear.

#### FR-07: Lead Conversion

**Description:** Qualified student enquiries should be convertible into appropriate CRM records.

**Proposed configuration:**
- Zoho Lead Conversion.
- Contact creation or association.
- Deal creation when an admission opportunity needs to be tracked.

**Expected behaviour:** Qualified leads can be converted without unnecessarily duplicating existing contact or account records.

**Business clarification:** Lead conversion represents progression from prospect to customer-management records. It does not automatically confirm course admission.

#### FR-08: Reports and Dashboards

**Description:** Management should be able to monitor enquiry activity and performance.

**Proposed reports:**
- Total enquiries received.
- Leads grouped by status.
- Leads grouped by enquiry source.
- Counsellor-wise lead distribution.
- Pending and overdue follow-up tasks.
- Lead conversion performance.

**Expected behaviour:** Managers should be able to review relevant CRM data using reports and dashboards.

### 6. Data Field Specification

| Field Name | Field Type | Module | Purpose |
|---|---|---|---|
| First Name | Text | Leads | Student first name |
| Last Name | Text | Leads | Student last name |
| Email | Email | Leads | Student email |
| Phone | Phone | Leads | Contact number |
| Lead Source | Picklist | Leads | Enquiry source |
| Lead Status | Picklist | Leads | Enquiry progress |
| Lead Owner | User/Owner | Leads | Assigned counsellor |
| Course Interested | Picklist | Leads | Requested course |
| Follow-up Date | Date | Leads | Planned follow-up date, if required |

**Note:** Standard Zoho fields should be reused wherever possible. Custom fields should only be added when the required information is not already available.

### 7. Validation Requirements

- Student contact information should be captured accurately.
- Phone and email fields should follow their supported field validation.
- Required fields should be configured according to the business process.
- Lead status must use approved picklist values.
- Lead ownership should be maintained for active enquiries.
- Follow-up activities should have an appropriate due date and owner.

### 8. Business Workflow Mapping

| Business Event | System Action | Expected Result |
|---|---|---|
| New enquiry received | Create Lead | Student enquiry is recorded |
| Lead created | Assign Lead Owner | Counsellor responsibility is established |
| Student contacted | Update Lead Status | Enquiry progress is tracked |
| Student interested | Create follow-up task | Next interaction is scheduled |
| Follow-up overdue | Trigger reminder or notification | Counsellor can take action |
| Student not interested | Update Lead Status | Enquiry is marked accordingly |
| Student qualifies | Convert Lead | Contact and optional Deal records are created |

### 9. Non-Functional Considerations

- **Usability:** The CRM should be easy for counsellors to operate.
- **Access Control:** Users should only have permissions appropriate to their roles.
- **Data Integrity:** Student information should be maintained consistently.
- **Maintainability:** Fields and workflows should be documented for future updates.
- **Scalability:** The configuration should support an increase in student enquiries.

### 10. Functional Acceptance Criteria

The implementation will be accepted when:

1. Users can create and save student enquiries.
2. Lead ownership can be assigned and updated.
3. Counsellors can update enquiry statuses.
4. Follow-up tasks can be created and tracked.
5. Reminder functionality works as configured.
6. Managers can reassign leads.
7. Qualified leads can be converted appropriately.
8. Reports display the expected enquiry information.

### 11. Dependencies and Constraints

- Availability of Zoho CRM features depends on the subscription edition.
- Workflow and assignment capabilities must be verified in the actual account.
- User roles and permissions must be configured before role-based testing.
- The implementation will use fictional student data.
- The exact field configuration may be refined during implementation.

### 12. Document Status

**Status: Draft – Functional requirements identified; configuration and validation pending.**

This document will be updated as the actual Zoho CRM implementation progresses.
