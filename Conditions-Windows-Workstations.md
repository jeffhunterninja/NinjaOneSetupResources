# Conditions - Windows Work

This policy defines the following conditions.

| Display Name | Condition Name | Enabled | Health | Ticketing | Notification | Reset | Summary |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AUDIT - AV Health |  |  |  |  |  |  | Duration: 1 day(s). Checks: AV missing; AV disabled; multiple AVs; AV outdated. Ignore Microsoft Defender No scripts. |
| USER - User has logged off |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 4647 No scripts. |
| Member Added to Security-Enabled Group |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 4728, 4732, 4756 No scripts. |
| PATCHING - Device needs reboot |  |  |  |  |  |  | Parameters: pendingRebootDuration (see condition name for details). No scripts. |
| USER - User Account Created or Enabled |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 4720, 4722 No scripts. |
| VMs Offline - Do not delete |  |  |  |  |  |  | Parameters: duration, durationTimeUnit, triggerConditionAgainIfStillTrueAfterReset (see condition name for details). No scripts. |
| AUDIT - System Restore Status |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). No scripts. |
| PATCHING - Windows Update service disabled |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). No scripts. |
| SECURITY - Disable SMB v1 |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). Scripts: Run Disable SMB Version 1. |
|  |  |  |  |  |  |  | Parameters: match, conditions (see condition name for details). Scripts: Run Google Chrome. |
| AUDIT - Unauthorized Remote Access Tools |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). No scripts. |
| PATCHING - Failed Patch Detected |  |  |  |  |  |  | Parameters: matchAll (see condition name for details). Scripts: Run OS patch scan. |
| SECURITY - Windows Firewall Service Stopped |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 5025, 5034 No scripts. |
| DEVICE - High disk Usage |  |  |  |  |  |  | Threshold: > 90 PERCENT. Duration: 15 % No scripts. |
| FILE TRANSFER - Important Data |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). Scripts: Run Important File. |
| PATCHING - Device has not installed an Operating System patch in 30 days |  |  |  |  |  |  | Parameters: patchType, threshold, ninjaUpdateEngineOnly (see condition name for details). No scripts. |
| USER - Security-Enabled Group Deleted |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 4730, 4734, 4758 No scripts. |
| BACKUP - Veeam Failure |  |  |  |  |  |  | Event source: Veeam Agent. Event IDs: 190, 110 No scripts. |
| DEVICE - Offline One Week |  |  |  |  |  |  | Parameters: duration, durationTimeUnit, triggerConditionAgainIfStillTrueAfterReset (see condition name for details). No scripts. |
| DEVICE - Device Needs Reboot |  |  |  |  |  |  | Parameters: threshold (see condition name for details). No scripts. |
| USER - Security-Enabled Group Changed |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 4735, 4737 No scripts. |
| DEVICE - High memory usage |  |  |  |  |  |  | Threshold: ≥ 90 PERCENT. Duration: 15 % No scripts. |
| USER - Security-Enabled Group Created |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 4727, 4731, 4754 No scripts. |
| SECURITY - Windows Security Center Service is Down |  |  |  |  |  |  | Parameters: state, include, alertingDelay (see condition name for details). Scripts: Start Windows Service 'SecurityHealthService'. |
| USER - User Account Locked Out |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 4740, 6279 No scripts. |
| FILE TRANSFER - Security Audit File2 |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). Scripts: Run Security Audit Findings List. |
| USER - User Account Disabled or Deleted |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 4725, 4726 No scripts. |
| DEVICE - Application Hang |  |  |  |  |  |  | Event source: Application Hang. Event IDs: 1002 No scripts. |
| PATCHING - WSUS Settings Check |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). No scripts. |
| DEVICE - Aggregate CPU Usage is greater than or equal to 90 % for 15 minutes |  |  |  |  |  |  | Threshold: ≥ 90 PERCENT. Duration: 15 % No scripts. |
| SERVICE - 'Print Spooler' Service is down |  |  |  |  |  |  | Parameters: state, include, alertingDelay (see condition name for details). Scripts: Start Windows Service 'Spooler'. |
| SECURITY - Windows Security Event Log is Full |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 1104 No scripts. |
| USER - Check for Unauthorized Administrators |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). Scripts: Run Disable Local Users (Unauthorized Admins), Run Force User Log Off (Unauthorized Admins only). |
| DEVICE - Disk Health: SMART Status Degraded |  |  |  |  |  |  | Parameters: checkPredFail (see condition name for details). No scripts. |
| AUDIT - Bitlocker Status |  |  |  |  |  |  | Parameters: exclude, duration, targetStatus (see condition name for details). No scripts. |
| DEVICE - Low disk space (including boot volume) |  |  |  |  |  |  | Threshold: ≤ 15 PERCENT. Duration: 15 % Scripts: Run Delete Temporary Files, Run Empty Recycle Bin. |
| AUDIT - Firewall Status |  |  |  |  |  |  | Parameters: output, result, script (see condition name for details). Scripts: Run Enable or Disable Windows Firewall. |
| PATCHING - Run patching from custom field schedule |  |  |  |  |  |  | Parameters: script, result, output (see condition name for details). Scripts: Run OS patch apply, Run Write Date and Time into Custom Field. |
| PATCHING - At least one patch is available with a CVSS score greater than or equal to 9.0 for 3 days |  |  |  |  |  |  | Threshold: ≥ 9 No scripts. |
| SECURITY - Windows Firewall Failed |  |  |  |  |  |  | Event source: Microsoft-Windows-Security-Auditing. Event IDs: 5030, 5035, 5037 No scripts. |


