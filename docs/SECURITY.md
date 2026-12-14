# Security and Privacy Baseline

## Repository and environment
- The repository is intentionally Public; treat every committed file as publicly readable.
- Never commit `.env`, `.env.local`, Atlassian API tokens, private keys, credentials, or exported customer data.
- Use Codespaces secrets or Forge's supported secret management for credentials; never paste secrets into chat or source files.
- Review every dependency and requested permission before adding it.
- Keep generated local state such as `.forge/` out of version control.

## Forge permissions
- Start with the minimum Jira scopes required for the first read-only project overview.
- Add scopes only alongside a documented feature and test.
- Re-check the current Forge manifest reference before changing scopes.
- Do not claim access to data outside the current user's permissions.

## Application behavior
- MVP is read-only.
- No automatic issue edits, comments, transitions, or assignments.
- Recommendations must be clearly distinguished from facts.
- Every displayed risk or decision signal should identify its evidence.
- Sanitize error messages and avoid returning raw API errors to the browser.

## Data handling
- Prefer transient processing over storing Jira issue content.
- Do not send customer content to external AI providers unless the owner explicitly approves the provider, data flow, and cost.
- Do not log tokens, authorization headers, or full issue descriptions.
- Provide graceful handling for missing permissions and deleted or inaccessible issues.

## Release gate
Before any deployment or distribution:
1. Review manifest scopes and modules.
2. Run lint, type checks, and tests.
3. Inspect the diff for secrets and accidental data.
4. Confirm the target Atlassian site and environment.
5. Obtain explicit owner approval to deploy.
