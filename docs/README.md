# OctoAcme Project Management Docs

Welcome to OctoAcme's project management documentation. This README provides a high-level overview of OctoAcme's project management processes and offers quick links to all available process documentation.

## Overview of Project Management Processes

OctoAcme follows a structured, iterative five-phase project lifecycle designed to maximize customer value and operational efficiency. Our approach is grounded in five core principles:

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has a named Project Manager (PM) and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

### Project Lifecycle

1. **Initiation**: Validate business needs, align stakeholders, and create a one-pager with problem statement, goals, success metrics, and timeline
2. **Planning**: Break work into shippable increments, prioritize the backlog with acceptance criteria, estimate scope, and identify dependencies
3. **Execution**: Deliver iteratively using project boards, conduct daily standups and weekly syncs, maintain small PRs with automated testing
4. **Release**: Execute pre-release checklists, conduct smoke testing, deploy to production, and follow rollback procedures if needed
5. **Close & Retrospective**: Capture learnings, track action items, and drive continuous improvement

### Key Roles

- **Project Manager (PM)**: Coordinates delivery, manages schedules, risks, and communications
- **Product Manager (PdM)**: Defines outcomes, prioritizes backlog, and measures success
- **Developers**: Implement features, collaborate on design, and ensure quality
- **QA/Testing**: Validates quality and acceptance criteria
- **Stakeholders**: Provide inputs and approvals

### Communication & Governance

- **Daily standups** (15 min): Focus on progress, blockers, and dependencies
- **Weekly delivery syncs**: Show progress, updates, and flagged risks
- **Monthly stakeholder updates**: High-level status and decisions
- **Risk escalation**: Three-level path (team → PM → Product Lead → Sponsor)

### Quality & Risk Management

- Unit tests for new logic; integration and end-to-end smoke tests for critical flows
- Security scanning in CI before PRs are approved
- Formal Risk Register tracking ID, description, impact, likelihood, owner, and mitigation
- Transparent communication of risks and blockers in weekly status updates

## Process Documents

Quick links to all OctoAcme project management process documentation:

- **[Project Management Overview](octoacme-project-management-overview.md)** — Introduction to OctoAcme's approach, roles, and key artifacts
- **[Project Initiation Guide](octoacme-project-initiation.md)** — Steps to validate and authorize work, align stakeholders, and create a lightweight plan
- **[Project Planning](octoacme-project-planning.md)** — Turning an approved initiative into an actionable plan and backlog for delivery
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Day-to-day execution, team rhythm, workflows, and quality standards
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Identifying, managing, and communicating risks and dependencies
- **[Release & Deployment Guide](octoacme-release-and-deployment.md)** — Standardized release types, pre-release requirements, and deployment checklists
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Capturing learnings and converting them into actionable improvements
- **[Roles and Personas](octoacme-roles-and-personas.md)** — Detailed definitions of typical roles and responsibilities

## Getting Started

**New to OctoAcme?**

1. Start with the [Project Management Overview](octoacme-project-management-overview.md) for a concise introduction
2. Use the [Project Initiation Guide](octoacme-project-initiation.md) when starting a new project
3. Reference the [Roles and Personas](octoacme-roles-and-personas.md) to understand your responsibilities

**Starting a new project?**

1. Follow the [Project Initiation Guide](octoacme-project-initiation.md) to create your Project One-pager
2. Use the [Project Planning](octoacme-project-planning.md) document to build your backlog and timeline
3. Reference [Execution & Tracking](octoacme-execution-and-tracking.md) during delivery
4. Review [Risk Management & Communication](octoacme-risks-and-communication.md) throughout the project lifecycle

## Using These Docs in Your Projects

- Keep the Project Charter updated in your project repo
- Add process-specific docs into `.copilot/` if you want Copilot Spaces to use them as context
- Use issue templates (in `.github/ISSUE_TEMPLATE/`) to request updates or additions to process documentation
- Share these docs with your team during onboarding and project kickoffs

---

**Questions or feedback?** Open an issue with the ["Process Doc Update"](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template to suggest improvements or new content.
