# Enterprise Network Automation with Ansible

This project demonstrates how Ansible can manage, back up, validate, and remediate Cisco IOS devices in a GNS3 enterprise network lab.

## Project Outcomes

- Established SSH management for Cisco IOS devices.
- Organized devices using Ansible inventory groups.
- Protected credentials with Ansible Vault.
- Collected operational show-command output.
- Created timestamped configuration backups.
- Deployed VLAN 40 across Cisco switches.
- Verified trunk and VLAN configurations.
- Demonstrated idempotency with `changed=0`.
- Detected missing VLAN 20 as configuration drift.
- Remediated the drift and validated compliance.

## Lab Topology

![GNS3 enterprise network topology](docs/gns3-topology.png)

```mermaid
flowchart LR
    EDGE["HQ-EDGE1<br/>10.0.0.1"] --- CORE["HQ-CORE1<br/>10.10.99.1"]
    CORE ---|802.1Q trunk| ACCESS["SW-ACCESS1<br/>10.10.99.2"]
    ACCESS --- SERVER["Ubuntu Ansible Server<br/>10.10.99.10"]
```

## VLAN Design

| VLAN | Name | Purpose |
|---:|---|---|
| 10 | Users | User devices |
| 20 | Voice | IP telephones |
| 30 | Server | Server systems |
| 40 | AUTOMATION-TEST | Automated deployment testing |
| 99 | Management | Network management |

## Managed Devices

| Device | Role | Inventory Group |
|---|---|---|
| HQ-EDGE1 | WAN edge router | `routers` |
| HQ-CORE1 | Layer 3 core switch | `switches` |
| SW-ACCESS1 | Layer 2 access switch | `switches` |

## Project Structure

```text
.
|-- ansible.cfg
|-- collections/
|   `-- requirements.yml
|-- inventory/
|   |-- hosts.yml
|   `-- group_vars/cisco_ios/
|       |-- vars.yml
|       `-- vault.yml.example
|-- playbooks/
|   |-- backup_configs.yml
|   |-- collect_show_commands.yml
|   |-- deploy_vlan40.yml
|   |-- remediate_vlans.yml
|   `-- validate_network.yml
|-- backups/
|-- outputs/
`-- docs/
```

## Requirements

- Ubuntu or another Linux-based Ansible control node
- Python 3
- Ansible Core
- Paramiko
- Cisco IOS devices with SSH enabled
- Network connectivity between the Ansible server and managed devices

Install the required Ansible collections:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

## Credential Setup

Copy the example credential file:

```bash
cp inventory/group_vars/cisco_ios/vault.yml.example inventory/group_vars/cisco_ios/vault.yml
```

Replace the placeholder values with your own lab credentials, then encrypt the file:

```bash
ansible-vault encrypt inventory/group_vars/cisco_ios/vault.yml
```

Real credentials and Vault passwords must never be committed to GitHub.

## Inventory Verification

```bash
ansible-inventory --graph
```

## Collect Operational Information

```bash
ansible-playbook playbooks/collect_show_commands.yml --ask-vault-pass
```

## Back Up Device Configurations

```bash
ansible-playbook playbooks/backup_configs.yml --ask-vault-pass
```

## Preview and Deploy VLAN 40

```bash
ansible-playbook playbooks/deploy_vlan40.yml --check --diff --ask-vault-pass
ansible-playbook playbooks/deploy_vlan40.yml --ask-vault-pass
```

## Validate Network Compliance

```bash
ansible-playbook playbooks/validate_network.yml --ask-vault-pass
```

## Remediate VLAN Drift

Preview and apply the remediation:

```bash
ansible-playbook playbooks/remediate_vlans.yml --check --diff --ask-vault-pass
ansible-playbook playbooks/remediate_vlans.yml --ask-vault-pass
```

Run validation again to confirm compliance.

## Automation Workflow

```text
Backup -> Deploy -> Verify -> Test Idempotency
       -> Detect Drift -> Preview Remediation
       -> Remediate -> Validate Compliance
```

## Security

- Credentials are stored in an excluded Ansible Vault file.
- Raw device backups and generated command outputs are excluded from Git.
- Cisco IOS images and virtual-machine files are not included.
- Paramiko is used for compatibility with older lab IOS images. Production environments should use modern SSH algorithms and supported network operating systems.

## Key Learning

This project demonstrates declarative network automation: Ansible compares the desired state with the current device state and makes changes only when required.
