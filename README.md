# Automation Security Demo

Bootstrap for **Automated Vulnerability Management** on an AAP that already has [ansible/product-demos](https://github.com/ansible/product-demos) installed.

## What `bootstrap/setup_security_demo.yml` does

1. **Optional** APD `Deploy Cloud Stack in AWS` → 5 VMs (**off by default** if already provisioned)  
2. **Launch** APD `Deploy Shared Services` → Gitea + OpenFlake (+ Mattermost)  
3. **Launch** APD `Infrastructure | Automation Orchestrator | Install` → AO on OpenShift  
4. **Deploy** Dependency-Track on OpenShift → live TPA/SBOM backend  
5. **Discover** Gitea/OpenFlake URLs, create Lightwell repo, capture API tokens  
6. **Seed** Multipath CVE Routing (AAP JTs with live extra_vars + AO workflow)

## AAP Job Template setup

| Field | Value |
|--------|--------|
| Project SCM | `https://github.com/jbenrejd-byte/Automation_Security.git` |
| Playbook | `bootstrap/setup_security_demo.yml` |
| Inventory | localhost |
| Credentials | AAP/Controller; OpenShift API token; **AWS** (opens SG SSH for Gitea/Mattermost) |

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
  provision_shared_services: true
  install_ao: true
  provision_tpa: true
  discover_integrations: true
  seed_multipath_cve: true
```

## After bootstrap

Open AO → **Multipath CVE Routing Mitigation and Patching** (Publish if Draft).

- `force_route=patch|mitigate|gitops|log` to force a path  
- Approve CME / production patch gates  
- Default Gitea login: `apdadmin` / `Ansible123!`  
- Dependency-Track UI URL is printed by the bootstrap job

Re-seed only (integrations already up):

```yaml
security_demo_stages:
  provision_cloud_stack: false
  provision_shared_services: false
  install_ao: false
  provision_tpa: false
  discover_integrations: true
  seed_multipath_cve: true
aap_validate_certs: false
```

> Note: Full Red Hat TPA (Trustify) needs OIDC + a large dedicated RHEL host. This lab deploys **Dependency-Track** as the real SBOM/CVE correlation API the workflow calls. Swap `tpa_url`/`tpa_token` later if you stand up RHTPA.
