# Ramps-Logistics/.github

Org-wide shared workflows.

- `.github/workflows/dependabot-gate.yml` — fails a PR while the repo has any open
  Dependabot alert, at any severity, except for `dependabot[bot]` PRs and verified
  manifest/lockfile-only remediation PRs that resolve the open alerts in every
  touched manifest with zero remaining vulnerabilities. Repos call it from
  `.github/workflows/dependabot-gate-caller.yml` (granting `vulnerability-alerts: read`,
  `contents: read`, and `pull-requests: read`); the repository/org ruleset requires
  the `dependabot-gate / check` status on default branches.
