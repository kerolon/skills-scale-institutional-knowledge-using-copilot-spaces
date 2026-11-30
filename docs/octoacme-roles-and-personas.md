# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Assign these roles where they add value to the team's operating model; one person may hold more than one role when appropriate, provided ownership and decision rights remain clear.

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

## Release Manager

### Role Summary
The Release Manager coordinates deployment planning and release readiness so approved changes can be delivered safely and observably. The role coordinates the release process; production go/no-go authority follows the team's defined release policy.

### Responsibilities
- Maintain the release schedule, scope, and readiness checklist
- Coordinate pre-release checks, deployment windows, and communications
- Confirm required CI, security checks, QA verification, release notes, and rollback plans are completed
- Coordinate release dependencies and identify readiness gaps
- Track deployment status and arrange post-deployment verification

### Goals
- Deliver predictable releases with clear ownership and communication
- Reduce deployment risk and improve recovery readiness
- Ensure release decisions are based on agreed criteria and evidence

### Typical Communication
- Release plans, readiness reviews, and deployment checklists
- Coordination with Project Managers, Developers, QA/Testing, and Security
- Release announcements and post-deployment status updates

### Interactions with Existing Roles
- **Project Managers:** Align release dates, dependencies, resource availability, and stakeholder communications; raise schedule or readiness risks early.
- **Developers:** Confirm release scope, deployment requirements, migration steps, and rollback or mitigation procedures.
- **QA/Testing Lead:** Confirm test results, smoke-test coverage, known defects, and acceptance readiness before deployment.
- **Security Lead:** Confirm required security reviews and deployment controls are complete; escalate unresolved security risks through the security process.
- **Product Managers:** Confirm intended release scope and customer-facing outcomes; coordinate changes to scope or timing.
- **Stakeholder/Customer Representatives:** Coordinate release notices and relevant operational or customer-facing information.

### Key Handoffs, Decision Rights, and Escalation
- The Release Manager consolidates readiness evidence and coordinates the release handoff to the deployment team or pipeline.
- The Release Manager may recommend delaying a release when readiness criteria are not met; the go/no-go decision belongs to the designated authority in the team's release policy.
- Escalate unresolved release blockers to the Project Manager and relevant accountable lead. Escalate security concerns through the Security Lead and security incident or escalation process.

### Primary Lifecycle Phases
Planning, execution, and release; supports post-release verification during close and retrospective.

---

## QA/Testing Lead

### Role Summary
The QA/Testing Lead defines the test strategy and coordinates quality validation so the team can assess whether work meets acceptance criteria and agreed quality standards.

### Responsibilities
- Define test scope, approach, and quality gates with the team
- Coordinate test planning and validation across unit, integration, end-to-end, and manual testing as appropriate
- Review acceptance criteria for testability and readiness
- Track defects, risks, and test results; communicate unresolved quality concerns
- Coordinate regression and release verification with Developers and the Release Manager

### Goals
- Make product quality and acceptance readiness visible
- Find defects and quality risks early
- Ensure testing is proportionate to the impact and risk of the change

### Typical Communication
- Test plans, quality reports, and defect records
- Acceptance-criteria reviews with Product Managers
- Testability and defect-resolution discussions with Developers
- Release readiness updates with the Release Manager

### Interactions with Existing Roles
- **Product Managers:** Clarify acceptance criteria and expected outcomes; identify gaps that prevent a reliable acceptance decision.
- **Developers:** Agree on testability, test ownership, defect priority, and verification of fixes.
- **Project Managers:** Report quality risks, dependencies, and readiness status that affect milestones or commitments.
- **Release Managers:** Provide verification results, known quality risks, and recommendations against release criteria.
- **Stakeholder/Customer Representatives:** Gather relevant user or operational scenarios and support acceptance validation when appropriate.

### Key Handoffs, Decision Rights, and Escalation
- The QA/Testing Lead hands off test evidence, open defects, and quality risks to the Product Manager and Release Manager for acceptance and release decisions.
- The QA/Testing Lead owns the testing approach and reports whether agreed quality gates are met; product acceptance and release go/no-go remain with their designated decision-makers.
- Escalate critical defects, unmet quality gates, or material test gaps to the Project Manager, Product Manager, and Release Manager. Do not treat unresolved risks as passed criteria without an explicit decision by the accountable authority.

