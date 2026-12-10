# Automation Security Demo

Bootstrap for **Automated Vulnerability Management** on an AAP that already has [ansible/product-demos](https://github.com/ansible/product-demos) installed.

## What `bootstrap/setup_security_demo.yml` does

1. **Launch** existing APD workflow `Deploy Cloud Stack in AWS` → 5 VMs  
2. **Launch** existing APD JT `Infrastructure | Automation Orchestrator | Install` → AO on OpenShift  
3. **Seed** Multipath CVE Routing Mitigation and Patching (AAP JTs + AO workflow)

No cloning of product-demos. No re-applying APD CaC. It only launches what APD already created.

## AAP Job Template setup

| Field | Value |
|--------|--------|
| Project SCM | `https://github.com/jbenrejd-byte/Automation_Security.git` |
| Playbook | `bootstrap/setup_security_demo.yml` |
| Inventory | localhost |
| Credentials | AAP/Controller credential; OpenShift API token (for CVE seed step) |

Optional extra vars:

```yaml
create_vm_aws_region: us-east-2
create_vm_aws_owner_tag: jarod
cloud_stack_email: jbenrejd@redhat.com
aap_validate_certs: false
```

Skip stages if needed:

```yaml
security_demo_stages:
  provision_cloud_stack: true
  install_ao: true
  seed_multipath_cve: true
```

## After bootstrap

Open Automation Orchestrator → **Multipath CVE Routing Mitigation and Patching** (Publish if Draft).

- Stages match Learning Day: TPA SBOM lookup → AI triage → patch / CME / Lightwell GitOps / log
- Optional: `force_route=patch|mitigate|gitops|log` (or leave empty for AI)
- Approve human gates: CME controls + production patch

Re-seed only (after AO is up):

```yaml
security_demo_stages:
  provision_cloud_stack: false
  install_ao: false
  seed_multipath_cve: true
aap_validate_certs: false
```
