# CampusFix – Campus Technical Issue and Resource Management Portal

CampusFix is a Software Engineering project focused on simplifying the reporting, tracking, and resolution of technical and infrastructural issues within a college campus. It provides a structured approach to managing campus maintenance requests and improving coordination between users, administrators, and technicians.

## Project Objectives

- Centralize campus issue reporting.
- Enable issue tracking and status monitoring.
- Improve coordination between administrators and technicians.
- Prioritize issues based on severity and urgency.
- Maintain issue history and resolution records.
- Improve accountability and transparency in campus maintenance.

## Project Documentation

This repository contains the requirements, UML diagrams, test documents, metrics, and project management documents for CampusFix.

### Requirements

| Document | Description |
|---|---|
| [SRS (IEEE)](SRS_IEEE.pdf) | Scope, functional and non-functional requirements, and specifications. |
| [SRS Analysis Report](CampusFix%20SRS%20Analysis%20Report.pdf) | Analysis of the requirements specification. |

### Design Diagrams

| Document | Description |
|---|---|
| [Use Case Diagram](usecase%20diagram.pdf) | System actors and their interactions. |
| [Activity Diagram](activity%20diagram.pdf) | Workflow of reporting and resolving issues. |
| [Class Diagram](class%20diagram.pdf) | System classes and their relationships. |
| [Sequence Diagram](sequence%20diagram.pdf) | Interactions between users and components over time. |
| [Collaboration Diagram](lab_7%20Collaboration_diagram.pdf) | Object links and numbered messages. |
| [State Diagram](state%20diagram.pdf) | Issue states and transitions. |
| [Component Diagram](component_diagram.pdf) | System components and their dependencies. |

### Testing, Metrics and Project Management

| Document | Description |
|---|---|
| [Unit and Integration Test Cases](CampusFix_Test_Cases.docx) | Unit and integration testing. |
| [Functional and Performance Testing](Lab%2013%20Functional%20%26%20Performance%20Testing%20%E2%80%93%20CampusFix.pdf) | Functional test cases and performance test plan. |
| [Software Metrics Report](Software_Metrics_Report_Complaint_Escalation_System.docx) | Size, effort, and design metrics (based on the earlier Complaint Escalation design). |
| [Agile Workflow](Lab%2014%20Agile%20Workflow%20%26%20Project%20Management%20%E2%80%93%20CampusFix.pdf) | Product backlog, sprint plan, and sprint board. |
| [Final Design Review](Lab%2015%20Final%20Design%20Review%20%26%20Documentation%20%E2%80%93%20CampusFix.pdf) | Traceability matrix and review findings. |

## Main Features

- **Issue Reporting:** Submit issues with description, category, location, priority, and optional image.
- **Issue Tracking:** Monitor the current status of reported issues.
- **Technician Assignment:** Administrators assign verified issues to technicians.
- **Status Management:** Track issues from submission to closure.
- **Notifications:** Notify users about important issue updates.
- **Feedback and Reopening:** Collect feedback and reopen unresolved issues.
- **Dashboard and Analytics:** Support maintenance monitoring and reporting.

## Issue Lifecycle

`Submitted → Acknowledged → Assigned → In Progress → Resolved → Closed`

Additional states include Reopened, Rejected, Cancelled, and Escalated.

## System Actors

- **Student:** Reports issues, tracks progress, and provides feedback.
- **Faculty/Staff:** Reports and tracks campus-related problems.
- **Administrator:** Verifies issues, assigns technicians, and monitors progress.
- **Technician:** Works on assigned issues and updates their status.
- **Management:** Reviews reports and analytics for maintenance planning.

## System Architecture

CampusFix is designed with a three-tier architecture:

1. **Presentation Layer:** React-based user interface.
2. **Application Layer:** Node.js/Express for authentication, issue management, assignments, and notifications.
3. **Database Layer:** MongoDB for users, issues, assignments, attachments, notifications, and status history.

## Future Enhancements

- AI-based issue classification and priority prediction.
- Duplicate issue detection.
- QR-code-based equipment reporting.
- Mobile application support.
- Integration with college ERP systems.

## Project Information

- **Project Name:** CampusFix
- **Domain:** Software Engineering
- **Project Type:** Academic Project

---

This repository documents the requirements, design, and test planning of CampusFix.
