# Multipath CVE Routing Mitigation and Patching

Exact **Learning Day slide 15** stages:

| # | Stage | Nodes |
|---|--------|--------|
| 1 | Correlate and Triage | CVE Enrichment (trigger) → **CVE/JSON Triage - Patch Availability and Route Decision** (AI) |
| 2 | Decision Routing | **CVE Route Decision** |
| 3 | Mitigation | Approve CVE Compensating Controls → CVE Mitigate → CVE Verify |
| 3 | AI Driven PR to CI/CD | **Create AI Triage Report** (AI) → Add GitOps Create PR → Wait PR Merge → SCM Sync |
| 3 | ITSM Enrichment Notification | Add ITSM - Notify / Create Ticket |
| 4 | Patch/Rebuild Validation | Container Test → Container Test Failed? → Approve Production Patch |
| 5 | Verification & Audit Trail | Patch and Verify in Production → Close Loop - Update SOAR, Notify, Create Audit Trail |

AI (LiteMaaS agentic): triage + Create AI Triage Report. Other AAP steps are demo playbooks unless you wire Gitea/OpenFlake/real patching.
