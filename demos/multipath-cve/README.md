# Multipath CVE Routing Mitigation and Patching

Learning Day **slide 15** workflow with four Decision Routing exits.

| # | Stage | Nodes |
|---|--------|--------|
| 1 | Correlate and Triage | Trigger → **CVE Enrichment - Correlate Alert** (AAP) → **CVE/JSON Triage** (AI) |
| 2 | Decision Routing | **CVE Route Decision** → `patch` \| `mitigate` \| `gitops` \| `log` |
| 3 | Mitigation | Create AI Triage Report → Approve Compensating Controls → Mitigate → Verify |
| 3 | AI Driven PR to CI/CD | **[AI] SBOM Correlation** → Add GitOps Create PR → Wait PR Merge → SCM Sync |
| 3 | Log only | **[AI] Log Low Severity CVE** |
| 4 | Patch/Rebuild Validation | Container Test → Passed? → Approve Production Patch **or** **[AI] Escalate** |
| 5 | Verification & Audit Trail | Patch and Verify in Production → Close Loop |

Optional trigger overrides: `patch_available`, `force_route` (`patch`\|`mitigate`\|`gitops`\|`log`).
