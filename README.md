# Windows & Debian NIST Compliance Lab

## Overview
This lab demonstrates security hardening and compliance assessment across two
operating system environments: Windows 11 Enterprise and Debian 13. Each VM is
independently hardened and assessed against an appropriate security benchmark.

## Results Summary

| VM | Benchmark | Result |
|----|-----------|--------|
| Windows 11 Enterprise | Microsoft SCT v25H2 | 7/8 controls passing (87.5%) |
| Debian 13 | SSG Debian 12 (closest available) | 356/579 rules passing (61.5%) |

## Benchmarks Used
- **Windows 11 Enterprise:** Microsoft Security Compliance Toolkit v25H2
- **Debian 13:** SCAP Security Guide for Debian 12 (Debian 13 content not yet available)

## Environment
- **Hypervisor:** Oracle VirtualBox
- **Host OS:** Windows
- **VM 1:** Windows 11 Enterprise
- **VM 2:** Debian 13 "Trixie" with XFCE desktop

## Repository Structurechmark applied to Debian 12 with document gaps)

## Environement
- **Hypervisor:** Oracle Virtualbox
- **Host OS:** Windows
- **VM 1:** Windows 11 Enterprise
- **VM 2:** Debian 13 with XFCE desktop

## Known Limitations
- Windows 11 Enterprise lacks some GPO setting available in domain joined environments. All settings applied via registry edits and are documented.
- Debian 13 does not yet have an official CIS Benchmark. THe Debian 12 CIS benchmark is used as closest reference. ALl gaps are documented.

## Repository Structure
- windows/ - Windows 11 hardening scripts and evidence
- debian/ - Debian hardening scripts and evidence
- reports/ - Compliance scna results and analysis
- docs/ - Methodology, exceptions, and risk analysis

## Methodology
1. Take baseline snapshot of clean VM
2. Run initial compliance scan and document baseline score
3. Apply hardening configurations incrementally
4. Run post-hardening scan
5. Document remaining findings with POA&M
6. Create comparison report

## Key Findings

### Windows 11
- Microsoft SCT baseline applied successfully via LGPO.exe
- Security baseline significantly restricts admin privileges
- BitLocker not applicable in VM environment (no TPM)
- 7/8 key NIST controls passing post-hardening

### Debian 13
- No official SCAP content for Debian 13 - used Debian 12 as reference
- 101 additional rules passing after hardening vs baseline
- PAM lockout incident documented and recovered via snapshot
- Kernel hardening, SSH hardening, auditd, AIDE all configured

## Known Limitations
- Windows 11 is standalone (non-domain) - some domain controls not applicable
- Debian 13 has no official SCAP content yet - Debian 12 used as reference
- VM environment limits hardware-dependent controls (TPM, separate partitions)
- No remote log server or PKI infrastructure available

## Tools Used
- Microsoft Security Compliance Toolkit (Windows)
- LGPO.exe (Windows GPO application)
- OpenSCAP 1.4.2 (Linux scanning)
- SCAP Security Guide - Debian 12 (Linux benchmark content)
- AIDE (Linux file integrity monitoring)
- ufw (Linux firewall)gurations
5. Run post-hardening can
6. Document remaining findings with POA&M
