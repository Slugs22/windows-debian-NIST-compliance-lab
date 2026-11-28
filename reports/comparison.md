# Windows 11 vs Debian 13 Compliance Comparison Report

## Overview
This report compares the NIST compliance assessment results between
Windows 11 Enterprise and Debian 13 across two different security
benchmarks appropriate for each operating system.

## Environment Summary

| Item | Windows 11 | Debian 13 |
|------|-----------|-----------|
| Edition | Enterprise | Trixie (Stable) |
| Benchmark | Microsoft SCT v25H2 | SSG Debian 12 (closest available) |
| Assessment Tool | PowerShell verify.ps1 | OpenSCAP 1.4.2 OVAL |
| Hypervisor | VirtualBox | VirtualBox |

## Results Summary

| Metric | Windows 11 | Debian 13 |
|--------|-----------|-----------|
| Total Controls Assessed | 8 | 579 |
| Baseline Pass | N/A (pre-hardening) | 255 (44.0%) |
| Post-Hardening Pass | 7 (87.5%) | 356 (61.5%) |
| Open Findings | 1 | 10 |
| Critical Open Findings | 0 | 0 |

## Key Differences

### Benchmark Availability
- Windows 11 has an official Microsoft Security Compliance Toolkit
  with automated installation script
- Debian 13 has no official SCAP content yet - Debian 12 content
  was used as closest reference

### Hardening Approach
- Windows 11: Single script (Baseline-LocalInstall.ps1) applied all
  settings via LGPO.exe in one operation
- Debian 13: Manual incremental hardening across multiple rounds
  with testing between each change

### Assessment Method
- Windows 11: PowerShell script checking 8 key NIST SP 800-53 controls
- Debian 13: OpenSCAP OVAL evaluation against 579 rules

### Challenges
- Windows 11: BitLocker not available in VM (no TPM)
- Debian 13: Tooling gap for Debian 13, PAM lockout incident,
  kernel parameter conflicts with apt

## NIST SP 800-53 Control Coverage

| Control | Windows 11 | Debian 13 |
|---------|-----------|-----------|
| AC-2 Account Management | PASS | Configured |
| AC-7 Unsuccessful Logins | PASS | Configured |
| AC-11 Session Timeout | N/A | Configured |
| AC-17 Remote Access | N/A | SSH Hardened |
| AU-2 Audit Events | PASS | auditd Configured |
| CM-6 Configuration Settings | Applied | Applied |
| CM-7 Least Functionality | PASS | Modules Disabled |
| IA-5 Authenticator Management | PASS | Configured |
| SC-5 Denial of Service | PASS | Firewall + sysctl |
| SC-28 Protection at Rest | FAIL (VM) | N/A |
| SI-3 Malicious Code | PASS | AppArmor |
| SI-7 Software Integrity | N/A | AIDE Configured |

## Lessons Learned

### Applicable to Both Environments
1. Research the benchmark before running any commands
2. Take snapshots before every major change
3. Test authentication changes with a second open terminal
4. Document everything including failures and exceptions
5. Automation is a tool not the authority - manual review required

### Windows Specific
1. Microsoft SCT provides excellent automation for Windows hardening
2. LGPO.exe makes standalone (non-domain) hardening practical
3. Security baseline significantly restricts admin privileges

### Linux Specific
1. PAM changes are high risk - always have a recovery plan
2. Kernel parameters can conflict with system tools
3. Use distribution package management (pam-auth-update) over direct edits
4. SCAP content lags behind OS releases

## Conclusion
Both VMs demonstrate strong security posture post-hardening. Windows 11
benefits from mature official tooling while Debian 13 required more manual
work due to being a newer release without official SCAP content. Both
approaches are valid and demonstrate real-world compliance assessment skills
applicable to government and enterprise environments.
