# Debian 13 Compliance Assessment Report

## Executive Summary
A Debian 13 "Trixie" VM was hardened against the SCAP Security Guide (SSG)
Debian 12 benchmark, the closest available reference since no official Debian
13 SCAP content exists. The assessment resulted in 356 of 579 rules passing
post-hardening, up from 255 at baseline — an improvement of 101 rules (39.6%
improvement from baseline).

## Environment
- OS: Debian 13 "Trixie" with XFCE desktop
- VM: Oracle VirtualBox
- Benchmark: SCAP Security Guide (SSG) for Debian 12 (closest available)
- Assessment Tool: OpenSCAP 1.4.2 OVAL evaluation
- Assessment Date: 2026-11-19
- Assessor: Self-assessed lab environment

## Important Tooling Limitation
No official SCAP content exists for Debian 13 at time of assessment.
The Debian 12 SSG content was used as the closest available reference.
The XCCDF profile scan returned all rules as notapplicable due to CPE
platform mismatch. OVAL-only scanning was used instead, which produced
meaningful results but may not reflect exact Debian 13 behavior.
This limitation is documented in docs/exceptions.md.

## Methodology
1. Captured baseline OVAL scan (255 passing, 370 failing)
2. Applied hardening in multiple rounds
3. Documented lockout incident and recovery
4. Applied additional hardening after recovery
5. Ran final post-hardening scan
6. Documented all open findings in POA&M

## Results Summary
- Total Rules Evaluated: 579
- Baseline Pass: 255 (44.0%)
- Post-Hardening Pass: 356 (61.5%)
- Improvement: 101 rules (+17.5%)
- Final Fail: 223 (38.5%)

## Hardening Applied

### Packages Installed
- auditd, audispd-plugins - System audit logging
- openssh-server - SSH server (hardened)
- rsyslog, rsyslog-gnutls - System logging with TLS support
- chrony - NTP time synchronization
- postfix - Mail transfer agent
- aide - File integrity monitoring
- ufw - Uncomplicated Firewall
- libpam-pwquality - Password quality checking
- libpam-apparmor - AppArmor PAM integration
- gnutls-bin - TLS utilities

### Services Configured
- auditd - Comprehensive audit rules applied
- SSH - Full hardening applied (no root login, protocol 2, etc)
- ufw - Default deny incoming, SSH rate limited
- chrony - Syncing with time.nist.gov
- AppArmor - Enabled and enforcing

### Kernel Hardening
- ASLR enabled (randomize_va_space=2)
- Protected hardlinks and symlinks
- IPv6 disabled
- IP forwarding disabled
- SYN cookies enabled
- ARP hardening applied
- BPF JIT hardening applied
- Spectre/Meltdown mitigations in GRUB

### Account Security
- Password minimum length: 14 characters
- Password complexity: 4 character classes required
- Password expiration: 60 days
- Account lockout: 5 attempts, 15 minute lockout
- Session timeout: 900 seconds
- Umask: 027

### File Integrity
- AIDE database initialized and updated post-hardening
- Daily AIDE checks configured via cron

## Open Findings Summary
10 findings remain open - see debian/poam.md for full details:
- 1 partition limitation (VM environment)
- 1 SELinux not applicable (Debian uses AppArmor)
- 2 contradictory SSH rules
- 1 kernel recompilation required
- 1 no remote log server available
- 2 Debian 13 vs Debian 12 tooling gaps (PAM)
- 1 apt sources version mismatch
- 1 lockout incident (resolved)

## Challenges Encountered
1. No Debian 13 SCAP content available - used Debian 12 as reference
2. CPE platform mismatch caused all XCCDF rules to show notapplicable
3. PAM faillock configuration caused system lockout - recovered via snapshot
4. kernel.unprivileged_bpf_disabled caused apt HTTP transport to fail
5. noexec in sudoers prevented apt from running child processes

## Conclusion
The Debian 13 VM demonstrates significant security improvement from baseline
with 61.5% of assessed rules passing post-hardening. The main limitations
are tooling gaps due to Debian 13 being too new for official SCAP content,
and VM environment constraints. All open findings are documented with
compensating controls and remediation plans.
