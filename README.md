# TeamMind AI

**Enterprise Context & Decision Intelligence for Atlassian.**

TeamMind AI is an independent Atlassian Forge application designed to connect project work, delivery risks, knowledge, and decisions. Its product direction is evidence-first, permission-aware, explainable, and safe by default.

> **Implementation status:** Foundation documentation only. The Forge application has not yet been generated, registered, deployed, or connected to an Atlassian site.

## Product direction

- Jira project intelligence and explainable delivery signals.
- Risk detection grounded in authorized Jira records.
- Decision follow-up linked to project work.
- Later evaluation of Confluence, Rovo, and Teamwork Graph integrations.

## Project documentation

- [Product brief](docs/PRODUCT_BRIEF.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Security and privacy baseline](docs/SECURITY.md)
- [Delivery roadmap](docs/ROADMAP.md)

## Development principles

- Read-only MVP; no automatic Jira writes.
- Minimum required Forge permissions.
- No external AI provider or paid service without explicit approval.
- Never commit credentials, tokens, or customer data.
- Every insight must identify the evidence supporting it.

## Next step

Generate and inspect the official Forge starter structure with the installed Forge CLI, then implement the first Jira project page and resolver.
