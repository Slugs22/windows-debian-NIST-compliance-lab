# Debian 13 - Plan of Action and Milestones (POA&M)

## Overview
This document tracks open findings from the Debian 13 NIST compliance
assessment. The Debian 12 SSG benchmark was used as the closest available
reference since no Debian 13 content exists yet.

## Open Findings

### POA&M-DEB-001
- **Control:** Various partition rules
- **Finding:** /home /tmp /var /var/log /var/log/audit not on separate partitions
- **Severity:** Low
- **Reason:** VM was installed with a single partition. Repartitioning would
  require reinstallation.
- **Compensating Controls:** tmpfs mounts with noexec/nosuid/nodev applied
  to /tmp and /dev/shm
- **Remediation:** Use separate partitions in production installations
- **Target Date:** N/A - Lab environment limitation

### POA&M-DEB-002
- **Control:** SELinux rules
- **Finding:** SELinux not enabled
- **Severity:** Medium
- **Reason:** Debian uses AppArmor not SELinux. These rules do not apply
  to Debian systems.
- **Compensating Controls:** AppArmor is enabled and enforcing
- **Remediation:** Not applicable - wrong MAC framework for Debian
- **Target Date:** N/A - Not Applicable

### POA&M-DEB-003
- **Control:** service_sshd_disabled
- **Finding:** SSH server is running
- **Severity:** Low
- **Reason:** Contradictory requirement - other rules require SSH to be
  hardened and running. SSH is required for remote administration.
- **Compensating Controls:** SSH is fully hardened per sshd_config
- **Remediation:** Not applicable - contradictory requirement
- **Target Date:** N/A - Contradictory rule

### POA&M-DEB-004
- **Control:** package_openssh-server_removed
- **Finding:** OpenSSH server is installed
- **Severity:** Low
- **Reason:** SSH server is required for remote administration and other
  STIG rules require it to be hardened
- **Compensating Controls:** SSH fully hardened per sshd_config
- **Remediation:** Not applicable - contradictory requirement
- **Target Date:** N/A - Contradictory rule

### POA&M-DEB-005
- **Control:** kernel_config rules
- **Finding:** Multiple kernel configuration checks failing
- **Severity:** Medium
- **Reason:** Requires recompiling the kernel with specific configuration
  options. Not feasible in a lab environment.
- **Compensating Controls:** Runtime kernel hardening applied via sysctl
- **Remediation:** Use a pre-hardened kernel in production
- **Target Date:** N/A - Lab environment limitation

### POA&M-DEB-006
- **Control:** rsyslog_remote_* rules
- **Finding:** No remote log server configured
- **Severity:** Medium
- **Reason:** No remote syslog server available in this lab environment
- **Compensating Controls:** Local logging fully configured with rsyslog
- **Remediation:** Configure remote syslog server when infrastructure available
- **Target Date:** N/A - Infrastructure not available

### POA&M-DEB-007
- **Control:** PAM password complexity rules
- **Finding:** pam_pwquality scanner checks failing
- **Severity:** Medium
- **Reason:** Debian 13 uses different PAM module paths than Debian 12.
  Settings are configured in /etc/security/pwquality.conf but the
  Debian 12 scanner content looks in different locations.
- **Compensating Controls:** pwquality.conf configured with NIST requirements
- **Remediation:** Will be resolved when Debian 13 SSG content is released
- **Target Date:** N/A - Tooling gap

### POA&M-DEB-008
- **Control:** PAM faillock rules
- **Finding:** pam_faillock scanner checks failing
- **Severity:** Medium
- **Reason:** Debian 13 PAM faillock integration differs from Debian 12.
  faillock.conf is configured but scanner looks for different PAM stack
  configuration.
- **Compensating Controls:** faillock.conf configured with 5 attempt lockout
- **Remediation:** Will be resolved when Debian 13 SSG content is released
- **Target Date:** N/A - Tooling gap

### POA&M-DEB-009
- **Control:** apt_sources_list_official
- **Finding:** Official apt sources check failing
- **Severity:** Low
- **Reason:** Debian 13 uses trixie repositories while the Debian 12
  content checks for bookworm repositories
- **Compensating Controls:** Official Debian trixie repositories in use
- **Remediation:** Will be resolved when Debian 13 SSG content is released
- **Target Date:** N/A - Tooling gap

### POA&M-DEB-010
- **Control:** Lockout during hardening
- **Finding:** System was locked out during PAM configuration
- **Severity:** High
- **Reason:** PAM faillock configuration caused authentication failure
- **Compensating Controls:** System restored via snapshot, PAM reconfigured
  using pam-auth-update instead of direct file editing
- **Remediation:** Always test PAM changes with a second open terminal
- **Target Date:** Resolved - 2026-11-19

## Lessons Learned
- Always change password before applying PAM changes
- Always keep a second terminal open when modifying PAM
- Use pam-auth-update instead of editing PAM files directly
- Test each change incrementally before proceeding
- Take snapshots before every major change
