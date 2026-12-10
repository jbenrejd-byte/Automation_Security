# Multipath CVE Routing Mitigation and Patching

Learning Day stage map with **live** lab backends provisioned by bootstrap.

## Bootstrap provisions

| Component | How |
|-----------|-----|
| Gitea | APD **Deploy Shared Services** / Provision Gitea (`apdadmin` / `Ansible123!`) |
| OpenFlake | Same Shared Services workflow / OpenFlake JT on OpenShift |
| TPA/SBOM | **Dependency-Track** on OpenShift (real CycloneDX upload + vuln APIs; stands in for full RHTPA which needs OIDC + large RHEL host) |
| Lightwell | Repo created in Gitea with vulnerable `requirements.txt` baseline |

## Stages

| Stage | Nodes |
|-------|--------|
| 1 | CVE Disclosed → TPA SBOM Lookup → [AI] CVE Triage |
| 2 | CVE Route Decision → patch / mitigate / gitops / log |
| 3A | Create AI Triage Report → Approve CME → CME Mitigate → CME Verify |
| 3B | [AI] SBOM Correlation → Lightwell Gitea PR → [Script] Wait PR/CI → SBOM upload TPA |
| 3C | [AI] Log Low Severity CVE |
| 4 | Container Test → Approve or [AI] Escalate |
| 5 | Patch and Verify - Production → Close Loop |

Playbooks **fail** if `tpa_url`/`tpa_token` or `gitea_*` are missing (no fixture fallback).