### Primary Lifecycle Phases
Planning, execution, and release; contributes to initiation through early quality and testability input, and to retrospective through quality learnings.

---

## UX/Research Lead

### Role Summary
The UX/Research Lead leads discovery, user research, and experience design to help ensure solutions address user needs and are usable and accessible.

### Responsibilities
- Plan and conduct user research appropriate to the initiative
- Translate research findings into experience principles, journeys, prototypes, or design recommendations
- Identify usability and accessibility considerations
- Collaborate on validation plans and incorporate feedback into design iterations
- Communicate research evidence, assumptions, and design rationale

### Goals
- Improve user outcomes and usability
- Ground product decisions in customer evidence
- Help the team identify experience risks before implementation

### Typical Communication
- Research plans, findings, and design artifacts
- Discovery and prioritization discussions with Product Managers
- Design reviews and feasibility discussions with Developers
- Usability feedback and validation summaries for stakeholders

### Interactions with Existing Roles
- **Product Managers:** Align research questions with product outcomes, share evidence for prioritization, and clarify user needs behind acceptance criteria.
- **Developers:** Review design feasibility, implementation trade-offs, accessibility, and opportunities to validate the experience during delivery.
- **Project Managers:** Coordinate research and design activities with the plan, milestones, dependencies, and stakeholder availability.
- **Stakeholder/Customer Representatives:** Recruit or coordinate access to relevant users where appropriate, and compare research findings with business and customer context.
- **QA/Testing Lead:** Identify usability and accessibility scenarios that should be included in validation.

### Key Handoffs, Decision Rights, and Escalation
- The UX/Research Lead shares validated findings, design rationale, and open experience risks with the Product Manager and Developers before implementation decisions.
- The UX/Research Lead is accountable for the quality and communication of research and design recommendations; the Product Manager owns product prioritization and trade-offs.
- Escalate material usability, accessibility, or research risks to the Product Manager and Project Manager when they affect scope, outcomes, or delivery commitments.

### Primary Lifecycle Phases
Initiation and planning, with continued support during execution and validation.

---

## Security Lead

### Role Summary
The Security Lead defines and advises on security requirements, threat mitigations, and security validation so security risks are identified and handled throughout delivery.

### Responsibilities
- Identify applicable security requirements, risks, and threat scenarios
- Recommend mitigations and secure design or implementation practices
- Coordinate security reviews and validation with Developers and QA/Testing
- Communicate unresolved security risks and required controls
- Advise the Release Manager on security-related release readiness and deployment controls

### Goals
- Reduce security risk across the project lifecycle
- Make security requirements and residual risks visible
- Ensure security controls are validated before release when required

### Typical Communication
- Security requirements, threat assessments, and review findings
- Secure design and remediation discussions with Developers
- Validation planning with the QA/Testing Lead
- Readiness and escalation updates with the Release Manager and Project Manager

### Interactions with Existing Roles
- **Developers:** Translate security requirements into actionable design and implementation guidance; review remediation and secure implementation.
- **QA/Testing Lead:** Coordinate security validation, test coverage, and defect triage.
- **Release Manager:** Confirm required security controls and reviews are complete or communicate outstanding risks before deployment.
- **Product Managers:** Explain security implications of product choices and help prioritize mitigations.
- **Project Managers:** Identify security dependencies, owners, schedule impacts, and escalations.
- **Stakeholder/Customer Representatives:** Provide approved security-related information when relevant, following the organization's security communication process.

### Key Handoffs, Decision Rights, and Escalation
- The Security Lead hands off security requirements, review findings, and residual-risk information to the accountable delivery and release decision-makers.
- The Security Lead owns security guidance and assessment within their remit; risk acceptance and release authorization follow organizational policy and designated authority.
- Escalate serious or suspected security incidents immediately through the security incident process and notify Security on-call as required. Do not rely solely on normal project status meetings for incident escalation.

### Primary Lifecycle Phases
Initiation and planning, execution, and release; supports post-release response and retrospective when security events or learnings arise.

---

## Technical/Architecture Lead

