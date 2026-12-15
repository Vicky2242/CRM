# Business Requirements Document (BRD)
## Customer & Lead Management CRM – BrightPath Training Institute

### 1. Document Information

| Item | Details |
|---|---|
| Project Name | Customer & Lead Management CRM |
| Organisation | BrightPath Training Institute |
| CRM Platform | Zoho CRM |
| Document Type | Business Requirements Document |
| Version | 1.0 |
| Status | Draft |
| Project Type | Practice Implementation |

### 2. Project Overview

BrightPath Training Institute receives student enquiries through multiple channels, including its website, phone calls, email and social media.

Currently, managing these enquiries manually can create difficulties in tracking student information, assigning enquiries to counsellors, monitoring follow-up activities and identifying potential admissions.

The institute requires a centralised Customer Relationship Management (CRM) solution to organise student enquiries and improve the overall enquiry management process.

The proposed solution will be implemented using Zoho CRM.

### 3. Business Problem

The following business challenges have been identified:

- Student enquiries are received from multiple sources and may not be maintained in one centralised location.
- Enquiries may remain unassigned or receive delayed responses.
- Counsellors may forget to contact interested students.
- Management cannot easily track the progress of individual enquiries.
- Manual tracking makes it difficult to monitor counsellor performance.
- There is limited visibility into enquiry conversion trends.

### 4. Business Objectives

The project aims to:

1. Centralise student enquiry information.
2. Ensure every new enquiry is assigned to an appropriate counsellor.
3. Track the progress of student enquiries.
4. Improve follow-up management through tasks and reminders.
5. Reduce missed or delayed follow-ups.
6. Provide management with reports on enquiries and conversions.
7. Improve the visibility and consistency of the enquiry management process.

### 5. Stakeholders

| Stakeholder | Responsibility |
|---|---|
| CRM Administrator | Maintains CRM configuration and user access |
| Sales Manager | Monitors enquiries and counsellor performance |
| Counsellor | Contacts students and manages follow-ups |
| Prospective Student | Submits course enquiries |

### 6. Business Requirements

| ID | Requirement | Priority |
|---|---|---|
| BR-01 | The system must maintain student enquiry information centrally. | High |
| BR-02 | The system must capture the source of each enquiry. | High |
| BR-03 | Every new enquiry must have an assigned counsellor. | High |
| BR-04 | Counsellors must be able to update enquiry progress. | High |
| BR-05 | Interested students must have follow-up activities scheduled. | High |
| BR-06 | The system should help identify overdue follow-ups. | High |
| BR-07 | Management should be able to monitor enquiry status. | Medium |
| BR-08 | The system should provide reports on enquiry and conversion performance. | Medium |
| BR-09 | The system should support reassignment of enquiries when a counsellor is unavailable. | Medium |

### 7. Proposed Business Process

The proposed enquiry management process is:

1. A prospective student submits an enquiry.
2. The enquiry is recorded in the CRM.
3. The enquiry is assigned to a counsellor.
4. The counsellor contacts the student.
5. The counsellor updates the enquiry status.
6. If the student is interested, a follow-up activity is scheduled.
7. If the student is not interested, the enquiry is marked accordingly.
8. If a follow-up becomes overdue, the responsible user or manager is notified.
9. Qualified enquiries proceed through the admission process.
10. Management monitors the process using reports and dashboards.

### 8. Business Rules

- Every enquiry should contain sufficient contact information for follow-up.
- Every active enquiry should have an assigned owner.
- Counsellors are responsible for updating enquiry status after contacting students.
- Interested students should have a follow-up date or activity.
- Not Interested enquiries should not remain in the active follow-up pipeline.
- Overdue follow-ups should be visible to the responsible counsellor or manager.
- Reassignment should be performed by an authorised user.

### 9. Expected Business Benefits

- Centralised student enquiry management.
- Improved enquiry ownership and accountability.
- Better follow-up tracking.
- Reduced chances of missing potential admissions.
- Improved visibility into counsellor activities.
- Easier monitoring of enquiry conversion performance.

### 10. Project Scope

**In Scope**

- Lead and contact management.
- Student enquiry information.
- Counsellor assignment.
- Enquiry status tracking.
- Follow-up activities and reminders.
- Workflow automation.
- Reports and dashboards.
- Functional testing and documentation.

**Out of Scope – Initial Phase**

- Online payment processing.
- Learning Management System (LMS).
- Student attendance management.
- Course delivery and examination management.
- External marketing campaign automation.

These features may be considered in future project phases.

### 11. Assumptions and Constraints

- BrightPath Training Institute is a hypothetical organisation used for this practice project.
- Zoho CRM will be used as the primary CRM platform.
- Sample student and counsellor records will be used for testing.
- Actual counsellor assignment and automation capabilities will depend on the available Zoho CRM edition and configuration.
- No real student personal information will be used in the demonstration.

### 12. Success Criteria

The project will be considered functionally successful when:

- A new student enquiry can be recorded successfully.
- An enquiry can be assigned to a counsellor.
- The counsellor can update its status.
- Interested enquiries can have follow-up activities scheduled.
- Overdue follow-ups can be identified.
- Management can view relevant enquiry reports.
- The complete workflow passes the defined functional test cases.

### 13. Document Status

**Status: Draft – Requirements identified, implementation in progress.**

This document represents the initial business requirements for the practice project. Requirements may be refined during implementation and testing.
