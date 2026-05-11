# OctoAcme Project Management Processes

This folder centralizes OctoAcme project-management processes, checklists, and templates used across projects. Use this README as the single entry point to quickly find and follow our processes.

Purpose of this Copilot Space
- Centralize scattered project management knowledge in Copilot Spaces.
- Convert tacit team insights into searchable, versioned artifacts.
- Give all team members equal access to processes, decisions, and rationale.
- Connect a repository as a structured knowledge source to ground Copilot Spaces.
- Extract, refine, and standardize workflows collaboratively.
- Feed validated improvements back into living documentation.
- Accelerate onboarding and reduce single-person dependency risk.
- Enable consistent, repeatable project execution.

Brief overview of OctoAcme project management
- Purpose: Provide a consistent, repeatable approach for initiating, planning, executing, releasing, and improving projects at OctoAcme.
- Core principles: customer-first, iterative delivery, clear ownership, data-informed decisions, psychological safety.
- Lifecycle: Initiation → Planning → Execution → Release → Retrospective & Continuous Improvement.
- Core roles: Project Manager (PM), Product Manager (PdM), Developers, QA, Stakeholders.
- Key artifacts: Project One-pager, Roadmap & Release Plan, Backlog & Acceptance Criteria, Risk Register, Retrospective notes.

Documentation index
- octoacme-project-management-overview.md — high-level overview, principles, lifecycle, and communication cadence
- octoacme-project-initiation.md — one-pager template, initiation checklist, decision gate
- octoacme-project-planning.md — backlog templates, planning activities, risk & dependency management
- octoacme-execution-and-tracking.md — daily/weekly rhythms, PR and CI guidance, execution checklist
- octoacme-release-and-deployment.md — release types, deployment checklist, rollback playbook
- octoacme-retrospective-and-continuous-improvement.md — running retros, tracking action items
- octoacme-risks-and-communication.md — risk register, communication templates, escalation paths
- octoacme-roles-and-personas.md — role summaries and responsibilities used across docs

Quick start (common scenarios)
- New project
  1. Draft a Project One-pager (see initiation doc).
  2. Align stakeholders and confirm go/no-go.
  3. Create repo/project board skeleton and add initial docs to docs/ or .copilot/.
- Planning
  1. Run kickoff, build prioritized backlog with acceptance criteria.
  2. Capture risks and dependencies in the Risk Register.
  3. Agree release milestones and Definition of Done.
- Execution
  1. Follow the project board columns and small-PR practice.
  2. Run automated CI + security scans before reviews.
  3. Track velocity and surface blockers at weekly sync.
- Release
  1. Verify pre-release checklist and smoke tests.
  2. Deploy via pipeline, run post-deploy verifications.
  3. Publish release notes and notify stakeholders.
- Retrospective
  1. Run timeboxed retro, pick 2–3 action items.
  2. Add action items to backlog with owners and due dates.
  3. Review progress in weekly PM sync.

Communication cadence (summary)
- Daily standups for delivery teams (or as agreed)
- Weekly PM + PdM sync
- Weekly delivery sync / status updates
- Monthly stakeholder summary (or milestone-based)
- Ad-hoc escalations following escalation paths in risks & communication doc

How to use and contribute to these docs
- Read: Start with the Project Management Overview and the doc that matches your current phase.
- Source of truth: Treat docs/ as the canonical process folder for project-level practices.
- Copilot context: Add project-specific artifacts or process variations to .copilot/ in the project repo to ground Copilot Spaces on project context.
- Propose changes: Use the "Add Content to Project Management Process Docs" issue template at:
  .github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml
  - Or propose edits directly via a pull request.

Call to action
- Found a missing step, unclear guidance, or a better template? Open an issue using the template above (or propose edits directly via a pull request) and add relevant stakeholders for review.

Notes
- Keep process documents concise and actionable — link to templates and examples rather than duplicating long content.
- Maintain a brief changelog or notes in each doc when you make substantive changes so teams can track updates.
