# Lab05-SMB-User-Enumeration
## Overview
### 1. Introduction

SMB (Server Message Block) is a network protocol used to share files, directories, printers, and other resources between systems.

In addition to sharing resources, SMB-related services can expose information about user accounts and domains through remote procedure calls.

SMB user enumeration is a reconnaissance technique used to identify account information exposed by a remote system.

### 2. What Is SAM?

SAM stands for Security Account Manager.

On Windows systems, the Security Account Manager maintains local user and group account information.

This information is relevant to account management and authentication.

SMB servers can expose account-related information through remote management interfaces, depending on the server implementation and configuration.

### 3. What Is SAMR?

SAMR stands for Security Account Manager Remote.

It is a remote procedure call (RPC) protocol interface used to query and manage account and domain information.

An SMB user enumeration tool can communicate with the SAMR service to request account information from a remote system.

The information returned depends on the server's implementation, permissions, and configuration.

### 4. What Is SMB User Enumeration?

SMB user enumeration is the process of identifying user accounts through an SMB service.

Depending on the information disclosed by the target, enumeration may return:

- User account names.
- Domain information.
- Password minimum-length policy.
- Account lockout threshold.
- Other account-related information supported by the enumeration tool.

The purpose is to understand what account information is exposed to remote systems.

### 5. Metasploit SMB User Enumeration Module

Metasploit provides an auxiliary scanner for this activity:

`auxiliary/scanner/smb/smb_enumusers`

The module is commonly referred to as:

`SMB User Enumeration (SAM EnumUsers)`

Its purpose is to determine what users exist through the SAM RPC service.

The module can also request domain and password-policy information, depending on the target's response.

It is an auxiliary enumeration module, not an exploitation module.

### 6. Important Module Options

| Option | Purpose |
|---|---|
| RHOSTS | Specifies the target host or hosts |
| RPORT | Specifies the SMB target port |
| SMBUser | Specifies an SMB username when authentication is required |
| SMBPass | Specifies the corresponding password |
| SMBDomain | Specifies the authentication domain |
| THREADS | Controls concurrent scanning |
| DB_ALL_USERS | Controls whether enumerated usernames are added to the Metasploit database |

The available options and default values should always be reviewed using:

`show options`

### 7. Understanding Enumeration Results

#### Successful enumeration

If the target permits the SAMR request, the module may return user account names and additional account or domain information.

#### Unsuccessful enumeration

The module may fail to retrieve account information because of an unexpected server response, connection problem, protocol behavior, authentication restrictions, or other implementation-related issues.

The exact reason must be established from the available evidence.

#### Account discovery versus authentication

Identifying a username does not prove that the corresponding password is known or that authentication is possible.

Similarly, failing to enumerate usernames does not prove that the target has no accounts.

### 8. Why SMB User Enumeration Matters

User account information can help security analysts understand how identities are exposed through network services.

Unnecessary account information disclosure may provide useful reconnaissance information to an attacker.

Security assessments therefore examine:

- Whether remote account enumeration is permitted.
- Whether sensitive account information is exposed.
- Whether domain information is unnecessarily disclosed.
- Whether account discovery is restricted appropriately.
- Whether authentication and account-management services are exposed as intended.

The impact depends on the information disclosed and the surrounding security controls.

### 9. Application to This Lab

In Lab 05, the Metasploit SMB user enumeration module was executed against the Metasploitable 2 target.

The module was configured for:

`192.168.174.129`

The target port was:

`445`

The module attempted to communicate with the SAMR service but returned:

`STATUS_OBJECT_NAME_NOT_FOUND`

The error appeared twice, and no usernames or domain information were returned.

The scanner completed its execution cycle against one target, but the enumeration attempt itself was unsuccessful.

The result demonstrates that account discovery depends on successful communication with the target's SAMR interface.

### 10. Conclusion

SMB user enumeration is a reconnaissance activity used to identify account information exposed through an SMB service.

Metasploit's `smb_enumusers` auxiliary module provides a way to request such information through the SAMR interface.

The key analytical principle is to distinguish successful module execution from successful account enumeration.

An error response must be recorded accurately, and unsuccessful enumeration must not be interpreted as evidence that user accounts do not exist.