### Role Summary
The Technical/Architecture Lead sets technical direction and architectural guardrails, helping the team make coherent, maintainable, and feasible implementation decisions.

### Responsibilities
- Define or communicate architectural principles, interfaces, and technical constraints
- Facilitate design decisions and document significant trade-offs
- Identify technical dependencies, risks, and integration points
- Support Developers with implementation guidance and technical reviews
- Coordinate technical input to estimates, delivery plans, and operational readiness

### Goals
- Deliver a reliable and maintainable technical solution
- Reduce avoidable integration and architectural risk
- Make technical decisions and their trade-offs understandable to the team

### Typical Communication
- Architecture diagrams, design records, and technical reviews
- Planning and dependency discussions with Project Managers
- Implementation guidance and code/design reviews with Developers
- Trade-off discussions with Product Managers and relevant specialists

### Interactions with Existing Roles
- **Developers:** Align on implementation, interfaces, technical standards, and design trade-offs; unblock technical decisions.
- **Project Managers:** Identify and communicate technical dependencies, risks, and sequencing needs for the plan and risk register.
- **Product Managers:** Explain technical options and consequences to support informed scope and priority decisions.
- **Security Lead:** Incorporate security requirements and threat mitigations into technical designs.
- **QA/Testing Lead:** Consider testability, observability, and integration needs in technical decisions.
- **Release Manager:** Share deployment, migration, compatibility, and rollback considerations affecting release readiness.

### Key Handoffs, Decision Rights, and Escalation
- The Technical/Architecture Lead communicates approved technical direction, significant decisions, and unresolved dependencies to Developers and Project Managers.
- The Technical/Architecture Lead owns technical recommendations and architecture decisions within the team's delegated authority; product scope and project priority remain with their respective accountable roles.
- Escalate technical risks that threaten delivery, security, reliability, or agreed architecture to the Project Manager and relevant Product, Security, or Release leads.

### Primary Lifecycle Phases
Planning and execution; contributes to initiation through feasibility input and to release through operational and deployment guidance.

---

## Scrum Master/Delivery Facilitator

### Role Summary
The Scrum Master/Delivery Facilitator helps the team improve flow, facilitate agreed delivery ceremonies, and remove obstacles. This role supports the team's delivery process and does not replace the Project Manager's accountability for project coordination, risks, and stakeholder communication.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives as agreed by the team
- Help make blockers, dependencies, and workflow issues visible
- Support continuous improvement and healthy team collaboration
- Help the team maintain a clear, workable backlog and delivery cadence
- Encourage clear ownership and follow-up for actions without taking over individual role accountabilities

### Goals
- Improve team flow and predictability
- Reduce avoidable blockers and process friction
- Support a collaborative, transparent, and sustainable delivery environment

### Typical Communication
- Team ceremonies, working agreements, and improvement actions
- Blocker and dependency discussions with Project Managers
- Backlog and priority alignment with Product Managers
- Day-to-day coordination with Developers

### Interactions with Existing Roles
- **Project Managers:** Coordinate on delivery impediments, dependencies, and schedule or risk impacts while keeping project accountability clear.
- **Product Managers:** Support backlog refinement and ensure the team understands priorities and outcomes; the Product Manager retains prioritization authority.
- **Developers:** Facilitate team planning and remove or escalate impediments without directing technical implementation.
- **QA/Testing Lead and other specialists:** Ensure their work and dependencies are visible in team planning and delivery discussions.

### Key Handoffs, Decision Rights, and Escalation
- The facilitator makes blockers and improvement actions visible and hands off issues requiring authority or cross-team coordination to the Project Manager or relevant accountable lead.
- The facilitator owns facilitation and process-support activities as agreed; the Product Manager owns product priorities, the Project Manager owns project coordination, and Developers own implementation decisions.
- Escalate persistent impediments, unresolved dependencies, or team-process risks to the Project Manager and appropriate lead.

### Primary Lifecycle Phases
Planning, execution, and close/retrospective; supports kickoff and other lifecycle activities as needed.

---

## Stakeholder/Customer Representative

### Role Summary
The Stakeholder/Customer Representative provides business context, customer or operational feedback, and input on outcomes. The representative helps the team understand needs but does not replace the Product Manager's responsibility for product prioritization.

