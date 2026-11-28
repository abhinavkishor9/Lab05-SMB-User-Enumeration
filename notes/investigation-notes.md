
# Investigation Notes – Lab 05: SMB User Enumeration

## 1. Investigation Summary

This investigation attempted to identify user account information exposed through the SMB service of a Metasploitable 2 virtual machine.

The Metasploit auxiliary module `auxiliary/scanner/smb/smb_enumusers` was selected to query the target's Security Account Manager Remote (SAMR) service.

The target was reachable, Metasploit initialized successfully, and PostgreSQL connectivity was confirmed.

However, the SAMR connection failed twice with the error `STATUS_OBJECT_NAME_NOT_FOUND`. No user accounts were returned.

## 2. Target Information

| Attribute | Observed Value |
|---|---|
| Target system | Metasploitable 2 |
| Target IP | 192.168.174.129 |
| Network interface | eth0 |
| IPv4 address | 192.168.174.129 |
| Subnet mask | 255.255.255.0 |
| Broadcast address | 192.168.174.255 |
| Attacker environment | Ubuntu WSL |

The target IP was verified from the Metasploitable console using:

`ifconfig`

The `eth0` interface was UP and reported the IPv4 address `192.168.174.129`.

## 3. Network Connectivity Validation

From Ubuntu WSL, the following command was executed:

`ping -c 4 192.168.174.129`

### Result

| Metric | Result |
|---|---|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Minimum RTT | 1.166 ms |
| Average RTT | 1.318 ms |
| Maximum RTT | 1.441 ms |

### Observation

All four ICMP echo requests received responses from the target.

This confirmed network-level reachability between Ubuntu WSL and Metasploitable 2 at the time of testing.

## 4. Metasploit Environment Validation

Metasploit was launched using:

`msfconsole`

The console displayed:

- Metasploit version: `6.5.12-dev-`
- Existing database found during startup.
- Database startup was attempted.

The database connection was verified using:

`db_status`

### Result

`Connected to msf. Connection type: postgresql.`

### Observation

Metasploit started successfully and its PostgreSQL database connection was active.

Ruby gem warnings involving `base64` and `logger` appeared during startup. These warnings did not prevent the console from launching or the enumeration module from executing.

## 5. Module Selection

The following module was selected:

`use auxiliary/scanner/smb/smb_enumusers`

Module information was reviewed using:

`info`

### Module Details

| Attribute | Value |
|---|---|
| Module name | SMB User Enumeration (SAM EnumUsers) |
| Module path | auxiliary/scanner/smb/smb_enumusers |
| Module category | Auxiliary scanner |
| Purpose | Determine what users exist via the SAM RPC service |
| Module rank | Normal |
| Check supported | No |

The module description identifies SAM RPC as the mechanism used to query account information.

The module references MITRE ATT&CK technique T1087, Account Discovery.

## 6. Module Configuration

The available options were reviewed using:

`show options`

### Initial Configuration

| Option | Initial value |
|---|---|
| DB_ALL_USERS | false |
| RHOSTS | Empty |
| RPORT | 445 |
| SMBDomain | . |
| SMBUser | Empty |
| SMBPass | Empty |
| THREADS | 1 |

The target was configured using:

`set RHOSTS 192.168.174.129`

The database storage option was explicitly set to:

`set DB_ALL_USERS false`

The options were reviewed again using:

`show options`

### Final Configuration

| Option | Final value |
|---|---|
| DB_ALL_USERS | false |
| RHOSTS | 192.168.174.129 |
| RPORT | 445 |
| SMBDomain | . |
| SMBUser | Not configured |
| SMBPass | Not configured |
| THREADS | 1 |

No explicit SMB username or password was supplied.

## 7. Console Command Entry Observation

During the option-review stage, the text:

`Review available options`

was entered directly into the Metasploit console.

The console returned:

`[-] Unknown command: Review. Run the help command for more details.`

This was a command-entry mistake, not a module or target failure.

The correct command was:

`show options`

The module configuration was subsequently reviewed successfully.

## 8. Scanner Execution

The module was executed using:

`run`

### Actual Output

