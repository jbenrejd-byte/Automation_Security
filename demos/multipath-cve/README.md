# Multipath CVE Routing Mitigation and Patching

Learning Day **slide 15** workflow for Automation Orchestrator.

## What uses real AI

| AO node | Type | Engine |
|---------|------|--------|
| **AI Correlate and Triage - Patch Availability** | `agentic` | LiteMaaS (from AO Install) |
| **AI Driven PR - Write Triage Report for GitOps** | `agentic` | LiteMaaS |

AI decides `route=patch|mitigate` (or honors `patch_available` override), then writes PR/ITSM text.

## Paths

| AI route | What runs |
|----------|-----------|
| `patch` | Container test → approve → patch/verify prod |
| `mitigate` | Approve controls → mitigate → verify |

Parallel after AI triage report: GitOps PR stubs + ITSM stub → converge → close loop.

## Demo run

1. Re-seed workflow (`seed_multipath_cve: true` only).
2. In AO, open **Multipath CVE Routing Mitigation and Patching**, **Publish** if Draft.
3. Confirm AI nodes show LiteMaaS model/credential (AO Install must have wired LiteMaaS).
4. Confirm AAP JT nodes show **APD AAP** integration + valid job templates.
5. Run twice: leave `patch_available` empty for AI choice, or set `true`/`false` to force a path.

## Still stubs (until you wire services)

- GitOps PR / wait / SCM sync playbooks (fake URLs)
- ITSM ticket playbook (fake CHG id)
- Host mitigate/patch markers on inventory hosts