### Responsibilities
- Explain stakeholder needs, constraints, and expected business or customer outcomes
- Provide timely feedback on proposals, prototypes, and delivered increments
- Identify relevant users, operational contacts, or subject-matter experts for consultation
- Participate in reviews or acceptance activities when requested
- Communicate decisions and implications to the stakeholder groups they represent

### Goals
- Ensure project decisions reflect relevant customer, business, and operational context
- Provide timely, actionable feedback
- Support alignment between delivered outcomes and stakeholder needs

### Typical Communication
- Discovery interviews, planning sessions, demos, and milestone updates
- Feedback and decision discussions with Product Managers and Project Managers
- Acceptance or operational-readiness discussions as appropriate

### Interactions with Existing Roles
- **Product Managers:** Share customer and business context to inform outcomes and prioritization; the Product Manager resolves product priorities and trade-offs.
- **Project Managers:** Provide input on milestones, dependencies, communications, and stakeholder readiness.
- **Developers and QA/Testing Lead:** Clarify relevant use cases and provide feedback during demonstrations or validation.
- **UX/Research Lead:** Support discovery and research access where appropriate, while distinguishing individual opinions from broader research evidence.
- **Release Manager:** Receive or contribute to release communications and readiness information relevant to stakeholder groups.

### Key Handoffs, Decision Rights, and Escalation
- The representative hands off feedback, constraints, and requested decisions to the Product Manager and Project Manager, identifying the source and urgency of the input.
- The representative advises on the interests they represent; product prioritization, project coordination, and formal acceptance authority remain with designated accountable roles.
- Escalate conflicting stakeholder needs or time-sensitive business impacts to the Product Manager and Project Manager for resolution or sponsor-level escalation when needed.

### Primary Lifecycle Phases
Initiation and planning, execution reviews, release communications, and close/retrospective feedback.

---

## Role Interactions and Key Handoffs

Roles collaborate across the lifecycle, but collaboration does not transfer accountability. Teams should identify the named owner for each decision and handoff in their project plan, decision log, or operating agreement. The assignments below describe typical ownership; organizational policy or a project's governance may designate different decision-makers.

| Activity or handoff | Typical accountable role | Key partners and handoff |
| --- | --- | --- |
| Define product problem, outcomes, and success metrics | Product Manager | Stakeholder/Customer Representative provides context; UX/Research Lead contributes evidence; Project Manager coordinates initiation. |
| Establish project plan, milestones, risks, and dependencies | Project Manager | Product Manager confirms priorities; Technical/Architecture Lead and specialists identify dependencies and risks; Scrum Master/Delivery Facilitator supports team planning. |
| Set technical direction and architectural guardrails | Technical/Architecture Lead | Developers shape implementation; Security Lead advises on security requirements; Project Manager tracks material technical dependencies and risks. |
| Define test strategy and report quality readiness | QA/Testing Lead | Product Manager clarifies acceptance criteria; Developers provide testable changes and resolve defects; Release Manager uses verification evidence in readiness coordination. |
| Define security requirements and communicate security risk | Security Lead | Developers implement mitigations; QA/Testing Lead supports validation; Release Manager coordinates required release controls. |
| Prioritize backlog and make product trade-offs | Product Manager | Stakeholder/Customer Representative provides context; Developers and specialists explain implications; Project Manager communicates delivery impacts. |
| Coordinate release readiness and deployment | Release Manager | Project Manager aligns schedule; Developers confirm scope and deployment needs; QA/Testing Lead provides verification; Security Lead confirms required controls. Formal go/no-go authority follows release policy. |
| Accept product outcomes against agreed criteria | Product Manager or formally designated acceptance authority | QA/Testing Lead provides evidence; Stakeholder/Customer Representative provides feedback; Developers clarify delivered behavior. |
| Escalate cross-team delivery risks and blockers | Project Manager | Relevant accountable specialist or Product Manager supplies impact and options; sponsor or Product Lead escalation follows the project's escalation path. |
| Capture learnings and improvement actions | Project Manager or facilitator as agreed | Scrum Master/Delivery Facilitator may facilitate; each action has a named owner and due date. |

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Apply optional roles where they add value; make ownership, decision rights, and escalation paths explicit for each project.