```text
[-] 192.168.174.129:445 - SAMR connection failed: Msf::Exploit::Remote::MsSamr::MsSamrUnknownError The server responded with an unexpected status code: STATUS_OBJECT_NAME_NOT_FOUND
[-] 192.168.174.129:445 - SAMR connection failed: Msf::Exploit::Remote::MsSamr::MsSamrUnknownError The server responded with an unexpected status code: STATUS_OBJECT_NAME_NOT_FOUND
[*] 192.168.174.129: - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

## 9. Findings

### Finding 1 – Target Connectivity

**Status:** Confirmed

The target responded to all four ICMP echo requests from Ubuntu WSL.

Packet loss was 0%.

This confirms basic network reachability during the investigation.

### Finding 2 – Metasploit Database Connection

**Status:** Confirmed

The `db_status` command returned:

`Connected to msf. Connection type: postgresql.`

The database connection was active before module execution.

### Finding 3 – SAMR Connection Failure

**Status:** Confirmed

The module reported two SAMR connection failures.

The returned status code was:

`STATUS_OBJECT_NAME_NOT_FOUND`

The module therefore did not successfully complete the requested SAMR enumeration operation.

The exact cause of this response was not established by the supplied output.

### Finding 4 – User Enumeration Result

**Status:** Unsuccessful

No usernames were returned by the scanner.

No domain information or password-policy values were returned.

This does not establish that the target has no user accounts. It only establishes that this particular enumeration attempt did not return account information.

### Finding 5 – Scanner Execution Completion

**Status:** Confirmed

The module reported:

`Scanned 1 of 1 hosts (100% complete)`

This indicates that the scanner completed its execution cycle against the configured target.

It does not indicate that SAMR enumeration succeeded.

### Finding 6 – Database Storage Setting

**Status:** Confirmed

`DB_ALL_USERS` remained set to `false`.

No automatic storage of enumerated usernames was enabled.

Since no usernames were returned, no user account results were available to store.

## 10. Evidence-Based Assessment

| Observation | Interpretation |
|---|---|
| Four successful ping replies | Target was reachable |
| PostgreSQL connection active | Metasploit database was available |
| RHOSTS configured | Correct target was specified |
| RPORT set to 445 | Scanner attempted SMB communication on TCP 445 |
| SAMR failed twice | Requested account enumeration did not complete |
| STATUS_OBJECT_NAME_NOT_FOUND | Server returned an unexpected status code |
| No usernames returned | Account information was not obtained |
| Scanner completed 1 of 1 hosts | Module execution cycle completed |

### Potential Areas for Further Investigation

- Determine which SMB/RPC endpoint or named object the SAMR request was attempting to use.
- Review whether the target's Samba configuration supports the SAMR operations expected by the module.
- Examine whether an alternate SMB port or connection path produces a different response.
- Compare the result with another authorized account-enumeration method.

These are investigation possibilities, not confirmed explanations for the error.

### What Was Not Established

The investigation did not establish:

- That the target has no user accounts.
- That the target's SMB service is unavailable.
- That SAMR is universally disabled on the target.
- That valid credentials are required.
- That any user password was discovered.
- That authentication succeeded.
- That any account was compromised.
- That the target was vulnerable to a specific CVE.

## 11. Investigation Conclusion

The Metasploit SMB user enumeration module was successfully selected, configured, and executed against `192.168.174.129`.

The target was reachable and the PostgreSQL database connection was active.

However, the module encountered two SAMR connection failures with `STATUS_OBJECT_NAME_NOT_FOUND`. No usernames, domain information, or password-policy values were returned.

The investigation therefore concludes that the attempted SMB user enumeration was unsuccessful.

Further investigation would be required to determine why the SAMR request failed and whether account information can be obtained through another supported method.

## 12. Lessons Learned

- Verify network connectivity before running an enumeration module.
- Confirm database connectivity separately from target connectivity.
- Review module options before execution.
- Understand the role of SAMR in account enumeration.
- Distinguish scanner completion from successful information retrieval.
- Record error codes exactly as returned.
- Do not interpret unsuccessful enumeration as proof that accounts do not exist.
- Avoid modifying the environment solely to eliminate non-blocking warnings.
- Maintain a clear distinction between enumeration and authentication attacks.
