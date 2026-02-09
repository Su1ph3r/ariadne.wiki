# Supported Tools

Ariadne includes 45+ parsers covering the full penetration testing lifecycle.

## Network and Infrastructure

| Tool | Parser Name | Output Formats |
|------|-------------|----------------|
| Nmap | `nmap` | XML |
| Masscan | `masscan` | JSON, XML |
| Nessus | `nessus` | .nessus XML |
| OpenVAS/GVM | `openvas` | XML |
| Qualys | `qualys` | XML, CSV |
| Nuclei | `nuclei` | JSON, JSONL |
| TestSSL | `testssl` | JSON |
| Shodan | `shodan` | JSON |
| Censys | `censys` | JSON |
| RustScan | `rustscan` | JSON, TXT |

## Active Directory Enumeration

| Tool | Parser Name | Output Formats |
|------|-------------|----------------|
| BloodHound/SharpHound | `bloodhound` | JSON |
| CrackMapExec/NetExec | `crackmapexec` | JSON |
| Certipy | `certipy` | JSON |
| PingCastle | `pingcastle` | XML |
| LDAPDomainDump | `ldapdomaindump` | JSON |
| ADRecon | `adrecon` | CSV |
| PlumHound | `plumhound` | CSV, JSON |
| Grouper2 | `grouper2` | JSON |
| Enum4linux | `enum4linux` | TXT |
| SMBMap | `smbmap` | TXT, JSON |
| windapsearch | `windapsearch` | TXT, JSON |
| ldeep | `ldeep` | JSON, TXT |
| rpcclient | `rpcclient` | TXT |

## Active Directory Attacks

| Tool | Parser Name | Output Formats |
|------|-------------|----------------|
| Impacket (secretsdump, etc.) | `impacket` | TXT |
| Rubeus | `rubeus` | TXT |
| Mimikatz | `mimikatz` | TXT |
| Kerbrute | `kerbrute` | TXT |
| Responder | `responder` | TXT |
| ntlmrelayx | `ntlmrelayx` | LOG |
| mitm6 | `mitm6` | TXT, LOG |
| Snaffler | `snaffler` | TXT, JSON |

## C2 Frameworks

| Tool | Parser Name | Output Formats |
|------|-------------|----------------|
| Cobalt Strike | `cobaltstrike` | LOG, JSON |
| Sliver | `sliver` | JSON |
| Havoc | `havoc` | JSON, LOG |
| Mythic | `mythic` | JSON |

## Post-Exploitation

| Tool | Parser Name | Output Formats |
|------|-------------|----------------|
| Seatbelt | `seatbelt` | TXT, JSON |
| SharpUp | `sharpup` | TXT |
| Watson | `watson` | TXT |
| PowerView/SharpView | `powerview` | TXT |

## Reconnaissance

| Tool | Parser Name | Output Formats |
|------|-------------|----------------|
| Amass | `amass` | JSON, TXT |
| Subfinder | `subfinder` | JSON, TXT |
| httpx | `httpx` | JSON |
| EyeWitness | `eyewitness` | XML, JSON |

## Cloud

| Tool | Parser Name | Output Formats |
|------|-------------|----------------|
| AzureHound | `azurehound` | JSON |
| Metasploit | `metasploit` | XML, JSON |

## Auto-Detection

When `parsers.auto_detect` is enabled (default), Ariadne automatically identifies file types by:

1. **File extension matching** against each parser's `file_patterns`
2. **Content sniffing** via `can_parse()` for ambiguous file types

You can restrict which parsers are active via the `parsers.enabled` config option, or leave it empty to enable all.
