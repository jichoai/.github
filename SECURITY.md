# Security policy

This is the organization-wide default for `jichoai`. A repository's own SECURITY.md (for example
the one in `jicho-core`, with its threat model) takes precedence.

Jicho's value is its guard: the code that allows, asks or denies every tool call, and the audit
trail. Reports against those are the ones we
most want.

## Reporting a vulnerability

Report privately. Do not open an issue, discussion or pull request for a suspected vulnerability.

- **Organization members:** open a draft security advisory in the affected repository (the
  **Security** tab, then **Advisories**, then **New draft security advisory**), or ask a member of
  `@jichoai/maintainers` to open one, and keep details out of chat channels.
- **Everyone else:** send the [contact form](https://www.jicho.ai/#contact) with **Security report** as
  the starting point, and we will arrange a private channel. Do not include exploit details in the
  first message.

Please include:

- the repository and the commit or version
- the component (for example the guard, the egress check, redaction or the audit trail)
- the weakness class, with a CWE number if you know it
- who the attacker is, what they control and what they gain
- a minimal reproduction: what you did, what you expected and what happened
- whether the issue is already public anywhere

You will get an acknowledgement, an assessment, and credit in the advisory unless you prefer
otherwise. The targets are an acknowledgement within five working days and an assessment within
fifteen. They are targets, not guarantees.

## Scope

In scope: a guard decision that can be bypassed, an `ask` that runs without approval, an egress
check that lets a refused address through, an audit record that can be dropped or altered without
detection, and leaks of secrets or engagement data.

Out of scope: findings in third-party services, social engineering of the team, and denial of
service against lab infrastructure.

## Supported versions

Fixes land on `main` and in the next release. There are no backports while the products are
pre-1.0.
