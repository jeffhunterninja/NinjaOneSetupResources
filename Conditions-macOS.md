# Conditions - macOS Workst

This policy defines the following conditions.

| Display Name | Condition Name | Enabled | Health | Ticketing | Notification | Reset | Summary |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BATTERY - Capacity degraded | Battery Monitoring: Battery Capacity is less than 35% | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Threshold: < 35 PERCENT No scripts. |
| DEVICE - Offline Two Hours | Device Down for 2 hour(s) | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Parameters: duration, durationTimeUnit, triggerConditionAgainIfStillTrueAfterReset (see condition name for details). No scripts. |
| DEVICE - High CPU usage | Aggregate CPU Usage is greater than or equal to 80 % for 5 minutes | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Threshold: ≥ 80 PERCENT. Duration: 5 % No scripts. |
| FILEVAULT - Alert if disabled | FileVault Status | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Parameters: duration, targetStatus (see condition name for details). No scripts. |
| PATCHING - High CVSS patch available | At least one patch is available with a CVSS score greater than or equal to 9.0 for 2 days | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Threshold: ≥ 9 No scripts. |
| PATCHING - No OS Patch Update in 90 days | Device has not installed an Operating System patch in 90 day(s) | True | NEEDS_ATTENTION | NONE | NONE | 2147482800 | Parameters: patchType, threshold, ninjaUpdateEngineOnly (see condition name for details). No scripts. |
| DEVICE - Free space is low | Disk Free Space is less than 10% for 30 minutes | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Threshold: < 10 PERCENT. Duration: 30 % No scripts. |
| REBOOT - 5 days delinquent | Reboot Pending for 5 Days | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Parameters: pendingRebootDuration (see condition name for details). No scripts. |
| UPTIME - Device has not rebooted in 30 days | Device has not rebooted in 30 day(s) | True | NEEDS_ATTENTION | NONE | NONE | 2147482800 | Parameters: threshold (see condition name for details). No scripts. |
| DEVICE - High memory usage | Memory Usage is greater than or equal to 90  % for 15 minutes | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Threshold: ≥ 90 PERCENT. Duration: 15 % No scripts. |


