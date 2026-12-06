## TR — Arlon Jenkins II

**Identity and access for the operational layer, including the non-human kind.**

I work in IT operations and I'm building toward the governance layer that AI-enabled business operations are going to need: who an agent is, what it's allowed to touch, what it actually did, and what stops it when it goes off-script.

An AI agent is a service account with more freedom. It raises the same four questions as any identity — who is it, what can it reach, what did it do, what stops it — and they get much harder to answer when the thing acts on its own schedule. That's the seat I'm building toward.

---

**Now** — IT Operations Specialist, Ascend Technologies (Conway, AR)

**Focus** — Entra ID / M365 identity · least privilege and access auditing · identity lifecycle and authentication hardening · local AI with real guardrails

**Credentials** — B.S. Cybersecurity, University of Central Arkansas (2025) · CyberArk Defender – PAM (2025) · Security+ & SC-300 in progress

---

### Where the work is

**[Ops-Lab](https://github.com/undertheradar00/Ops-Lab)** — the lab I actually run. Agent identity, allow-lists, approval tiers, and an audit trail designed so the agent can't write to it (in progress). Built on my own hardware, with no client systems connected. Demos use a fictional business. Start with:
- [AXIS](https://github.com/undertheradar00/Ops-Lab/blob/main/AXIS.md): the AI operations system I run every day on my own homelab. It's my v0 of a governed AI layer for small businesses, built on myself first.
- [Read-only audit of my own homelab](https://github.com/undertheradar00/Ops-Lab/blob/main/writeups/2026-11-homelab-security-audit.md): what I found, what I fixed, what I accepted on purpose
- [Postmortem: a 31-hour outage from one storage host](https://github.com/undertheradar00/Ops-Lab/blob/main/writeups/2026-11-storage-outage-postmortem.md)
- [Where my lab meets its own access model, and where it doesn't yet](https://github.com/undertheradar00/Ops-Lab/blob/main/homelab-access-model.md#where-the-lab-actually-stands)

**account-state-check** *(private pending employer sign-off)* — read-only PowerShell for account state: enabled/disabled, lockout, password expiry, group membership, last logon. Built to cut the first five minutes off ticket triage. Happy to walk through it.

---

### How I think about it

Most automation work stops at *execute*. The two steps that decide whether a business can trust the system are **authorize** — a human approved it, and there's a record — and **validate** — the outcome actually happened, not just that the call returned 200.

If an action isn't logged somewhere the agent can't write to, it didn't happen.

---

Little Rock, AR
