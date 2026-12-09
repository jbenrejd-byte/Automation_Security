# Multipath CVE Routing Mitigation and Patching

Learning Day **slide 15** workflow — realistic actions on the APD AWS cloud-stack VMs.

## What is real vs optional

| Step | Behavior |
|------|----------|
| CVE Enrichment | **Real** — package facts, `dnf updateinfo`, listening ports on the target |
| CVE/JSON Triage (AI) | **Real** — LiteMaaS agentic route decision |
| Container Test | **Real** — `dnf check-update` + optional `podman run` UBI install of mapped package |
| Mitigate / Verify | **Real** — firewalld rich-rule reject + sysctl hardening + evidence under `/etc/security-demo/` |
| Patch and Verify | **Real** — `dnf` latest for CVE-mapped package + sshd health check |
| Create AI Triage Report | Report artifacts for the mitigate path |
| GitOps Create PR | **Local change-set artifacts** always; **real GitHub PR** if `github_token` + `gitops_github_owner/repo` |
| ITSM Notify | **Persisted ticket JSON** always; **webhook POST** if `itsm_webhook_url` |
| SCM Sync | Sync/launch via Controller API when `TOWER_*` env is present on the EE |
| Close Loop | Writes audit evidence pack under `/tmp/security-demo/audit/` |

CVE→package map: `demos/multipath-cve/vars/cve_remediation.yml` (e.g. `CVE-2024-3094` → `xz`).

Optional trigger overrides: `force_route=patch|mitigate|gitops|log`.
