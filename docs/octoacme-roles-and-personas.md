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
The Scrum Master or Delivery Facilitator enables an effective delivery team, improves flow, and removes impediments that the team cannot resolve itself.

### Responsibilities
- Facilitate delivery ceremonies such as standups, planning, reviews, and retrospectives
- Coach the team on agreed delivery practices and self-management
- Identify and help remove team-level blockers and process inefficiencies
- Promote transparency, collaboration, and psychological safety
- Track recurring impediments and escalate systemic risks when needed

### Goals
- Improve predictable delivery flow
- Reduce recurring process and team-level blockers
- Strengthen continuous improvement and team ownership

### Typical Communication
- Daily standups and delivery planning sessions
- Retrospectives and process improvement discussions
- Escalation summaries for delivery risks and impediments

### Interactions with Existing Roles
- Works with the **Project Manager** to align schedules, dependencies, risks, and escalations
- Works with **Developers** to understand capacity, blockers, and delivery constraints
- Works with the **Product Manager** to support backlog readiness, prioritization discussions, and trade-offs
- Works with **QA/Testing** to improve test flow and ensure work meets acceptance expectations
- Keeps **Stakeholders** informed through the PM or established delivery forums when status or decisions are needed

---

## UX / Research Lead

### Role Summary
The UX / Research Lead represents customers and users throughout planning and delivery, ensuring that proposed solutions are usable and grounded in evidence.

### Responsibilities
- Plan and conduct user research, interviews, usability testing, and analysis
- Translate customer and research insights into personas, journeys, flows, and requirements
- Define interaction and usability expectations for proposed solutions
- Collaborate on prototypes and validate designs before and after implementation
- Help measure usability, adoption, and customer value

### Goals
- Improve usability and customer satisfaction
- Reduce rework caused by unclear or unvalidated user needs
- Ensure product decisions are informed by evidence

### Typical Communication
- User research plans and findings
- Design critiques and usability testing sessions
- UX acceptance criteria, prototypes, and design specifications

### Interactions with Existing Roles
- Partners with the **Product Manager** to refine outcomes, prioritization, and success metrics
- Works with **Developers** to validate feasibility and ensure implementation matches intended interactions
- Works with **QA/Testing** to define usability checks and review acceptance criteria
- Supports the **Project Manager** by identifying research, design, and validation milestones
- Shares findings with **Stakeholders** to align decisions with customer evidence

---

## Release Manager / Deployment Lead

### Role Summary
The Release Manager or Deployment Lead coordinates release readiness and execution to make production deployments safe, observable, and well communicated.

### Responsibilities
- Maintain the release calendar and deployment checklist
- Coordinate release readiness across engineering, QA, operations, and support
- Validate rollback and mitigation plans before deployment
- Coordinate staging, production deployment, smoke tests, and post-deployment verification
- Communicate deployment status and schedule updates to stakeholders

### Goals
- Reduce release risk and deployment failures
- Improve repeatability and traceability of releases
- Ensure stakeholders and support teams are prepared for changes

### Typical Communication
- Deployment plans and release checklists
- Pre-release readiness reviews
- Release announcements and post-deploy status updates

### Interactions with Existing Roles
- Works with the **Project Manager** on release timing, milestones, risk, and communication
- Works with **Developers** to verify implementation readiness and rollback steps
- Works with **QA/Testing** to confirm acceptance criteria, security checks, and smoke testing
- Coordinates with **Support / Customer Operations** for production readiness and customer communication
- Coordinates with **Security** for security-sensitive deployments and incident response
- Provides **Stakeholders** with clear release scope and timing

---

## Support / Customer Operations Lead

### Role Summary
The Support / Customer Operations Lead provides operational and customer context to delivery teams and ensures that production feedback reaches the right owners.

### Responsibilities
- Triage recurring issues, customer requests, and production feedback
- Assess operational readiness and supportability of new features
- Maintain known-issue, escalation, and customer communication information
- Coordinate with delivery teams on defects, workarounds, and enhancements
- Feed customer trends and operational insight into planning and prioritization

### Goals
- Improve customer supportability and feedback quality
- Reduce time to triage and resolve production issues
- Keep operational knowledge current and accessible

### Typical Communication
- Support summaries and incident triage updates
- Known-issue lists and customer impact reports
- Release readiness and operational handoff meetings

### Interactions with Existing Roles
- Partners with the **Product Manager** on recurring customer needs and prioritization
- Works with **Developers** to provide reproducible defect context and verify fixes
- Works with **QA/Testing** on production scenarios and release validation
- Works with the **Project Manager** on impact, milestones, and stakeholder communication
- Coordinates with the **Release / Deployment Lead** for operational readiness and announcements
- Escalates customer and operational risks to **Stakeholders** when required

---

## Security Lead

### Role Summary
The Security Lead establishes security expectations, identifies and tracks high-impact security risks, and supports secure implementation and incident response.

### Responsibilities
- Define applicable security requirements and threat-modeling expectations
- Review high-risk designs, implementations, dependencies, and releases
- Coordinate security testing and remediation with delivery teams
- Track security risks, mitigations, and accepted residual risk
- Coordinate security incident response and post-incident improvement actions

### Goals
- Reduce security exposure and the likelihood of vulnerabilities
- Improve the consistency of security practices across delivery
- Ensure security decisions and residual risks are explicit

### Typical Communication
- Threat models and security risk reviews
- Security findings and remediation updates
- Incident briefings and post-incident retrospectives

### Interactions with Existing Roles
- Works with **Developers** on secure design, implementation, dependencies, and remediation
- Works with **QA/Testing** to define and validate security tests and release checks
- Works with the **Project Manager** to record and communicate security risks and dependencies
- Works with the **Product Manager** on risk trade-offs and prioritization of security work
- Coordinates with the **Release / Deployment Lead** on security-sensitive releases
- Communicates significant risks or incident status to **Stakeholders** through established escalation paths

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Projects should assign named people or clearly identify accountable teams for each role used. A role may be combined with another role when the team is small, provided that ownership and handoffs remain explicit.
