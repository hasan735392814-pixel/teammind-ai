# TeamMind AI — Product Brief

## Product direction
TeamMind AI is an independent Atlassian Forge application for enterprise context and decision intelligence. It should help teams understand the relationship between work, knowledge, risks, and decisions instead of acting as a generic chatbot.

## Initial target
- Primary host: Jira Cloud.
- Initial experience: a Jira project page.
- Initial user: project lead or team manager.
- Secondary integration: Confluence, added only after the Jira foundation is verified.
- Rovo and Teamwork Graph: evaluate as later integrations against current API availability, scopes, eligibility, and implementation cost.

## Core product capabilities
1. **Project intelligence** — summarize project activity and delivery signals from data the current user is authorized to access.
2. **Risk detection** — identify stale work, blocked items, due-date pressure, unresolved dependencies, and missing ownership using explainable rules.
3. **Decision intelligence** — connect decisions to Jira work items and show whether follow-up actions are completed, overdue, or unassigned.
4. **Knowledge context** — later connect relevant Confluence knowledge to Jira work, respecting Atlassian permissions.
5. **Action assistance** — propose next steps first; any write action must require explicit user confirmation and be auditable.

## Product principles
- Evidence first: every insight must point to the Jira records or facts that support it.
- Permission aware: never bypass the signed-in user's Atlassian access.
- Explainable: distinguish observed facts, derived signals, and recommendations.
- Safe by default: read-only behavior first; no automatic writes in the initial release.
- Privacy conscious: collect the minimum data, avoid unnecessary persistence, and never log secrets or sensitive content.
- Cost controlled: do not enable paid services or external AI APIs without the owner's explicit approval.

## MVP success criteria
- Installs in a Jira Cloud development site through Forge.
- Displays a useful project overview using supported Jira APIs.
- Shows source references for each signal.
- Handles empty projects, API errors, and insufficient permissions gracefully.
- Has automated checks for formatting, types, and core business logic.
- Includes setup, test, and reviewer instructions.

## Out of scope for the first milestone
- Autonomous changes to Jira issues.
- Cross-tenant data aggregation.
- Unapproved third-party AI services.
- Claims of Teamwork Graph or Rovo integration before a working, permission-reviewed implementation exists.
