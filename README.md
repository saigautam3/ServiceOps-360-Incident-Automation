<div align="center">

# ServiceOps 360

### Enterprise ITSM Incident Management & Workflow Automation Platform

A ServiceNow-based application designed to streamline incident operations through structured incident management, priority-based routing, support-team coordination, and workflow automation.

<br>

![ServiceNow](https://img.shields.io/badge/Platform-ServiceNow-0A8A8A?style=for-the-badge&logo=servicenow&logoColor=white)
![ITSM](https://img.shields.io/badge/Domain-ITSM-245B78?style=for-the-badge)
![Automation](https://img.shields.io/badge/Workflow-Flow%20Designer-5B6DAA?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/Language-JavaScript-F0DB4F?style=for-the-badge&logo=javascript&logoColor=222222)

</div>

---

## Overview

**ServiceOps 360** is an IT Service Management (ITSM) project developed on the ServiceNow platform. It focuses on organizing incident operations in one application, helping support teams manage incidents, coordinate assignments, and follow a structured incident lifecycle.

The application brings together incident records, support-team information, incident tasks, priority-based routing, and automation capabilities. Its workspace-oriented interface is intended to provide a centralized view of operational activity and quick access to common incident-management actions.

## Project Objectives

- Build a centralized application for IT incident operations.
- Organize incident records with clear priority and status information.
- Support priority-based routing to appropriate support teams.
- Coordinate incident work through incident task records.
- Use Flow Designer to automate defined parts of the incident workflow.
- Apply role-based access and Access Control Lists (ACLs) to protect application data and operations.
- Present operational information through a dedicated ServiceOps workspace.

## Key Features

| Feature | Description |
|---|---|
| Incident Management | Create, maintain, and track incident records through the application. |
| Priority-Based Routing | Use incident priority as an input for routing work to the appropriate support team. |
| Support Team Management | Maintain support-team information used by incident operations. |
| Workflow Automation | Use ServiceNow Flow Designer to automate configured incident-process steps. |
| Incident Task Management | Organize related operational work through incident task records. |
| ServiceOps Workspace | Provide a centralized interface with dashboard information and quick actions. |
| Role-Based Access | Separate access according to assigned application roles. |
| ACL Security | Apply access controls to supported table and record operations. |

## Application Modules

### 1. Incident Management

The incident-management module is the core of ServiceOps 360. It provides a structured way to create and maintain incident records, including information needed by support teams to understand and process reported issues.

### 2. Priority-Based Routing

Incidents can be handled according to their assigned priority. The routing design uses priority as a key factor in directing incidents to relevant support teams, supporting a more organized allocation of operational work.

### 3. Support Team Management

The application includes a support-team component to organize the teams involved in incident handling. This information supports the routing and coordination of incident work.

### 4. Incident Task Management

Incident task records provide a way to organize work associated with incident operations. They help represent follow-up activities and work items that contribute to incident resolution.

### 5. Workflow Automation

ServiceNow Flow Designer is used for configured workflow automation. The intention is to reduce repetitive manual steps and provide a consistent process for the workflow stages implemented in the application.

### 6. ServiceOps Workspace

The ServiceOps workspace acts as the central interface for the application. It brings operational information and quick actions together so users can access common areas of the application from one place.

## Conceptual Application Architecture

The following diagram presents the high-level logical structure of the application. It is a conceptual view of the project components rather than a platform-generated architecture export.

```mermaid
flowchart TD
    A[ServiceOps Workspace] --> B[Incident Management]
    A --> C[Support Team Management]
    A --> D[Incident Task Management]

    B --> E[Priority-Based Routing]
    E --> C

    B --> F[Flow Designer]
    F --> G[Automated Workflow Steps]

    H[Roles and ACLs] -. Access control .-> A
    H -. Data protection .-> B
    H -. Data protection .-> C
    H -. Data protection .-> D
```

## Incident Management Workflow

The application is designed around a structured incident-handling process:

1. **Incident creation** – An incident is recorded in the application.
2. **Priority assessment** – The incident is categorized using its assigned priority.
3. **Team routing** – The routing logic uses priority to direct work to the relevant support team.
4. **Task coordination** – Related incident tasks can be used to organize operational work.
5. **Workflow execution** – Configured Flow Designer automation supports defined process steps.
6. **Incident tracking** – Incident information can be maintained as work progresses through its lifecycle.

*The exact transitions and automation actions depend on the workflow configuration in the ServiceNow instance.*

## Security and Access Control

Security is an important part of the application design.

- **Role-based access control (RBAC):** Application roles are used to distinguish access for different support responsibilities.
- **Access Control Lists (ACLs):** ACL rules are used to govern permitted operations on protected application data.
- **Controlled operations:** Access can be restricted for supported create, read, write, and delete operations according to the configured roles and ACL rules.

The effective permissions should always be validated in the target ServiceNow instance with representative user accounts.

## Technology Stack

| Technology | Usage |
|---|---|
| ServiceNow Platform | Application platform and ITSM foundation |
| ServiceNow Studio | Scoped application development |
| Flow Designer | Workflow automation |
| JavaScript | Client-side and server-side application logic |
| GlideRecord | Server-side record access and data operations |
| GlideAjax | Client-to-server communication where configured |
| UI Page / HTML / CSS | Workspace interface and presentation |
| Roles and ACLs | Application authorization and data access control |

## Project Structure

The application is organized around its ServiceNow components. The exact names and layout may vary based on the update sets and scoped application configuration.

```text
ServiceOps 360
│
├── ServiceOps Workspace
│   ├── Dashboard and operational information
│   └── Quick actions
│
├── Incident Management
│   └── Custom incident records
│
├── Support Team Management
│   └── Support team records
│
├── Incident Task Management
│   └── Related incident task records
│
├── Workflow Automation
│   └── Flow Designer flows
│
└── Security
    ├── Application roles
    └── Access Control Lists (ACLs)
```

## Development Focus

This project demonstrates practical work with:

- Building a scoped application in ServiceNow.
- Designing custom application data structures.
- Working with incident and task records.
- Implementing server-side logic with GlideRecord.
- Connecting client-side interactions to server-side functionality with GlideAjax where required.
- Configuring workflow automation with Flow Designer.
- Applying roles and ACLs to application data.
- Developing a dedicated application interface using web technologies.

## Validation Notes

The repository documentation describes the intended application structure and implemented project components. Before treating the application as production-ready, validate the complete workflow in the target instance, including:

- Dashboard values and record lists against live instance data.
- All workspace quick actions and their navigation.
- Incident creation, updates, routing, and task handling.
- Flow Designer execution for the configured scenarios.
- Role and ACL behavior using representative user accounts.
- XML/UI Page validation and end-to-end behavior.

## Future Improvements

Potential areas for further enhancement include:

- Completing end-to-end validation of all application workflows.
- Improving operational reporting and dashboard data visibility.
- Expanding automated test scenarios for routing and access controls.
- Refining workspace usability and responsive behavior.
- Adding further operational insights as the application requirements evolve.

## About the Project

ServiceOps 360 was developed as a hands-on ServiceNow project to explore ITSM application development, incident operations, workflow automation, and platform security. It brings together core ServiceNow development concepts in a single application-focused project.

---

<div align="center">

**ServiceOps 360**  
*Bringing incident operations, workflow automation, and support coordination together.*

</div>