This lab examines whether user account information can be obtained from an SMB service using the Metasploit Framework.

Following the SMB service enumeration and share enumeration exercises, this investigation focuses on the Security Account Manager Remote (SAMR) interface and the possibility of identifying user accounts through SMB.

The Metasploit auxiliary module `auxiliary/scanner/smb/smb_enumusers` was selected and executed against the Metasploitable 2 target.

The module attempted to communicate with the SAMR service but returned `STATUS_OBJECT_NAME_NOT_FOUND`. No user accounts or domain details were successfully enumerated.

The exercise was useful for understanding both the purpose and limitations of SMB user enumeration.

## Lab Objectives

### Primary Objective

To understand how user account information can be requested through an SMB service using the SAMR protocol interface and to examine the information returned by Metasploit's SMB user enumeration module.

### Technical Objectives

1. Understand the role of the Security Account Manager.
2. Understand the purpose of the SAMR remote procedure call interface.
3. Differentiate user account enumeration from SMB share enumeration.
4. Navigate Metasploit's SMB user enumeration auxiliary module.
5. Examine the module's description and available configuration options.
6. Configure the target system for a controlled enumeration attempt.
7. Understand the role of SMB authentication parameters.
8. Execute the SMB user enumeration module.
9. Examine successful results or protocol-related errors.
10. Understand the purpose of the `DB_ALL_USERS` option.

### Analytical Objectives

- Identify what account information may be disclosed through SAMR.
- Recognize the difference between account discovery and successful authentication.
- Interpret SAMR error responses without assuming their exact cause.
- Distinguish scanner completion from successful enumeration.
- Understand the limitations of remote account discovery.
- Document unsuccessful enumeration attempts accurately.
- Avoid concluding that user accounts do not exist merely because no usernames are returned.

### Investigation Outcome

Perform a controlled SMB user enumeration attempt against the designated Metasploitable 2 target.

Evaluate whether the target returns user or domain information, or whether the request encounters a protocol or connection error.

Produce an evidence-based investigation record that explains the observed result and its limitations.

Password guessing, credential attacks, account modification, exploitation, and post-exploitation are outside the scope of this lab.

## Lab Scenario

### Background

During previous reconnaissance exercises, a Metasploitable 2 system was identified as exposing SMB-related services.

Lab 03 focused on identifying SMB protocol information and examining the signing requirement reported by the target. Lab 04 identified five SMB shares, including disk and IPC resources.

Although these activities provided information about the exposed SMB service and its shared resources, they did not establish what user account information could be obtained through the service.

### Investigation Scenario

As part of a controlled security assessment, a security analyst is tasked with examining whether the target discloses user account information through the SMB Security Account Manager Remote interface.

The analyst uses Ubuntu WSL to communicate with the Metasploitable 2 virtual machine hosted in VMware.

After validating network connectivity and checking the Metasploit database connection, the analyst selects the SMB user enumeration auxiliary module.

The module is configured for the target, and an enumeration attempt is performed without supplying an explicit SMB username or password.

### Investigation Tasks

The analyst will:

- Identify the target's current network address.
- Verify connectivity from the attacker environment.
- Inspect the SMB user enumeration module.
- Review its authentication and database-related options.
- Configure the target IP address.
- Execute a controlled SAMR enumeration attempt.
- Examine any returned user, domain, or password-policy information.
- Record protocol errors if account enumeration fails.

### Assessment Boundaries

The exercise is restricted to user account information gathering through the selected SMB enumeration module.

Password guessing, brute-force attacks, credential spraying, password changes, account modifications, exploitation, and post-exploitation will not be performed.

The analyst must distinguish between successful module execution and successful account discovery.

An unsuccessful enumeration request must not be interpreted as proof that the target has no user accounts.

### Expected Outcome

The analyst is expected to produce an investigation record containing the module configuration, actual response from the SAMR service, and an evidence-based assessment of whether account information was disclosed.

Where enumeration fails, the analyst must preserve the exact error response and identify what remains unknown.

The final report should explain the limitations of the attempt without assuming an unverified cause or claiming that the target is free of user accounts.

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

