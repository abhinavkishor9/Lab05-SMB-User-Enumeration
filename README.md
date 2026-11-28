# Lab 05 – SMB User Enumeration
## Overview

This lab examines whether user account information can be obtained from an SMB service using the Metasploit Framework.

Following the SMB service enumeration and share enumeration exercises, this investigation focuses on the Security Account Manager Remote (SAMR) interface and the possibility of identifying user accounts through SMB.

The Metasploit auxiliary module `auxiliary/scanner/smb/smb_enumusers` was selected and executed against the Metasploitable 2 target.

The module attempted to communicate with the SAMR service but returned `STATUS_OBJECT_NAME_NOT_FOUND`. No user accounts or domain details were successfully enumerated.

The exercise was useful for understanding both the purpose and limitations of SMB user enumeration.

## Lab Environment

| Component | Details |
|---|---|
| Attacker environment | Ubuntu 24.04 under WSL |
| Target | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Target network interface | eth0 |
| Framework | Metasploit Framework |
| Metasploit version | 6.5.12-dev- |
| Database | PostgreSQL |
| Auxiliary module | auxiliary/scanner/smb/smb_enumusers |
| Target port configured | TCP 445 |
| Enumeration interface | SAMR |

## Objectives

- Understand the purpose of SMB user enumeration.
- Understand the role of SAMR in remote account information queries.
- Use Metasploit's SMB user enumeration module.
- Configure the target and review module options.
- Execute an account enumeration attempt.
- Interpret SAMR errors and unsuccessful enumeration results.
- Distinguish enumeration failure from the absence of user accounts.
- Document findings without assuming authentication or compromise.

## Activities Performed

1. Verified the Metasploitable 2 network configuration using `ifconfig`.
2. Confirmed the target IP address as `192.168.174.129`.
3. Tested connectivity from Ubuntu WSL using `ping`.
4. Launched Metasploit Framework.
5. Verified the PostgreSQL connection using `db_status`.
6. Selected `auxiliary/scanner/smb/smb_enumusers`.
7. Reviewed module information using `info`.
8. Examined the available options using `show options`.
9. Configured `RHOSTS` with the target IP.
10. Kept `DB_ALL_USERS` disabled.
11. Executed the enumeration module.
12. Analyzed the returned SAMR connection error.

## Module Configuration

| Option | Configured or observed value |
|---|---|
| RHOSTS | 192.168.174.129 |
| RPORT | 445 |
| DB_ALL_USERS | false |
| SMBDomain | . |
| SMBUser | Not configured |
| SMBPass | Not configured |
| THREADS | 1 |

No explicit SMB username or password was supplied.

## Execution Result

The module attempted SAMR communication with the target and returned the following error twice:

```text
[-] 192.168.174.129:445 - SAMR connection failed:
Msf::Exploit::Remote::MsSamr::MsSamrUnknownError
The server responded with an unexpected status code:
STATUS_OBJECT_NAME_NOT_FOUND
```

The module subsequently reported:

```text
[*] 192.168.174.129: - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

## Key Findings

| Finding | Result |
|---|---|
| Target connectivity | Successful |
| Metasploit startup | Successful |
| PostgreSQL connection | Successful |
| Module selection | Successful |
| Target configuration | Successful |
| SAMR communication | Failed |
| Error returned | STATUS_OBJECT_NAME_NOT_FOUND |
| Usernames enumerated | None returned |
| Domain information | Not returned |
| Password-policy information | Not returned |
| Database storage of users | Disabled |

The scanner completed its execution cycle, but the SAMR enumeration request did not succeed.

## Analysis

The target was reachable over the network, and Metasploit successfully loaded and executed the SMB user enumeration module.

However, the module encountered `STATUS_OBJECT_NAME_NOT_FOUND` while attempting to establish SAMR communication.

This indicates that the requested SAMR operation did not complete successfully. The available output does not establish the exact reason for the response.

No usernames, domain details, or password-policy information were returned.

The unsuccessful result must not be interpreted as evidence that the target has no user accounts. It also does not establish that the target's SMB service is unavailable, because earlier SMB enumeration activities successfully identified service information and shared resources.

## Scope and Limitations

This lab was restricted to an SMB user enumeration attempt.

The following activities were not performed:

- Password guessing or brute-force attacks.
- Credential spraying.
- Password discovery.
- Account modification.
- Password changes.
- Exploitation.
- Payload execution.
- Session creation.
- Post-exploitation.

The investigation did not establish whether the target's user accounts could be enumerated through another method.

## Conclusion

The Metasploit SMB user enumeration module was successfully configured and executed against the Metasploitable 2 target.

However, the SAMR connection failed twice with `STATUS_OBJECT_NAME_NOT_FOUND`, and no user account information was returned.

The exercise demonstrated the importance of distinguishing successful module execution from successful enumeration. Further investigation would be required to identify why the SAMR request failed and whether another supported enumeration method can retrieve account information.

## Tools Used

- Metasploit Framework
- Ubuntu 24.04 under WSL
- Metasploitable 2
- VMware Workstation
- PostgreSQL database

## Key Learning

SMB user enumeration depends on the target's ability to respond to SAMR requests. A completed scanner execution does not guarantee that account information was retrieved. Errors and unavailable results must be documented accurately rather than interpreted as proof that user accounts do not exist.
