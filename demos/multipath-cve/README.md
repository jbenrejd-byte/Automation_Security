# Multipath CVE Routing Mitigation and Patching

Learning Day slide 15 — exact stage map:

| Stage | Nodes |
|-------|--------|
| 1 Correlate and Triage | **CVE Disclosed** → **CVE Correlation - TPA SBOM Lookup** → **[AI] CVE Triage** |
| 2 Decision Routing | **CVE Route Decision** → `patch` \| `mitigate` \| `gitops` \| `log` (+ default→log) |
| 3A Mitigation | Create AI Triage Report → Approve CME → **CME Mitigate** → **CME Verify (CVSS before/after)** |
| 3B AI Driven PR | **[AI] SBOM Correlation** → **App GitOps Lightwell PR** → **[Script] Wait PR/CI** → **SBOM Scan Upload TPA** |
| 3C ITSM / Log | **[AI] Log Low Severity CVE** |
| 4 Patch Validation | Container Test → Passed? → Approve Production Patch **or** **[AI] Escalate** |
| 5 Verify & Audit | **Patch and Verify - Production** → **Close Loop (SBOM upload, remove CME, report)** |

## Realism

| Integration | Without credentials | With credentials / tools |
|-------------|---------------------|---------------------------|
| TPA | Fixture CycloneDX inventory | Live TPA API (`tpa_url` + `tpa_token`) |
| CME | Real firewalld + sysctl on VMs | same |
| Lightwell/Gitea | Local requirements.txt change-set | Clone + Gitea PR (`gitea_*`, `lightwell_clone_url`) |
| Wait/CI script | Assume-merge after short sleep | Poll Gitea PR merge |
| Syft/Trivy | Written CycloneDX fixture | Live `syft` scan when installed in EE |
| Patch path | Real `dnf` latest + sshd smoke | same |

Optional trigger: `force_route=patch|mitigate|gitops|log`.
