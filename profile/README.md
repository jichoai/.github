<p align="center">
  <a href="https://www.jicho.ai"><img src="assets/jicho-banner.png" alt="Jicho: Alert by nature. Audited by design." width="100%"></a>
</p>

<p align="center">
  <a href="https://www.jicho.ai"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://docs.jicho.ai"><b>Documentation</b></a> &nbsp;·&nbsp;
  <a href="https://docs.jicho.ai/get-started/quickstart/"><b>Quickstart</b></a> &nbsp;·&nbsp;
  <a href="https://docs.jicho.ai/security/security-model/"><b>Security model</b></a> &nbsp;·&nbsp;
  <a href="https://www.jicho.ai/#waitlist"><b>Join the waiting list</b></a>
</p>

## Guarded AI agent teams for security work

**Jicho** builds AI agent teams you can audit and update. A lead agent holds the brief and delegates
to specialists. A guard written in code, outside the model, **allows, asks or denies** every tool
call, and every call, decision and approval lands in a hash-chained record you can verify. The rules
and skills are plain files you can read and change, the model is your choice, and the team runs on a
machine you own, with local models if you want them.

*Jicho means eye in Swahili: the eye that stays open and reads trouble early.*

<p align="center">
  <img src="assets/jicho-guard-flow.svg" alt="Lead agent, specialists, guard (allow, ask, deny), audit record" width="100%">
</p>

## The teams

| Team | What it does |
| --- | --- |
| **[Jicho&nbsp;Red](https://www.jicho.ai/#redteam)** | An AI red team you can give a real engagement to. A Lead and its specialists plan the test, ask before anything risky, and a Verifier reproduces each finding before it reaches the report. Covers web, network, Active Directory and testing of LLM applications. [Docs](https://docs.jicho.ai/teams/redteam/) |
| **[Jicho&nbsp;PM](https://www.jicho.ai/#pm)** | A delivery chief of staff for project managers, scrum masters and product owners: specialists and playbooks built around how your people really work. [Docs](https://docs.jicho.ai/teams/pm/) |
| **[Jicho&nbsp;SRE](https://www.jicho.ai/#sre)** | A site reliability crew that watches, investigates and operates a stack through one narrow, audited gate, with read, act and change tiers. [Docs](https://docs.jicho.ai/teams/sre/) |
| **[Jicho&nbsp;Labs](https://www.jicho.ai/#training)** | A pentest team and a Kali box for every student. Recorded traffic, shell history and verified findings for review, with a Coach that teaches without touching targets. [Docs](https://docs.jicho.ai/training/student-lab/) |

Want a team for your own workflow? [Build your own](https://docs.jicho.ai/teams/build-your-own-team/) from a ready template, or [design one with us](https://www.jicho.ai/#services).

## Why Jicho

- **Guardrails in code.** Policy is enforced outside the model, per specialist and per tool. A prompt cannot talk its way past it. ([Guard enforcement](https://docs.jicho.ai/security/guard-enforcement/))
- **A record you can verify.** Every action is appended to a tamper-evident audit trail you can replay. ([Audit trail](https://docs.jicho.ai/security/audit-trail/))
- **Humans approve the risky parts.** Approvals in the CLI, Slack or the web UI. ([Approvals](https://docs.jicho.ai/security/approvals/))
- **Yours to run.** Self-hosted or air-gapped on a VM you own, or managed by us. ([Deploy](https://www.jicho.ai/#deploy))
- **Open core.** The guard, egress check, redaction, approvals, audit trail and team runtime are Apache-2.0. ([Open source](https://www.jicho.ai/#opensource))

## Get started

Jicho 0.1 is in private preview and is not on a package index yet. Start with the
[quickstart](https://docs.jicho.ai/get-started/quickstart/): it installs the open core, runs a scripted
team and shows the guard allow, ask and deny, with the record to prove it. Then read
[what Jicho is](https://docs.jicho.ai/get-started/what-is-jicho/) and [the Jicho products](https://docs.jicho.ai/get-started/jicho-products/).

## Status

Jicho is **invite only** while we work with design partners, and general availability is coming soon.
The repositories in this organization are private until launch.
[Join the waiting list](https://www.jicho.ai/#waitlist) or write to **waitlist@jicho.ai**.

**Security:** please report vulnerabilities as described in our
[responsible disclosure policy](https://docs.jicho.ai/security/responsible-disclosure/).

---

<p align="center">
  <img src="assets/jicho-mark.svg" alt="Jicho" width="40"><br>
  <sub><a href="https://www.jicho.ai">jicho.ai</a> · Alert by nature. Audited by design.</sub>
</p>
