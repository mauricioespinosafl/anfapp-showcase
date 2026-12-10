
# ANFAPP 2.0 — Football Management Platform

### SportsTech | Backend Engineering | Software Architecture

ANFAPP is a proprietary software project focused on the digital management of football competitions, sports organizations and administrative workflows.

The project addresses the challenges of organizing complex sports operations through structured data, consistent business rules and maintainable software architecture.

**Role:** Software Developer & Technical Designer  
**Project status:** Under active development and stabilization  
**Source code:** Private

---

## Project Overview

ANFAPP is designed to centralize football competition management and reduce the complexity associated with sports administration.

The project focuses on building a structured digital environment where competition information, organizational processes and sports-related business rules can be managed consistently.

ANFAPP 2.0 represents an evolution of the original application, with an increased focus on backend architecture, data integrity, maintainability and structured software development.

## Functional Scope

The platform's functional scope includes:

- Football competition management.
- Sports organization management.
- Team-related administrative processes.
- Competition configuration.
- Management of sports-related information.
- Business rule validation.
- Structured administrative workflows.

These capabilities are being developed and refined incrementally as part of the project's ongoing evolution.

---

## Technology Stack

### Backend

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### Database & Development

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)

---

## High-Level Architecture

ANFAPP follows a layered architectural approach that separates the user interface, application services, business rules and data persistence.

```mermaid
flowchart TD
    A[Sports Organizations] --> C[Web Application]
    B[Administrative Users] --> C

    C --> D[React / TypeScript]
    D -->|API| E[NestJS Backend]

    E --> F[Competition Management]
    E --> G[Business Rule Validation]
    E --> H[Administrative Workflows]

    F --> I[Data Persistence]
    G --> I
    H --> I

    I --> J[PostgreSQL]

    classDef frontend fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef backend fill:#be123c,color:#fff,stroke:#9f1239
    classDef domain fill:#475569,color:#fff,stroke:#334155
    classDef database fill:#336791,color:#fff,stroke:#234b68

    class C,D frontend
    class E backend
    class F,G,H,I domain
    class J database
```

This diagram represents a simplified conceptual architecture. Internal modules, detailed business rules and proprietary implementation details are intentionally excluded.

---

## Engineering Challenges

### Complex Business Rules

Sports competition management involves relationships and constraints that require consistent validation and careful domain modeling.

The project focuses on organizing these responsibilities within maintainable application services.

### Data Integrity

Designing structured relationships between sports-related entities while maintaining consistency across administrative and competition workflows.

### Backend Architecture

Separating application responsibilities, business logic and persistence to support incremental development and future maintenance.

### Software Evolution

Managing the transition from an earlier application baseline toward a more structured and maintainable software architecture.

### Technical Stabilization

Identifying inconsistencies, reviewing existing implementations and establishing reliable technical baselines before introducing additional functionality.

---

## Spec-Driven Development

ANFAPP 2.0 incorporates a spec-driven development approach to organize software evolution.

The development process emphasizes:

- Requirements analysis.
- Functional and technical specifications.
- Implementation planning.
- Incremental development.
- Technical validation.
- Traceability between requirements and implementation.
- Controlled changes and branch-based workflows.

AI-assisted engineering tools are used to support analysis, planning, implementation and technical review under human supervision.

Internal specifications, agent configurations and development instructions remain private.

## My Responsibilities

My responsibilities within ANFAPP include:

- Software architecture and technical planning.
- Backend development with NestJS.
- Frontend development and integration.
- Database modeling and data management.
- Business rule analysis and implementation.
- Requirements analysis and technical documentation.
- Application stabilization.
- Technical validation and version control.
- Coordination of AI-assisted development workflows.

---

## Software Engineering Practices

| Practice | Purpose |
| --- | --- |
| Modular architecture | Organize application responsibilities |
| Typed development | Improve interface consistency |
| Domain modeling | Represent sports-related business concepts |
| Spec-driven development | Connect requirements with implementation |
| Branch-based workflows | Isolate and control software changes |
| Technical validation | Identify inconsistencies and regressions |
| Documentation | Support maintainability and project continuity |

## Current Project Status

ANFAPP 2.0 is currently undergoing incremental development and technical stabilization.

The current focus is on competition-related functionality, backend consistency, data integrity and maintaining a structured development baseline.

The project is not presented as a finished or production-certified application.

## Project Demonstrations

Selected screenshots, functional demonstrations and additional architectural material may be incorporated into this showcase as development progresses.

---

## About This Repository

This repository is a public technical case study created for professional portfolio purposes.

It presents the project's objectives, engineering approach, technology stack and selected architectural concepts.

The original application source code, internal specifications, development methodology and proprietary business rules are maintained in private repositories.

## Intellectual Property

ANFAPP is a proprietary software project.

All rights to the original software and proprietary materials are reserved by their respective rights holders.

This showcase does not grant a license to the original application or its internal implementation.

---

## Author

**Mauricio Espinosa**

Software Engineer | Backend & Full Stack Developer  
Founder of Kriterial SpA

- [GitHub Profile](https://github.com/mauricioespinosafl)
- [GitLab Profile](https://gitlab.com/mauricioespinosafl)
