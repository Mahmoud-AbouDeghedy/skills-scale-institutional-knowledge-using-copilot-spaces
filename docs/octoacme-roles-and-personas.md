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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators help delivery teams work effectively by facilitating ceremonies, reinforcing agreed ways of working, and removing team-level impediments.

### Responsibilities
- Facilitate standups, sprint planning, reviews, retrospectives, and other agreed ceremonies
- Identify and remove blockers that the team can resolve locally
- Coach teams on backlog readiness, iterative delivery, and continuous improvement
- Reinforce team working agreements and psychological safety
- Highlight persistent capacity, dependency, or delivery risks

### Goals
- Improve team flow and predictability
- Reduce avoidable delays and recurring impediments
- Create an environment for transparent feedback and continuous improvement

### Typical Communication
- Daily team ceremonies and focused blocker sessions
- Sprint and retrospective summaries
- Delivery impediment and dependency updates

### Interactions with Existing Roles
- Partners with the Project Manager to coordinate cross-team dependencies and escalate risks that cannot be resolved within the team.
- Supports the Product Manager by ensuring backlog discussions are focused and work is ready for delivery.
- Helps Developers and QA raise process, environment, and review constraints during planning.
- Keeps stakeholders informed about team delivery cadence without replacing formal stakeholder reporting.

---

## Quality Assurance / Test Leads

### Role Summary
Quality Assurance or Test Leads own and coordinate the test strategy. They ensure that functional, integration, and release checks provide evidence that work meets the acceptance criteria and Definition of Done.

### Responsibilities
- Define the test approach for features and releases
- Review acceptance criteria for testability and completeness
- Coordinate manual, automated, integration, and end-to-end testing
- Report defects, quality trends, and residual release risks
- Confirm that required quality gates have been met

### Goals
- Prevent defects from reaching production
- Provide consistent and repeatable quality evidence
- Improve test coverage and feedback speed

### Typical Communication
- Test planning and refinement sessions
- Defect triage and release-readiness reviews
- Quality status updates and acceptance reports

### Interactions with Existing Roles
- Works with the Product Manager to clarify acceptance criteria and product-level quality expectations.
- Partners with Developers on testability, automated checks, and timely defect resolution.
- Provides the Project Manager with quality risks and release gate status.
- Communicates test outcomes to stakeholders through clear, concise release updates.

---

## Release Managers / Deployment Owners

### Role Summary
Release Managers or Deployment Owners coordinate the people and controls needed to deliver approved work safely into an environment.

### Responsibilities
- Plan release windows and deployment sequencing
- Verify that acceptance criteria, tests, approvals, and documentation are complete
- Coordinate rollout, smoke tests, monitoring, rollback, and stakeholder announcements
- Maintain release checklists and deployment records
- Report release readiness and schedule changes

### Goals
- Reduce deployment risk and operational disruption
- Make release readiness and rollback decisions explicit
- Deliver predictable, auditable releases

### Typical Communication
- Release planning and go/no-go meetings
- Deployment coordination and post-deploy verification
- Release notes and stakeholder announcements

### Interactions with Existing Roles
- Confirms scope and readiness with the Product Manager and acceptance status with QA.
- Coordinates timelines, approvals, and release risks with the Project Manager.
- Works with Developers and Site Reliability Engineers on implementation, observability, and rollback readiness.
- Shares release plans and outcomes with stakeholders and support teams.

---

## Security Leads / Security Champions

### Role Summary
Security Leads or Security Champions provide engineering and delivery teams with practical security guidance, risk ownership, and escalation support.

### Responsibilities
- Translate security requirements into actionable implementation guidance
- Identify and assess project security risks
- Coordinate security reviews, remediation, and required scans
- Support incident triage and post-incident follow-up
- Escalate unresolved high-impact risks through established governance

### Goals
- Build security controls into planning and delivery
- Reduce security exposure and remediation time
- Maintain clear ownership for security decisions and exceptions

### Typical Communication
- Threat modeling and security review sessions
- Vulnerability triage and remediation planning
- Security incident updates and risk escalations

### Interactions with Existing Roles
- Advises Developers on secure design and remediation.
- Works with the Product Manager and Project Manager to prioritize security work and communicate trade-offs.
- Coordinates with QA and Release ownership on security gates and deployment conditions.
- Escalates unresolved or sponsor-level risks to the Project Manager and Sponsor.

---

## Site Reliability Engineers / Operations Owners

### Role Summary
Site Reliability Engineers or Operations Owners ensure that delivered systems are observable, supportable, and prepared for production operation.

### Responsibilities
- Define service-level objectives and operational readiness requirements
- Establish monitoring, alerting, logging, and capacity expectations
- Support deployment, production verification, and incident response
- Identify operational risks and support long-term reliability improvements
- Coordinate ownership of runbooks and on-call procedures

### Goals
- Improve service reliability and recovery time
- Make operational risks visible before release
- Reduce the gap between development and production support

### Typical Communication
- Operational readiness reviews
- Incident channels and post-incident retrospectives
- Capacity and service-health reports

### Interactions with Existing Roles
- Partners with Developers to build observability and reliability into the solution.
- Works with the Release Manager on deployment verification and rollback readiness.
- Provides the Project Manager with operational risks and dependency status.
- Shares service impact and remediation priorities with the Product Manager and stakeholders.

---

## User Experience / Research Leads

### Role Summary
User Experience or Research Leads represent user needs and ensure that product decisions are informed by usability, accessibility, and research findings.

### Responsibilities
- Understand target users, jobs, and usability constraints
- Lead or synthesize user research and accessibility reviews
- Define experience requirements and usable interaction patterns
- Validate prototypes and implemented solutions with users or representative feedback
- Communicate findings that affect prioritization and scope

### Goals
- Improve usability and accessibility
- Reduce rework caused by unsupported assumptions
- Ensure delivery decisions reflect customer needs

### Typical Communication
- Research readouts and journey or workflow reviews
- Design and usability critiques
- User validation and accessibility sessions

### Interactions with Existing Roles
- Collaborates with the Product Manager to shape outcomes, priorities, and success measures.
- Works with Developers on feasible interaction patterns and implementation details.
- Partners with QA to validate accessibility and acceptance requirements.
- Provides stakeholders with evidence and recommendations that support product decisions.

---

## Business Analysts / Requirements Owners

### Role Summary
Business Analysts or Requirements Owners clarify business needs, process constraints, and traceability between requested outcomes and delivered work.

### Responsibilities
- Analyze business processes and stakeholder needs
- Facilitate requirements discovery and resolution of ambiguity
- Document process rules, dependencies, and data or workflow constraints
- Support backlog refinement and acceptance criteria
- Maintain traceability from outcomes through requirements and delivered increments

### Goals
- Reduce ambiguity and rework
- Ensure that delivery aligns with real business needs
- Make requirements, assumptions, and decisions visible

### Typical Communication
- Requirements and process workshops
- Backlog refinement and decision records
- Traceability and acceptance reviews

### Interactions with Existing Roles
- Works with the Product Manager to translate outcomes into clear, prioritized requirements.
- Helps Developers and QA interpret business rules and edge cases.
- Supports the Project Manager by identifying cross-team dependencies and unresolved decisions.
- Engages stakeholders to validate assumptions and confirm that agreed requirements remain accurate.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

