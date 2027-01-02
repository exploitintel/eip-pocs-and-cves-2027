<p align="center">
  <a href="https://exploit-intel.com"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/exploitintel/exploitintel@main/.github/assets/eip-hero-banner.png">
    <img src="https://cdn.jsdelivr.net/gh/exploitintel/exploitintel@bba64b7c4f65c8d1a5c6ee7d8f43c68b23283790/.github/assets/eip-hero-banner-light.svg" alt="Exploit Intelligence Platform" width="100%">
  </picture></a>
</p>

<h1 align="center">EIP PoCs and CVEs (2027)</h1>

<p align="center"><strong>CVE-focused PoC material, labs, and source-backed research published in 2027 from Exploit Intel workflows.</strong></p>

<p align="center">
  <a href="https://exploit-intel.com"><img src="https://img.shields.io/badge/Exploit_Intel-platform-1689d8.svg" alt="Exploit Intelligence Platform"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16b8c4.svg" alt="MIT License"></a>
</p>

> **2026 archive:** Research packages published in 2026 (365 CVEs) live in [`exploitintel/eip-pocs-and-cves-2026`](https://github.com/exploitintel/eip-pocs-and-cves-2026).

This repository publishes packages produced in 2027 by Exploit Intel research workflows (regardless of the CVE identifier year).

Each directory groups the material produced for one CVE: source-backed analysis,
Docker or VM lab definitions, PoC code, recorded test results, fix assessment,
and any bypass research. Exact contents vary by target, so the per-CVE README
is the authority for setup, scope, and observed results.

Treat every script, container, and acquired dependency as untrusted offensive
security material. Review it before use and run it only in an isolated
environment that you own or are explicitly authorized to test.

**Browse:** [CVE index](#cve-index) | [Package layout](#typical-package-layout) |
[Setup](#setup) | [Usage](#usage) |
[How entries are produced](#how-entries-are-produced) |
[Related reading](#related-reading)

## CVE index

| CVE | Research package | CVSS |
|:----|:-----------------|:----:|
| [CVE&#8209;2026&#8209;122709](CVE-2026-122709/) | **PocSmith research package** | **8.8** |
| [CVE&#8209;2026&#8209;129200](CVE-2026-129200/) | **PocSmith research package** | **8.8** |
| [CVE&#8209;2026&#8209;129193](CVE-2026-129193/) | **PocSmith research package** | **8.8** |
| [CVE&#8209;2026&#8209;122632](CVE-2026-122632/) | **PocSmith research package** | **8.2** |
| [CVE&#8209;2026&#8209;125557](CVE-2026-125557/) | **PocSmith research package** | **7.8** |
| [CVE&#8209;2026&#8209;122184](CVE-2026-122184/) | **PocSmith research package** | **7.8** |
| [CVE&#8209;2026&#8209;122295](CVE-2026-122295/) | **PocSmith research package** | **7.8** |
| [CVE&#8209;2026&#8209;122594](CVE-2026-122594/) | **PocSmith research package** | **7.8** |
| [CVE&#8209;2026&#8209;135274](CVE-2026-135274/) | **Apache Karaf: viewer-role console user bypasses shell ACL via Gogo reflection redirection (RCE arbitrary file write)** | **N/A** |
| [CVE&#8209;2026&#8209;109880](CVE-2026-109880/) | **WordPress Elementor Website Builder plugin &lt;= 4.4.3 - Cross Site Request Forgery (CSRF) vulnerability** | **N/A** |
| [CVE&#8209;2026&#8209;77208](CVE-2026-77208/) | **Flowable through 8.0.0 Authenticated RCE via REST Variable Deserialization** | **N/A** |
| [CVE&#8209;2026&#8209;163604](CVE-2026-163604/) | **Unauthenticated RCE and SQL injection via GraphQL "relatedTo" arguments** | **N/A** |
| [CVE&#8209;2026&#8209;102614](CVE-2026-102614/) | **Tcpreplay: Heap buffer overflow via sizeof(pointer) bounds-check bug in tcprewrite fragroute tcp\_opt module** | **N/A** |
| [CVE&#8209;2026&#8209;153051](CVE-2026-153051/) | **Improper privilege management and symlink following in disk devices and ID mapping in LXD** | **N/A** |
| [CVE&#8209;2026&#8209;10586](CVE-2026-10586/) | **Gutenberg Essential Blocks – Page Builder for Gutenberg Blocks &amp; Patterns &lt;= 6.1.3 - Authenticated (Author+) Server-Side Request Forgery** | **N/A** |
| [CVE&#8209;2026&#8209;78003](CVE-2026-78003/) | **Mailgun for WordPress &lt;= 2.2.0 - Unauthenticated Server-Side Request Forgery (SSRF) via 'addresses' Array Keys** | **N/A** |
| [CVE&#8209;2026&#8209;160184](CVE-2026-160184/) | **HestiaCP SSH Key Deletion v-delete-user-ssh-key os command injection** | **N/A** |
| [CVE&#8209;2026&#8209;124757](CVE-2026-124757/) | **Needrestart: needrestart: local privilege escalation** | **N/A** |
| [CVE&#8209;2026&#8209;156503](CVE-2026-156503/) | **TranslatePress – Translate Multilingual sites with AI Translation &lt;= 3.4.3 - Unauthenticated Account Takeover via Password Reset Link Disclo** | **N/A** |
| [CVE&#8209;2026&#8209;97727](CVE-2026-97727/) | **ONLYOFFICE Document Server Path Traversal Leading to Arbitrary File Write** | **N/A** |

0 of the 20 indexed packages record a bypass or incomplete-fix finding.

## Typical package layout

```
CVE-YYYY-XXXXX/
├── README.md                    # Full writeup - root cause, attack chain, fix analysis
├── Dockerfile.vulnerable        # Vulnerable target container
├── docker-compose.yml           # One command to stand up the lab
├── intel_brief.md               # CVE intelligence from EIP
├── vulnerability_analysis.md    # Root cause trace and fix assessment
├── lab_build_report.md          # Lab setup details and runtime notes
├── poc_verification_report.md   # Test results: vulnerable vs patched
├── exploit.py / poc.py / *.rb   # Standalone PoC files (layout varies by target)
├── docker-compose-patched.yml   # Optional patched-target lab for bypass analysis
├── bypass_analysis.md           # Optional, when the fix did not hold
└── screenshots / setup helpers  # Optional assets and helper scripts
```

Each CVE directory is designed as an independent package. There are no shared
cross-CVE runtime libraries.

## Setup

There is no repository-wide install step. Most labs require:

- Docker + Docker Compose
- Python 3 (for running PoC scripts)

Individual packages can require additional target-specific setup. Check their
README before building or running anything.

## Usage

Use these materials only in an isolated environment you control. Do not run
them against third-party systems without explicit written authorization.

Start with the per-CVE README. Most Docker-backed entries follow this pattern:

```bash
cd CVE-YYYY-XXXXX

# Build and run the lab
docker compose build
docker compose up -d

# Read the target-specific instructions
sed -n '1,200p' README.md

# Run the exploit command documented for that lab
# Examples vary by target: python3 poc.py, python3 exploit.py, ruby exploit.rb, etc.

# Tear it down
docker compose down
```

Check the individual README for exploit filename, ports, credentials, patched-target workflow, and any required helper setup.

## How entries are produced

Packages come out of supervised Exploit Intel research runs backed by the [EIP MCP server](https://exploit-intel.com/blog/posts/introducing-eip-mcp-server/) for vulnerability intelligence.

An operator decides what enters the queue, when labs run, which model provider is used, whether the evidence is strong enough, and whether anything is published at all.

A run moves through these phases:

1. **Intel** - Pull CVE intelligence from EIP, clone the repo, identify the vulnerable version
2. **Source review** - Read the fix diff, trace the vulnerable code path, assess fix completeness
3. **Lab build** - Generate the container definitions and stand up isolated vulnerable and fixed controls
4. **Bounded proof** - Write the PoC and validate it against the vulnerable target, then against the fixed one
5. **Bypass and variant analysis** *(conditional)* - Where the fix looks narrow, try to break the patched target
6. **QA and independent claim review** - Check the evidence supports every claim made
7. **Publication package** *(optional)* - Prepare the writeup and material an operator can choose to publish

### Publishing a new entry

To publish a new CVE entry:
1. Copy the generated `CVE-YYYY-XXXXX/` directory into the repo root
2. Add an entry to the CVE table in `README.md` (sorted by CVSS descending within each score tier)
3. Update the summary line at the bottom of the table if bypass count changed
4. Branch, PR, review - never push directly to `main`

**Never push directly to `main`.** All changes go through a branch and PR.

```bash
git checkout -b <branch-name>
# make changes
git push origin <branch-name>
gh pr create
```

PRs require review before merge.

## Related reading

The full story, in order:

1. [Building an Exploit Intelligence Platform from Scratch](https://exploit-intel.com/blog/posts/building-exploit-intel-from-scratch/)
2. [Introducing the EIP MCP Server](https://exploit-intel.com/blog/posts/introducing-eip-mcp-server/)
3. [From CVE to Bypass with MCP](https://exploit-intel.com/blog/posts/from-cve-to-bypass-with-mcp/)
4. [CVEForge: From Shannon to Autonomous PoC](https://exploit-intel.com/blog/posts/cveforge-from-shannon-to-autonomous-poc/)
5. [Zero to RCE: Autonomous Exploit Development Across Three Vulnerability Classes](https://exploit-intel.com/blog/posts/zero-to-rce-autonomous-exploit-development/)
6. [Five CVEs, Three Bypasses: A Java Case Study](https://exploit-intel.com/blog/posts/five-cves-three-bypasses-java-case-study/)
7. [Foreman Command Injection and Telnetd Privilege Escalation](https://exploit-intel.com/blog/posts/two-cves-two-outcomes-foreman-command-injection-telnetd-privilege-escalation/)
8. [WinForge vs. the Windows Kernel: Hunting CVE-2026-24289](https://exploit-intel.com/blog/posts/cve-2026-24289-winforge-kernel-iocp-race-condition/)
9. [CVE-2026-41940: cPanel & WHM Pre-Auth RCE - Two Write Paths, One Filter](https://exploit-intel.com/blog/posts/cve-2026-41940-cpanel-whm-auth-bypass/)
10. [EIP v3: The Exploit Database We Meant to Build](https://exploit-intel.com/blog/posts/eip-v3-the-exploit-database-we-meant-to-build/)

## Disclaimer

These proof-of-concept materials are provided for **authorized security testing and educational purposes only**. They exist to help defenders understand, detect, and remediate vulnerabilities in their environments.

**Do not** use these tools against systems you do not own or have explicit written authorization to test. Unauthorized access to computer systems is illegal in most jurisdictions.

The authors assume no liability for misuse. This project follows responsible disclosure practices.

## License

[MIT](LICENSE)
