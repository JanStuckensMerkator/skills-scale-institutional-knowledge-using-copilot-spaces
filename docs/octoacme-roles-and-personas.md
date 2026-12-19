# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator improves team flow and delivery predictability by facilitating ceremonies, coaching continuous improvement, and helping the team address impediments.

### Responsibilities and Goals
- Facilitate sprint planning, reviews, retrospectives, and daily coordination
- Protect the team from avoidable interruptions and maintain a sustainable delivery cadence
- Identify recurring blockers, improve team processes, and track flow metrics
- Coach the team on clear commitments, ownership, and incremental delivery
- Help the team improve delivery predictability without taking ownership of business decisions

### Typical Communication and Decision Boundaries
- Regular delivery check-ins with Developers and QA/Testing
- Retrospectives and facilitation notes shared with the Project Manager
- Facilitates team decisions within agreed team agreements
- Recommends process changes but does not independently change scope or commitments

### Interactions and Handoffs
- Partners with the Project Manager on schedules, cross-team dependencies, and impediment trends.
- Works with Developers and QA/Testing to keep work in progress, acceptance criteria, and sprint health visible.
- Escalates persistent resource, priority, or cross-team constraints to the Project Manager and Product Manager.
- Ownership overlaps with the Project Manager on delivery facilitation; the Scrum Master primarily improves team-level flow, while the Project Manager coordinates broader plans and dependencies.

---

## Release Manager

### Role Summary
The Release Manager owns release coordination and readiness so that deployments, rollback plans, communications, and approvals are complete and consistent.

### Responsibilities and Goals
- Coordinate release plans, deployment windows, approvals, and rollback readiness
- Confirm that release notes, monitoring, support readiness, and stakeholder communications are complete
- Track unresolved release risks and help teams define go/no-go criteria
- Maintain a clear audit trail of release decisions and outcomes
- Minimize production disruption and improve repeatable release practices

### Typical Communication and Decision Boundaries
- Release readiness reviews with Developers, QA/Testing, Operations/SRE, and the Project Manager
- Stakeholder announcements and go/no-go updates
- May approve operational release readiness within agreed policy, but does not change product scope or technical implementation
- Escalates unresolved critical defects or security risks before release

### Interactions and Handoffs
- Partners with the Project Manager on timing, communications, and dependencies.
- Receives implementation and deployment evidence from Developers and validation evidence from QA/Testing.
- Coordinates rollback and operational readiness with Operations/SRE/Support.
- Coordinates release scope and customer impact with the Product Manager.
- Ownership overlaps with Developers and Operations on deployment execution; the Release Manager coordinates the process while technical teams execute and support it.

---

## Security Lead / Security Champion

### Role Summary
The Security Lead or Security Champion establishes security expectations, identifies risks, and helps teams incorporate controls throughout delivery rather than only at release.

### Responsibilities and Goals
- Define security requirements and review threats, vulnerabilities, and control gaps
- Support secure design, dependency review, secret handling, and risk-based testing
- Coordinate security findings, remediation priorities, and exception decisions
- Provide clear guidance to teams and track security risks to resolution
- Reduce preventable security exposure and improve secure-by-default practices

### Typical Communication and Decision Boundaries
- Security reviews and risk escalations with Developers and QA/Testing
- Mitigation plans and status updates for the Project Manager
- Can set mandatory security controls and recommend release blockers
- Does not own product prioritization; approved exceptions and residual risk follow the project risk decision process

### Interactions and Handoffs
- Works with Developers to embed threat controls and resolve security findings.
- Works with QA/Testing to ensure appropriate security verification and regression coverage.
- Partners with the Project Manager to record risks, owners, deadlines, and escalation outcomes.
- Advises the Product Manager on security trade-offs that affect scope or customer commitments.
- Escalates critical or unaccepted risks to project sponsors and the designated security leadership; ownership overlaps with QA on validation and Developers on remediation.

---

## UX / Design Lead

