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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure deployments are planned, communicated, and recoverable.

### Responsibilities
- Coordinate release windows, deployment steps, and stakeholder communications
- Confirm acceptance criteria, passing CI and security checks, release notes, smoke tests, and rollback plans
- Record and coordinate release dependencies and operational handoffs
- Track post-release verification and ensure follow-up work is assigned

### Goals
- Deliver reliable releases with minimal disruption
- Make release readiness and go/no-go decisions transparent
- Ensure rollback and mitigation options are prepared before deployment

### Typical Communication
- Release planning and readiness reviews
- Deployment announcements and status updates
- Handoff summaries for Operations, Support, and stakeholders

### Interactions with Existing Roles
- With the Project Manager to align schedules, dependencies, and release risks.
- With Developers to confirm implementation and rollback readiness.
- With Product Managers to communicate scope and customer impact.

---

## QA and Testing Leads

### Role Summary
QA and Testing Leads define and coordinate the quality strategy that validates delivered work against product and technical expectations.

### Responsibilities
- Develop test plans and identify unit, integration, end-to-end, and manual test coverage
- Coordinate acceptance validation and quality gates
- Manage defect triage and communicate quality risks
- Recommend process improvements based on testing outcomes

### Goals
- Prevent defects from reaching production
- Provide clear, repeatable evidence that acceptance criteria are met
- Improve testability and release confidence

### Typical Communication
- Test planning and acceptance reviews
- Defect triage and quality status reports
- Recommendations for automation and quality improvements

### Interactions with Existing Roles
- With Product Managers to clarify acceptance criteria and customer risk.
- With Developers to improve testability, reproduce defects, and validate fixes.
- With Project Managers to surface quality risks and plan quality work.

---

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators improve team flow by facilitating ceremonies, promoting collaboration, and removing delivery impediments.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Help the team identify and remove blockers
- Coach teams on iterative delivery and clear working agreements
- Track follow-up actions from retrospectives and team decisions

### Goals
- Maintain predictable delivery flow
- Increase team participation and psychological safety
- Continuously reduce impediments and cycle time

### Typical Communication
- Ceremonies and team working sessions
- Impediment and improvement tracking
- Retrospective summaries and follow-up reviews

### Interactions with Existing Roles
- With the Project Manager to coordinate cross-team dependencies and delivery risks.
- With Product Managers to improve backlog readiness and prioritization discussions.
- With Developers and QA to support capacity planning, flow, and continuous improvement.

---

## Operations and Support Leads

### Role Summary
Operations and Support Leads represent production readiness, operational monitoring, user support, and incident response needs.

### Responsibilities
- Review operational readiness, observability, supportability, and capacity
- Coordinate support readiness and post-release monitoring
- Triage production incidents and communicate impact and recovery status
- Capture recurring operational issues and follow-up improvements

### Goals
- Keep production services reliable and supportable
- Reduce mean time to detect, respond, and recover
- Provide accurate operational feedback to delivery teams

### Typical Communication
- Operational readiness reviews
- Incident updates and post-incident retrospectives
- Support and customer-impact summaries

### Interactions with Existing Roles
- With Developers to improve monitoring, diagnostics, and remediation.
- With Release Managers to prepare deployment and rollback support.
- With Project Managers and stakeholders to communicate operational risks and impact.

---

## Security Leads

### Role Summary
Security Leads provide security guidance across planning and delivery and coordinate incident response for security concerns.

### Responsibilities
- Define relevant security requirements and threat-modeling activities
- Review security scanning results and guide remediation priorities
- Support secure design and security validation
- Coordinate security incident escalation and communication

### Goals
- Reduce security risk in delivered solutions
- Ensure security issues receive timely and appropriately prioritized action
- Embed security considerations throughout project delivery

### Typical Communication
- Threat-model and security design reviews
- Security risk and remediation updates
- Incident and escalation coordination

### Interactions with Existing Roles
- With Developers to address secure design and remediation.
- With QA and Testing Leads to plan security validation.
- With Project Managers to track security risks and escalation decisions.
- With Operations and Support Leads during security incidents.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define and validate how project outcomes are measured and ensure teams can make decisions from reliable evidence.

### Responsibilities
- Define measurement plans and required telemetry
- Validate success metric definitions and reporting approaches
- Analyze adoption, performance, and user outcomes
- Communicate findings and recommend data-informed next steps

### Goals
- Produce trusted evidence of project outcomes
- Improve instrumentation and decision quality
- Close the loop between delivery and measurable customer or business value

### Typical Communication
- Metric and instrumentation planning
- Experiment and outcome reports
- Data reviews and decision recommendations

### Interactions with Existing Roles
- With Product Managers to clarify success metrics and interpret outcomes.
- With Developers to define event and telemetry requirements.
- With Project Managers to report progress, risks, and outcome evidence.
- With stakeholders to present results and support decisions.

---

## Change and Stakeholder Managers

### Role Summary
Change and Stakeholder Managers coordinate organizational readiness, communications, training, and stakeholder alignment for delivered changes.

### Responsibilities
- Identify affected stakeholder groups and communication needs
- Plan training, adoption, and change-support activities
- Coordinate stakeholder decisions and feedback
- Track change readiness and unresolved adoption risks

### Goals
- Improve stakeholder alignment and user readiness
- Reduce operational disruption caused by adoption gaps
- Ensure communications and support reflect project scope and timing

### Typical Communication
- Stakeholder plans and updates
- Change readiness and adoption reviews
- Training and rollout communications

### Interactions with Existing Roles
- With Product Managers to understand the change, customer value, and priority.
- With Project Managers to align plans, timelines, risks, and communications.
- With Operations and Support Leads to prepare rollout and support resources.
- With stakeholders to collect input, coordinate approvals, and report readiness.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

