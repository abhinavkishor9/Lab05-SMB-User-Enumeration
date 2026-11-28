
# Troubleshooting Notes – Lab 05: SMB User Enumeration

## 1. Overview

This document records the environment checks, startup warnings, command-entry mistake, module configuration, and SAMR error encountered during SMB user enumeration against Metasploitable 2.

The lab was performed using Ubuntu WSL, VMware Workstation, Metasploitable 2, and Metasploit Framework.

## 2. Target Network Verification

### Observation

The Metasploitable 2 network configuration was checked using:

`ifconfig`

The `eth0` interface reported:

- IPv4 address: `192.168.174.129`
- Broadcast address: `192.168.174.255`
- Subnet mask: `255.255.255.0`
- Interface state: UP

### Validation

From Ubuntu WSL:

`ping -c 4 192.168.174.129`

### Result

- Four packets transmitted.
- Four packets received.
- Zero percent packet loss.
- Average response time: 1.318 ms.

### Conclusion

Network connectivity was working. A basic network reachability failure was not observed during this exercise.

## 3. Metasploit Startup Warnings

### Observation

When `msfconsole` was launched, Ruby displayed warnings about unresolved or ambiguous gem specifications.

The affected gems were:

- `base64`
- `logger`

Multiple installed versions were listed.

### Result

Despite the warnings:

- Metasploit started successfully.
- The console displayed version `6.5.12-dev-`.
- The existing database was found and startup was attempted.
- PostgreSQL connectivity was confirmed.
- The SMB user enumeration module loaded.
- The module executed against the configured target.

### Conclusion

The Ruby warnings were non-blocking during this lab.

No gem cleanup, package modification, or Ruby environment changes were required.

**Troubleshooting lesson:** A startup warning should not automatically be treated as a functional failure. First establish whether it prevents the required operation.

## 4. Database Connectivity

### Observation

During Metasploit startup, the following message appeared:

`Existing database found, attempting to start it`

### Validation

The database connection was checked using:

`db_status`

### Result

`Connected to msf. Connection type: postgresql.`

### Conclusion

PostgreSQL was available and connected to Metasploit.

No database reinitialization or repair was required.

## 5. Console Command Entry Mistake

### Observation

The following text was entered directly into the Metasploit console:

`Review available options`

The console returned:

`[-] Unknown command: Review. Run the help command for more details.`

### Cause

The text was an instruction or explanation rather than a valid Metasploit command.

### Correct Command

`show options`

### Result

The module options were subsequently displayed successfully.

### Conclusion

This was a command-entry mistake and did not affect the target, module configuration, or database.

## 6. SMB User Enumeration Configuration

### Observation

The module was selected:

`auxiliary/scanner/smb/smb_enumusers`

The initial options showed:

- RHOSTS was empty.
- RPORT was 445.
- DB_ALL_USERS was false.
- SMBUser and SMBPass were empty.
- THREADS was 1.

### Actions

The target was configured:

`set RHOSTS 192.168.174.129`

The database storage option was explicitly retained as disabled:

`set DB_ALL_USERS false`

The configuration was reviewed using:

`show options`

### Result

The final configuration showed:

- RHOSTS: `192.168.174.129`
- RPORT: `445`
- DB_ALL_USERS: `false`
- SMBDomain: `.`
- SMBUser: Empty
- SMBPass: Empty
- THREADS: `1`

### Conclusion

The module configuration was correct for the intended target and the selected unauthenticated/default-credential attempt. No explicit username or password was supplied.

## 7. SAMR Connection Failure

### Observation

When the module was executed using:

`run`

It returned the following error twice:

`SAMR connection failed`

The associated status code was:

`STATUS_OBJECT_NAME_NOT_FOUND`

### Result

The scanner did not return user account information.

The module subsequently reported that it had scanned one of one hosts and completed execution.

### Interpretation

The target responded to the module's SAMR-related request with an unexpected status code.

The output establishes that the requested enumeration operation failed. It does not establish the exact underlying reason.

### Important Distinction

The scanner completion message does not mean user enumeration succeeded.

Similarly, the absence of returned usernames does not prove that no user accounts exist on the target.

### Troubleshooting Lesson

Preserve the exact status code and investigate the SAMR request path before changing target configuration or assuming an authentication problem.

## 8. Possible Follow-Up Checks

The following checks were not performed as part of this lab, but may be useful during a separate troubleshooting exercise:

- Review the SMB and RPC services available on the target.
- Examine the SAMR-related connection path used by the Metasploit module.
- Review the target's Samba configuration.
- Compare the module's behavior against another authorized enumeration method.
- Examine whether a different supported connection method produces a different result.

These are possible investigation paths, not established causes of the observed failure.

## 9. Issues That Did Not Occur

The following problems were not encountered:

- Target connectivity failure.
- Metasploit console startup failure.
- PostgreSQL connection failure.
- Module loading failure.
- Missing target configuration after setup.
- Scanner process termination.

The actual failure occurred during the SAMR enumeration attempt.

## 10. Final Status

| Component | Status |
|---|---|
| Metasploitable VM | Running |
| Target IP verification | Successful |
| WSL-to-target connectivity | Successful |
| Metasploit startup | Successful |
| PostgreSQL connection | Successful |
| SMB module selection | Successful |
| Target configuration | Successful |
| SAMR enumeration | Unsuccessful |
| Usernames collected | None returned |
| Scanner execution | Completed with SAMR errors |

## 11. Key Takeaway

The lab demonstrated that successful network connectivity and successful Metasploit execution do not guarantee successful account enumeration.

The `STATUS_OBJECT_NAME_NOT_FOUND` response was recorded as the observed SAMR failure. Its exact cause remains unverified.

Accurate troubleshooting requires separating environment health, module execution, protocol-level communication, and successful information retrieval.
