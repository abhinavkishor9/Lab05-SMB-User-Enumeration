
# Timeline – Lab 05: SMB User Enumeration

## Investigation Timeline

| Sequence | Activity | Result |
|---|---|---|
| 1 | Started Metasploitable 2 in VMware | Target VM running |
| 2 | Executed `ifconfig` on Metasploitable | Confirmed target IP `192.168.174.129` |
| 3 | Executed `ping -c 4 192.168.174.129` from Ubuntu WSL | Four responses received; 0% packet loss |
| 4 | Launched `msfconsole` | Metasploit console started |
| 5 | Checked database using `db_status` | PostgreSQL connection confirmed |
| 6 | Selected `auxiliary/scanner/smb/smb_enumusers` | SMB User Enumeration module loaded |
| 7 | Reviewed module information using `info` | SAMR enumeration purpose examined |
| 8 | Reviewed module settings using `show options` | Available options examined |
| 9 | Entered descriptive text instead of a console command | Metasploit returned Unknown command |
| 10 | Configured `RHOSTS` | Target set to `192.168.174.129` |
| 11 | Set `DB_ALL_USERS` to false | Automatic username database storage disabled |
| 12 | Reviewed options again | Target and module configuration verified |
| 13 | Executed `run` | SAMR enumeration attempted |
| 14 | Reviewed module output | Two SAMR connection failures returned |
| 15 | Recorded error code | `STATUS_OBJECT_NAME_NOT_FOUND` |
| 16 | Reviewed completion message | Scanner completed against one target, but enumeration was unsuccessful |
| 17 | Documented findings | Failure and investigation limitations recorded |

## Key Observations

- The target was reachable from Ubuntu WSL.
- Metasploit started despite non-blocking Ruby gem warnings.
- PostgreSQL database connectivity was confirmed.
- The SMB user enumeration module loaded successfully.
- RHOSTS was configured as `192.168.174.129`.
- The module used TCP port 445.
- No explicit SMB username or password was configured.
- DB_ALL_USERS remained disabled.
- SAMR communication failed twice.
- The returned status code was `STATUS_OBJECT_NAME_NOT_FOUND`.
- No usernames, domain information, or password-policy values were returned.
- The scanner completed its execution cycle, but account enumeration was unsuccessful.

## Final Status

**Lab status:** Execution completed; enumeration unsuccessful

**Assessment type:** SMB user enumeration

**Module:** auxiliary/scanner/smb/smb_enumusers

**Target:** 192.168.174.129

**Target port:** TCP 445

**Error:** STATUS_OBJECT_NAME_NOT_FOUND

**Usernames collected:** None

**Password attacks performed:** No

**Exploitation performed:** No

**Post-exploitation performed:** No

**Conclusion:** The module attempted SAMR enumeration but did not retrieve user account information. The exact reason for the SAMR failure remains unestablished.
