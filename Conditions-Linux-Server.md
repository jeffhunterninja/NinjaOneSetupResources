# Conditions - Linux Server

This policy defines the following conditions.

| Display Name | Condition Name | Enabled | Health | Ticketing | Notification | Reset | Summary |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DEVICE - High memory usage | Memory Usage is greater than or equal to 90  % for 30 minutes | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Threshold: ≥ 90 PERCENT. Duration: 30 % No scripts. |
| DEVICE - Free space is low | Disk Free Space is less than or equal to 20% for 30 minutes, start alerting after 10 minutes | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Threshold: ≤ 20 PERCENT. Duration: 30 % No scripts. |
| DEVICE - High CPU usage | Aggregate CPU Usage is greater than or equal to 90 % for 30 minutes | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Threshold: ≥ 90 PERCENT. Duration: 30 % No scripts. |
| REBOOT - Pending Reboot for 4 Days | Reboot Pending for 4 Days | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Parameters: pendingRebootDuration (see condition name for details). No scripts. |
| DEVICE - Offline Two Hours | Device Down for 2 hour(s) | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Parameters: duration, durationTimeUnit, triggerConditionAgainIfStillTrueAfterReset (see condition name for details). No scripts. |
| UPTIME - Device has not rebooted in 30 days | Device has not rebooted in 30 day(s) | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Parameters: threshold (see condition name for details). No scripts. |
| PATCHING - High CVSS patch remediation available | At least one OS patch is available with a CVSS score greater than or equal to 9.0 for 1 days | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Threshold: ≥ 9 No scripts. |
| PATCHING - No patch installed in 60 days | Device has not installed an Operating System patch in 60 day(s) | True | NEEDS_ATTENTION | NONE | NONE | 14400 | Parameters: patchType, threshold, ninjaUpdateEngineOnly (see condition name for details). No scripts. |


