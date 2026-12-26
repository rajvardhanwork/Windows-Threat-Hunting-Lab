# Windows Threat Hunting Lab (Wazuh 5.0)

A small SOC home lab. I ran three simple attacks on a Windows 11 machine and investigated them in the Wazuh SIEM: filtering by Windows Event ID, reading the raw event, and mapping each case to MITRE ATT&CK.

This is a learning project on one lab machine. It is not a production setup.

## Lab setup

| Part | What I used |
|---|---|
| SIEM server | Wazuh 5.0.0 virtual appliance (OVA) in VirtualBox 7.2.24 |
| VM resources | 6 GB RAM, 4 CPUs, bridged network |
| Monitored machine | Windows 11 Home, Wazuh agent 5.0.0 |
| Agent enrollment | One-time enrollment token created in the Wazuh dashboard |
| Where I looked | Wazuh dashboard: Threat Hunting (Findings) and Discover (raw events) |

Not included yet: Microsoft Sentinel, Sysmon and a separate attacker VM. I plan to add them later.

## Results

| # | Attack I ran | Windows Event ID | Wazuh result | MITRE ATT&CK |
|---|---|---|---|---|
| 1 | 4 wrong passwords at the lock screen, then the correct one | 4625 | "Logon failed" findings (low), then a successful authentication | T1110 Brute Force |
| 2 | Created a local test account, deleted it 20 seconds later | 4720 | "New user account created" (low) | T1136.001 Create Account: Local Account |
| 3 | Cleared the Security log with `wevtutil cl Security` | 1102 | "Windows event log cleared" (high) and "Security event log cleared" (medium) | T1070.001 Clear Windows Event Logs |

### Case 1: Failed logons (Event ID 4625)
- **What I did:** typed 4 wrong passwords, then the right one.
- **What Wazuh showed:** 4 "Logon failed" findings within about 10 seconds. The raw event shows `event.code: 4625`, `event.outcome: failure`, reason "User logon with misspelled or bad password" and error code `0xc000006a`.
- **Why it matters:** many failures in a short time from one source can mean password guessing. A few failures is normal, so the severity is low.
- **Response idea:** alert when there are more than 5 failures in 5 minutes, and lock the account after repeated failures.
- Screenshots: `screenshots/case1-1-overview-rules.png`, `case1-2-dashboard-logon-failed.png`, `case1-3-findings-table.png`, `case1-4-event-4625-detail.png`

### Case 2: New user account (Event ID 4720)
- **What I did:** created a temporary local account and deleted it after about 20 seconds.
- **What Wazuh showed:** one `event.code: 4720` event and a "New user account created" finding (low) from the Windows integration.
- **Why it matters:** attackers create accounts to keep access to a machine.
- **Response idea:** alert on every 4720 outside an approved change window, and check who created the account.
- Screenshots: `screenshots/case2-1-events-4720-discover.png`, `case2-2-finding-new-user-created.png`
- Note: I did not capture the matching deletion event (4726) as a screenshot.

### Case 3: Security log cleared (Event ID 1102)
- **What I did:** backed up the Security log first, then cleared it.
- **What Wazuh showed:** two findings from `event.code: 1102`, "Windows event log cleared" (high) and "Security event log cleared" (medium).
- **Why it matters:** attackers clear logs to hide what they did. The SIEM still kept the earlier events that the agent had already sent.
- **Response idea:** treat any 1102 as suspicious. Isolate the host, find out who cleared the log, and review the other logs from before the clear.
- Screenshots: `screenshots/case3-1-events-1102-discover.png`, `case3-2-findings-log-cleared.png`

## Problems I hit and how I fixed them

- **Dashboard errors ("Data too large", circuit breaking):** the Wazuh indexer's memory (heap) was about 1.4 GB and ran out. I raised it to 3 GB in `/etc/wazuh-indexer/jvm.options` and restarted the indexer.
- **Agent would not start:** Wazuh 5.0 agents must be enrolled with a token. I created a one-time token in the dashboard (Agents management, Enrollment tokens) and enrolled with `wazuh-agent-auth.exe --token-file`.
- **VM memory too high after import:** the appliance came set to 16 GB, more than my laptop has, so I lowered it to 6 GB.
- **Search tips:** the Findings tab only shows events that matched a detection rule. Searching by Event ID (`event.code: 4720`) works better than searching by account name.

## What I learned
- How a Windows Event ID turns into a Wazuh finding with a severity level.
- The difference between a raw event (Discover) and a finding (Threat Hunting).
- How to enroll an agent and read the agent log when it fails to start.

## Next steps
- Add Sysmon (process creation and network events).
- Send the same logs to Microsoft Sentinel and write KQL queries.
- Add more cases, for example a user added to the Administrators group (4732).
- Use a separate attacker VM.

## Safety
All attacks were run on my own machine, in a lab I set up. The test account was deleted afterwards. Do not run these on machines you do not own.