### Role Summary
The UX/Design Lead turns customer and business needs into coherent, usable experiences and makes the resulting interaction expectations clear for delivery teams.

### Responsibilities and Goals
- Conduct or synthesize user research and translate needs into flows and prototypes
- Define interaction patterns, accessibility requirements, and design specifications
- Validate usability assumptions and incorporate evidence into decisions
- Maintain design quality and consistency across the product
- Reduce ambiguity and rework while maximizing usability and customer value

### Typical Communication and Decision Boundaries
- Design reviews and acceptance discussions with the Product Manager and Developers
- Usability and experience validation with QA/Testing
- Owns interaction and visual design decisions within approved product direction
- Raises scope or priority conflicts to the Product Manager rather than unilaterally changing product outcomes

### Interactions and Handoffs
- Partners with the Product Manager to connect user and business outcomes to prioritized work.
- Provides flows, specifications, and acceptance details to Developers and clarifies feasibility trade-offs.
- Reviews implemented experiences with QA/Testing and documents defects or deviations.
- Coordinates release communication and usability risks with the Project Manager.
- Ownership overlaps with QA/Testing on experience validation and with the Product Manager on outcome definition; UX owns how the solution works for users.

---

## Operations / SRE / Support Lead

### Role Summary
The Operations, SRE, or Support Lead ensures that delivered services are observable, supportable, resilient, and ready for operational ownership after release.

### Responsibilities and Goals
- Define operational readiness, monitoring, alerting, capacity, and support requirements
- Prepare runbooks, incident ownership, escalation routes, and post-release support
- Review reliability risks and coordinate incident response and root-cause follow-up
- Improve service health and the effectiveness of support handoffs
- Ensure delivery work includes sustainable operational costs and constraints

### Typical Communication and Decision Boundaries
- Operational readiness reviews with Developers, QA/Testing, and the Release Manager
- Incident status and post-incident updates with the Project Manager and stakeholders
- Owns production-operational standards and incident process within agreed policies
- Escalates product or scope changes that affect reliability to the Product Manager and Project Manager

### Interactions and Handoffs
- Partners with Developers on telemetry, capacity, failure modes, and remediation.
- Works with QA/Testing on failure, recovery, and operational acceptance scenarios.
- Provides release and rollback readiness input to the Release Manager.
- Coordinates operational impact and customer communication with the Project Manager and Product Manager.
- Ownership overlaps with the Release Manager during deployment readiness and Developers during incident remediation.

---

## Data / Analytics Lead

### Role Summary
The Data/Analytics Lead defines the measures and evidence used to validate outcomes, guide decisions, and identify follow-up opportunities.

### Responsibilities and Goals
- Define success metrics, baselines, instrumentation, and reporting requirements
- Validate data quality and interpret product outcomes and experiments
- Identify trends and evidence that should influence roadmap or delivery decisions
- Coordinate dashboards and communication of measured results
- Improve the accuracy and timeliness of outcome-based decisions

### Typical Communication and Decision Boundaries
- Metric definitions and experiment plans with the Product Manager
- Instrumentation and event requirements with Developers
- Outcome reviews and evidence summaries with the Project Manager and stakeholders
- Owns analytical methods and data interpretation, but does not set product priorities independently

### Interactions and Handoffs
- Partners with the Product Manager to define success measures and evaluate outcomes.
- Gives Developers and QA/Testing explicit instrumentation and data-quality requirements.
- Provides delivery and outcome evidence to the Project Manager for status, risk, and decision records.
- Works with the UX/Design Lead to interpret customer behavior and validate assumptions.
- Escalates measurement or data-quality gaps that block decisions to the Product Manager and technical owners; ownership overlaps with Product on outcomes and Developers on implementation.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Assign personas based on project needs; a person may represent more than one role, but responsibilities and decisions should remain explicit.
- At project kickoff, confirm named owners for delivery facilitation, release, security, experience, operations, and analytics where applicable.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

