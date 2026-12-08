# Multipath CVE Routing Mitigation and Patching

AO workflow + AAP playbooks for the Learning Day vulnerability-response demo.

## Paths

| Trigger `patch_available` | Route | What runs |
|---------------------------|-------|-----------|
| `true` | `patch` | Container test → approve → patch/verify prod → close loop |
| `false` | `mitigate` | Approve controls → mitigate → verify → close loop |

Parallel from triage: AI triage report → GitOps PR → wait/deploy → SCM sync, and ITSM ticket enrich. All converge before close loop.

## Files

- `ao/multipath-cve-routing.json` — Automation Orchestrator export (schema 2.0)
- `playbooks/*.yml` — job templates referenced by the workflow

Playbooks are demo stubs that publish AO `set_stats` artifacts. Replace markers with real controls/patching/ITSM as needed.
