# CLAUDE.md - eip-pocs-and-cves-2027

## Overview

Public 2027 collection of CVE proof-of-concept exploits and reproduction lab environments produced by [Exploit Intel](https://exploit-intel.com) workflows. Packages published in 2026 live in [`exploitintel/eip-pocs-and-cves-2026`](https://github.com/exploitintel/eip-pocs-and-cves-2026).

Each entry is a self-contained package: vulnerable and fixed targets (when a vendor fix exists), standalone PoC scripts, root cause analysis, and - when the fix looked narrow - a bypass review.

## Architecture

Each CVE directory is completely self-contained. There are no shared libraries or cross-CVE dependencies.

> **Self-contained means independent, not that every byte is vendored.** Small fixtures and upstream artifacts (plugin zips, npm tarballs, <= 10 MiB) may ship inside the package so builds survive link rot. Large inputs (vendor source trees, VM images, toolchains, or packages exceeding 500 files / 50 MiB total) must be fetched at build time from pinned, SHA-256-verified URLs so drift fails the build loudly rather than silently producing the wrong target.

```
eip-pocs-and-cves-2027/
├── README.md                    # Root index - CVE table, setup, related reading
├── CVE-YYYY-XXXXX/
│   ├── README.md                # Writeup - root cause, attack chain, fix analysis
│   ├── poc/
│   │   ├── poc.py               # Standalone exploit
│   │   └── control_test.py      # Control verification when applicable
│   ├── Dockerfile.vulnerable
│   ├── Dockerfile.patched       # When applicable
│   ├── docker-compose.yml
│   ├── intel_brief.md
│   ├── vulnerability_analysis.md
│   ├── poc_verification_report.md
│   └── bypass_analysis.md       # When fix did not hold
└── ...
```

## Adding a New CVE Entry

To publish a new entry:
1. Copy the generated `CVE-YYYY-XXXXX/` directory into the repo root
2. Insert its 3-column row into the `## CVE index` table in `README.md` (sorted by numeric CVSS descending, `N/A` last)
3. Update the summary sentence immediately below the table (`<bypass> of the <total> indexed packages record a bypass or incomplete-fix finding.`)
4. Open a branch and pull request; never push directly to `main`

The root `.gitignore` applies only at the repository root so it cannot hide package files. Review `git diff --cached --name-only` before committing. CI enforces `.github/scripts/check_package_ignore.py`, rejecting root-unanchored ignore rules, generated runtime artifacts (`poc-run-logs/`, `__pycache__/`, `*.pid`, `*.pyc`, `.DS_Store`, `reg-page-id.txt`), and vendored package file explosions (`> 500` files in one `CVE-*/` directory).
