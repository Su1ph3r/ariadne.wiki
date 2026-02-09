# Playbook Templates

## Template Database

The template database maps `(RelationType, technique_id)` tuples to `PlaybookStepTemplate` objects. Each template contains commands, prerequisites, OPSEC notes, fallback commands, expected output, and detection signatures.

## Lookup Order

1. `(RelationType, technique_id)` -- Exact match for the relationship type and MITRE technique
2. `(RelationType, None)` -- Generic match for the relationship type
3. `None` -- No template found; falls back to LLM generation or manual placeholder

## Coverage

### Active Directory ACL Abuse

| RelationType | Primary Tool | Technique |
|-------------|-------------|-----------|
| `HAS_GENERIC_ALL` | `secretsdump.py` (DCSync) | DACL abuse, full object control |
| `HAS_GENERIC_ALL` + `T1558.003` | `GetUserSPNs.py` (Kerberoast) | Targeted Kerberoasting via GenericAll |
| `HAS_GENERIC_ALL` + ADCS | `certipy` | Certificate template abuse |
| `HAS_GENERIC_WRITE` | `GetUserSPNs.py` | Set SPN then Kerberoast |
| `HAS_WRITE_DACL` | `dacledit.py` | Modify DACL to grant DCSync rights |
| `HAS_WRITE_OWNER` | `owneredit.py` | Take ownership then modify DACL |
| `CAN_FORCE_CHANGE_PASSWORD` | `rpcclient` | Force password reset |
| `CAN_READ_LAPS` | `crackmapexec` | Read LAPS passwords |
| `CAN_READ_GMSA` | `gMSADumper.py` | Dump gMSA service account passwords |
| `CAN_ADD_MEMBER` | `net rpc` / `bloodyAD` | Add user to privileged group |
| `HAS_ALL_EXTENDED_RIGHTS` | `secretsdump.py` | DCSync via extended rights |
| `OWNS` | `owneredit.py` / `dacledit.py` | Modify owned object DACL |

### Sessions and Credentials

| RelationType | Primary Tool | Technique |
|-------------|-------------|-----------|
| `HAS_SESSION` | `crackmapexec` (Pass-the-Hash) | Lateral movement with NTLM hash |

### Network Access

| RelationType | Primary Tool | Technique |
|-------------|-------------|-----------|
| `CAN_SSH` | `ssh` / `proxychains` | SSH access to target |
| `CAN_RDP` | `xfreerdp` | RDP access to target |
| `CAN_PSREMOTE` | `evil-winrm` | WinRM/PSRemote access |
| `ADMIN_TO` | `psexec.py` / `wmiexec.py` | SMB-based lateral movement |
| `CAN_EXPLOIT` | `msfconsole` (generic) | Vulnerability exploitation |

### Cloud

| RelationType | Primary Tool | Technique |
|-------------|-------------|-----------|
| `CAN_ASSUME` | `aws sts assume-role` / `az login` | Cloud role assumption (provider-aware) |
| `HAS_PERMISSION` | `aws iam` / `az role` | IAM permission escalation |
| `HAS_ROLE` | `aws iam` / `az role` | Role-based access |

### Generic

| RelationType | Primary Tool | Technique |
|-------------|-------------|-----------|
| `CAN_REACH` | `nmap` / `proxychains` | Network reachability verification |
| `HAS_ACCESS` | `ssh` / `evil-winrm` | Generic authenticated access |
| `TRUSTS` | `Get-ADTrust` / `nltest` | Domain trust enumeration |

## Placeholders

Templates use these placeholders, automatically filled from the knowledge graph:

| Placeholder | Source | Description |
|-------------|--------|-------------|
| `{target_ip}` | Target entity | IP address of the target |
| `{target_hostname}` | Target entity | Hostname of the target |
| `{target_domain}` | Target entity | Domain of the target |
| `{target_username}` | Target entity | Username on the target |
| `{domain}` | Source/target entity | Active Directory domain |
| `{username}` | Source entity | Current user's username |
| `{credential_value}` | Credential finding | Password or credential value |
| `{hash}` | Credential finding | NTLM hash |
| `{port}` | Target entity | Service port (default: 22) |
| `{vuln_id}` | Vulnerability finding | CVE identifier |
| `{metasploit_module}` | Vulnerability finding | Metasploit module path |
| `{provider}` | Cloud resource | Cloud provider (aws, azure) |
| `{target_arn}` | Cloud resource | AWS ARN |
| `{target_role}` | Cloud resource | Role name |
| `{app_id}` | Azure resource | Application ID |
| `{tenant_id}` | Azure resource | Tenant ID |
| `{source_profile}` | Source entity | AWS CLI profile name |

When a placeholder can't be filled from graph data, it remains as-is in the output (e.g., `{target_ip}`) for the operator to fill manually.

## Adding Custom Templates

Templates are defined in `src/ariadne/engine/playbook_templates.py` as entries in the `PLAYBOOK_TEMPLATES` dictionary:

```python
PLAYBOOK_TEMPLATES: dict[tuple[RelationType, str | None], PlaybookStepTemplate] = {
    (RelationType.MY_NEW_TYPE, None): PlaybookStepTemplate(
        commands=[
            {
                "tool": "mytool",
                "command": "mytool --target {target_ip} --user {username}",
                "description": "Execute my technique against the target",
                "requires_root": False,
                "requires_implant": False,
            },
        ],
        prerequisites=["Network access to {target_ip}", "Valid credentials for {username}"],
        opsec_notes=["This generates EventID 4624 logon events"],
        fallback_commands=[...],
        expected_output="Successful authentication message",
        detection_signatures=["EventID 4624 Type 3 logon from unexpected source"],
    ),
}
```

For technique-specific variants, use a tuple with the MITRE technique ID:

```python
(RelationType.HAS_GENERIC_ALL, "T1558.003"): PlaybookStepTemplate(...)
```
