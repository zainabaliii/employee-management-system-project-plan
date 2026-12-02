# Employee Management System (EMS): Software Project Plan

A software project management case study for an **Employee Management System**, planned in [OpenPlan](https://openplan-xi.vercel.app/). This repository contains the project plan and its supporting artifacts: Work Breakdown Structure (WBS), Gantt chart, critical path, resource plan (RBS), costing and reports.

---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Objectives](#objectives)
3. [Scope](#scope)
4. [Work Breakdown Structure](#work-breakdown-structure)
5. [Schedule and Milestones](#schedule-and-milestones)
6. [Critical Path](#critical-path)
7. [Resources (RBS)](#resources-rbs)
8. [Cost and Budget](#cost-and-budget)
9. [Assumptions](#assumptions)
10. [Risks and Mitigation](#risks-and-mitigation)
11. [Repository Contents](#repository-contents)
12. [Author](#author)

---

## Project Overview

The Employee Management System (EMS) is a planned web-based application that lets an organization manage its workforce in one place. It replaces manual records and spreadsheets with a centralized system for employee profiles, attendance, leave and payroll, with reports for management.

## Objectives

- Keep all employee records in a single, secure database.
- Automate attendance tracking and leave requests.
- Calculate payroll accurately and on time.
- Give HR and managers reports to support decisions.
- Control access through login and user roles.

## Scope

**In scope**
- Authentication and role-based access
- Employee profile management
- Attendance management
- Leave management
- Payroll processing
- Report generation
- Testing, deployment, user training and documentation

**Out of scope**
- Mobile application
- Biometric device integration
- Recruitment and performance appraisal modules

---

## Work Breakdown Structure

The project has **5 phases, 23 activities and 5 milestones**.

| WBS | Task | Duration | Predecessor |
|---|---|---|---|
| **1.1** | **Requirement Analysis** | 5d | |
| 1.1.1 | Identify Stakeholders | 1d | |
| 1.1.2 | Gather Functional Requirements | 2d | 1.1.1 |
| 1.1.3 | Gather Non-Functional Requirements | 1d | 1.1.1 |
| 1.1.4 | Prepare SRS Document | 2d | 1.1.2, 1.1.3 |
| 1.1.5 | ◆ M1 Requirements Approved | 0d | 1.1.4 |
| **1.2** | **System Design** | 7d | |
| 1.2.1 | Use Case Diagram | 2d | M1 |
| 1.2.2 | Class Diagram | 2d | 1.2.1 |
| 1.2.3 | Database Design | 3d | 1.2.2 |
| 1.2.4 | UI Design | 3d | 1.2.2 |
| 1.2.5 | ◆ M2 Design Completed | 0d | 1.2.3, 1.2.4 |
| **1.3** | **System Development** | 16d | |
| 1.3.1 | Authentication and Role Module | 2d | M2 |
| 1.3.2 | Employee Profile Module | 4d | 1.3.1 |
| 1.3.3 | Attendance Module | 3d | 1.3.2 |
| 1.3.4 | Leave Management Module | 3d | 1.3.2 |
| 1.3.5 | Payroll Module | 4d | 1.3.3, 1.3.4 |
| 1.3.6 | Report Generation Module | 3d | 1.3.5 |
| 1.3.7 | ◆ M3 Development Completed | 0d | 1.3.6 |
| **1.4** | **System Testing** | 12d | |
| 1.4.1 | Unit Testing | 2d | M3 |
| 1.4.2 | Integration Testing | 3d | 1.4.1 |
| 1.4.3 | Perform System Testing | 3d | 1.4.2 |
| 1.4.4 | User Acceptance Testing | 2d | 1.4.3 |
| 1.4.5 | Bug Fixing | 2d | 1.4.4 |
| 1.4.6 | ◆ M4 Testing Completed | 0d | 1.4.5 |
| **1.5** | **Deployment** | 7d | |
| 1.5.1 | Prepare Deployment Environment | 1d | 1.4.3 |
| 1.5.2 | Deploy Application | 1d | M4, 1.5.1 |
| 1.5.3 | User Training | 2d | 1.5.2 |
| 1.5.4 | Final Documentation | 2d | 1.5.2 |
| 1.5.5 | ◆ M5 System Deployed | 0d | 1.5.3, 1.5.4 |

All dependencies are **Finish-to-Start**.

## Schedule and Milestones

| Item | Value |
|---|---|
| Start | Mon 2 Nov 2026 |
| Finish | Wed 30 Dec 2026 |
| Duration | 43 working days |
| Calendar | Monday to Friday, 8 hours per day, no holidays |

| Milestone | Date |
|---|---|
| M1 Requirements Approved | 6 Nov 2026 |
| M2 Design Completed | 17 Nov 2026 |
| M3 Development Completed | 9 Dec 2026 |
| M4 Testing Completed | 25 Dec 2026 |
| M5 System Deployed | 30 Dec 2026 |

**Parallel work:** Functional and Non-Functional Requirements, Database and UI Design, Attendance and Leave modules, and Prepare Deployment Environment alongside testing.

## Critical Path

The longest chain of dependent tasks sets the 43-day duration:

Identify Stakeholders → Gather Functional Requirements → Prepare SRS Document → Use Case Diagram → Class Diagram → Database Design and UI Design → Authentication and Role Module → Employee Profile Module → Attendance and Leave Modules → Payroll Module → Report Generation Module → Unit Testing → Integration Testing → System Testing → User Acceptance Testing → Bug Fixing → Deploy Application → User Training and Final Documentation → M5

**Tasks with slack (not critical)**
- Gather Non-Functional Requirements: 1 day
- Prepare Deployment Environment: 3 days

---

## Resources (RBS)

**Team (11 people)**

| Resource | Role | Reports to | Rate (Rs./hour) |
|---|---|---|---|
| Project Manager | Project Manager | none | 2,500 |
| Business Analyst | Requirements | Project Manager | 1,500 |
| System Analyst | Analysis and Design | Project Manager | 1,800 |
| Database Designer | Database | System Analyst | 1,600 |
| UI Designer | UI/UX | System Analyst | 1,400 |
| Developer 1 | Lead Developer | Project Manager | 2,000 |
| Developer 2 | Developer | Developer 1 | 1,500 |
| QA Tester | Testing | Project Manager | 1,200 |
| DevOps Engineer | Deployment | Project Manager | 1,600 |
| Trainer | Training | Project Manager | 1,000 |
| Technical Writer | Documentation | Project Manager | 1,000 |

**Materials**

| Resource | Cost (Rs.) | Assigned to |
|---|---|---|
| Test Server | 50,000 | Prepare Deployment Environment |
| Software Licences and Tools | 30,000 | Authentication and Role Module |
| Training Room and Materials | 10,000 | User Training |

Total effort: **424 working hours** of labour.

## Cost and Budget

| Item | Amount (Rs.) |
|---|---|
| Labour (rate × hours) | 661,600 |
| Test server | 50,000 |
| Software licences and tools | 30,000 |
| Training room and materials | 10,000 |
| **Planned cost (OpenPlan total)** | **751,600** |

| Phase | Cost (Rs.) |
|---|---|
| 1.1 Requirement Analysis | 82,400 |
| 1.2 System Design | 129,600 |
| 1.3 System Development | 294,000 |
| 1.4 System Testing | 128,000 |
| 1.5 Deployment | 117,600 |

Costs are calculated as hourly rate × hours worked (8 hours per working day).

**Budget summary**

| Item | Amount (Rs.) |
|---|---|
| Planned cost (OpenPlan total) | 751,600 |
| Contingency reserve (10%) | 75,160 |
| **Total with contingency** | **826,760** |
| **Approved project budget** | **1,000,000** |
| Remaining balance | 173,240 |

The planned cost is **75.2%** of the approved budget. With the contingency included, the plan uses **82.7%**, so it stays within budget. The contingency reserve is a planning allowance and is not included in the OpenPlan task costs.

## Assumptions

- Working days are Monday to Friday, 8 hours per day, with no holidays.
- One resource is assigned to each task, so there is no overtime.
- Rates and material costs are estimates.
- Requirements stay stable after the SRS is approved (M1).

## Risks and Mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| Requirements change after approval | Redesign and rework | Formal sign-off at M1, change control |
| Delay on a critical task | Whole project slips | Monitor critical tasks, keep a contingency reserve |
| Payroll calculation errors | Wrong salaries | Thorough unit and acceptance testing |
| Data security issues | Employee data exposure | Role-based access, encrypted passwords |
| Late user training | Poor adoption | Schedule training early, prepare documentation |

---

## Repository Contents

```
.
├── README.md
├── EMS_Project_Plan.openplan      # OpenPlan project file
├── EMS_WBS.png                    # WBS chart
├── EMS_Gantt_Chart.png            # Gantt chart (dependencies, milestones)
├── EMS_Critical_Path.png          # Critical path view
├── EMS_Team_Chart.png             # Team chart (RBS)
├── EMS_Resource_Usage.png         # Resource usage
└── reports/                       # Exported schedule, resource and cost reports
```


## Author

**Zainab Ali**
Ziauddin University
Course: Software Architecture and Design
