# Data Fields & Configuration Specification
## Customer & Lead Management CRM – BrightPath Training Institute

### 1. Purpose

This document defines the data fields required to manage student enquiries and admission opportunities in Zoho CRM.

It identifies standard fields that should be reused and additional custom fields that may be required.

### 2. Leads Module

The Leads module stores prospective student enquiries.

| Field | Type | Standard / Custom | Purpose |
|---|---|---|---|
| First Name | Single Line | Standard | Student first name |
| Last Name | Single Line | Standard | Student last name |
| Email | Email | Standard | Student email |
| Phone | Phone | Standard | Student contact number |
| Lead Source | Picklist | Standard | Enquiry channel |
| Lead Status | Picklist | Standard | Enquiry progress |
| Lead Owner | User Lookup | Standard | Assigned counsellor |
| Course Interested | Picklist | Custom | Course selected by student |
| Follow-up Required | Checkbox | Custom | Indicates whether follow-up is required |
| Not Interested Reason | Picklist | Custom | Reason for declining, if applicable |

### 3. Proposed Picklist Values

#### Lead Source

- Website
- Phone
- Email
- Social Media
- Walk-in
- Referral

#### Lead Status

- New
- Contacted
- Interested
- Not Interested
- Qualified

Final values must be checked against the existing Zoho CRM picklist and conversion behaviour before configuration.

#### Course Interested

- Java Full Stack Development
- Python Development
- Web Development
- Data Analytics
- Cloud Computing

#### Not Interested Reason

- Course Fee
- Course Schedule
- Joined Another Institute
- Not Interested
- Other

### 4. Contacts Module

The Contacts module stores student or customer information after lead conversion.

| Field | Type | Standard / Custom | Purpose |
|---|---|---|---|
| First Name | Single Line | Standard | Student first name |
| Last Name | Single Line | Standard | Student last name |
| Email | Email | Standard | Student email |
| Phone | Phone | Standard | Contact number |
| Account Name | Lookup | Standard | Associated organisation, if applicable |

Additional student-specific information can be added later if the business requires it.

### 5. Deals Module

The Deals module represents a potential admission opportunity.

| Field | Type | Standard / Custom | Purpose |
|---|---|---|---|
| Deal Name | Single Line | Standard | Admission opportunity name |
| Contact Name | Lookup | Standard | Associated student |
| Stage | Picklist | Standard | Admission opportunity progress |
| Amount | Currency | Standard | Expected course value |
| Closing Date | Date | Standard | Expected decision date |
| Owner | User Lookup | Standard | Responsible counsellor |

Proposed Deal Stages:

- Qualification
- Course Discussion
- Fee Discussion
- Admission Pending
- Closed Won
- Closed Lost

These stages are proposed for the practice scenario and will be validated during configuration.

### 6. Tasks and Activities

Tasks are used to track counsellor follow-up activities.

| Field | Type | Purpose |
|---|---|---|
| Subject | Text / Picklist | Follow-up activity name |
| Due Date | Date | Scheduled follow-up date |
| Status | Picklist | Task progress |
| Priority | Picklist | Task importance |
| Owner | User Lookup | Responsible counsellor |
| Related To | Record Association | Associated Lead or Contact |

### 7. Field Validation Requirements

- Last Name should be populated because Zoho's Leads module requires it.
- Phone and email should contain valid contact information where provided.
- Course Interested should use predefined values.
- Lead Status should follow the approved enquiry lifecycle.
- Active leads should have an assigned owner.
- Follow-up tasks should have a due date and responsible owner.

### 8. Configuration Guidelines

1. Inspect standard Zoho fields before creating custom fields.
2. Avoid duplicate fields with similar purposes.
3. Use picklists for predefined business values.
4. Use checkbox fields only for simple true/false requirements.
5. Use lookup fields for relationships between CRM records.
6. Configure mandatory fields according to actual business needs.
7. Verify field permissions and visibility for each user role.

### 9. Implementation Validation

The configuration will be validated by checking:

- Whether all required standard fields are available.
- Whether custom fields can be created successfully.
- Whether picklist values are displayed correctly.
- Whether required-field validation works.
- Whether records can be saved and updated.
- Whether relevant data is preserved during lead conversion.

### 10. Document Status

**Status: Proposed Configuration – Actual Zoho field availability and configuration pending validation.**
