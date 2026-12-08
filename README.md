# Automation Security Demo

Bootstrap for the EMEA Ansible Learning Day session **Automated Vulnerability Management: Mitigation and patching for Security Operations**.

One playbook will:

1. Install [ansible/product-demos](https://github.com/ansible/product-demos) (APD) into your existing AAP
2. Provision the **5-VM AWS cloud stack** (`aws-rhel9`, `aws-rhel10`, `aws-dc`, `aws_win1`, `reports`)
3. Install **Automation Orchestrator (AO)** on your OpenShift cluster
4. Seed the **Multipath CVE Routing Mitigation and Patching** workflow on AO (from the slide deck)

You already need: **AAP**, **OpenShift**, and **AWS** credentials/console access.

## Repo layout

```
bootstrap/
  setup_security_demo.yml   # entrypoint
  vars/demo_env.yml.example # copy → demo_env.yml
  tasks/                    # staged bootstrap steps
demos/multipath-cve/
  ao/multipath-cve-routing.json
  playbooks/                # AAP job templates used by the AO workflow
```

## Prerequisites

- Ansible 2.15+ (this Dev Container installs it)
- Collections from `collections/requirements.yml`
- AAP admin credentials + AWS credential already configured on AAP (APD expects an `AWS` credential)
- OpenShift API URL + bearer token (for `aapctl install ao`)
- `aapctl` + `kubectl` available when installing AO  
  Prefer running AO stages with the APD execution environment:

  ```bash
  ansible-navigator run bootstrap/setup_security_demo.yml \
    --eei quay.io/ansible-product-demos/apd-ee-27:latest \
    -m stdout
  ```

- This repo pushed to a Git remote AAP can clone (needed so Controller can sync the Multipath CVE playbooks)

## Quick start

### Launch from AAP (recommended)

`demo_env.yml` is **not required**. Push this repo, create a Project + Job Template for `bootstrap/setup_security_demo.yml`, then attach:

| Credential / vars | Purpose |
|-------------------|---------|
| AAP / Controller credential | Injects `CONTROLLER_*` / `AAP_*` so the job can configure AAP |
| OpenShift API Bearer Token | Injects `K8S_AUTH_*` for AO install |
| AWS credential on Controller | Used by **Deploy Cloud Stack in AWS** |
| Extra vars / survey (optional) | `create_vm_aws_region`, `create_vm_aws_owner_tag`, `cloud_stack_email`, stage toggles |

Use an EE that includes `aapctl` (e.g. `quay.io/ansible-product-demos/apd-ee-27:latest`) for the AO stage.

### Launch locally

```bash
cp bootstrap/vars/demo_env.yml.example bootstrap/vars/demo_env.yml
# Edit AAP, OpenShift, and AWS survey defaults

ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook bootstrap/setup_security_demo.yml
```

Push this repo first so AAP can sync the Multipath CVE playbooks.

### Stage tags

| Tag | What it does |
|-----|----------------|
| `preflight` | Validate AAP / OpenShift credentials |
| `apd` | Clone product-demos + install APD into AAP |
| `cloud` | Apply cloud CaC + launch Deploy Cloud Stack (5 VMs) |
| `ao` | `aapctl install ao` on OpenShift + seed curated demos |
| `cve` | Create Multipath CVE job templates + AO workflow |

Examples:

```bash
# Only seed/refresh the Multipath CVE workflow
ansible-playbook bootstrap/setup_security_demo.yml --tags cve

# Skip cloud provisioning if VMs already exist
ansible-playbook bootstrap/setup_security_demo.yml --skip-tags cloud
```

Toggle stages in `demo_env.yml` via `security_demo_stages.*`.

## Workflow map

Matches the Learning Day slide **Multipath CVE Routing Mitigation and Patching**:

1. **Correlate and Triage** — CVE enrichment trigger → JSON triage JT  
2. **Decision Routing** — switch on `route=patch|mitigate`  
3. **Mitigation** — approval → apply compensating controls → verify  
4. **Patch/Rebuild Validation** — container test → approval → patch & verify in production  
5. **AI GitOps + ITSM** — triage report → GitOps PR → wait/deploy → SCM sync; ITSM ticket enrich  
6. **Verification & Audit Trail** — converge → close loop / evidence pack  

Demo the two paths from AO by setting `patch_available` to `true` or `false` on the manual trigger.

## Notes

- Product demos are cloned to `vendor/product-demos` (gitignored).
- AO install reuses upstream `infrastructure/ao/install.yml` from product-demos.
- Multipath CVE playbooks are **demo stubs** (markers + artifacts). Swap in real firewall/patch/ITSM modules when you harden the story.
- Secrets belong in `bootstrap/vars/demo_env.yml` only (gitignored).
