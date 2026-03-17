# Conditions - Windows Serv

This policy defines the following conditions.

| Display Name | Condition Name | Enabled | Health | Ticketing | Notification | Reset | Summary |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DEVICE - Offline Two Hours | Device Down for 2 hour(s) | True | UNHEALTHY | NONE | NONE | 2147480000 | Parameters: duration, durationTimeUnit, triggerConditionAgainIfStillTrueAfterReset (see condition name for details). No scripts. |
| DEVICE - High memory usage | Memory is greater than or equal to 90 % for 15 minutes | True | NEEDS_ATTENTION | NONE | SEND | 86400 | Threshold: ≥ 90 PERCENT. Duration: 15 % No scripts. |
| UPTIME - Device has not rebooted in 30 days | Device has not rebooted in 30 day(s) | True | NEEDS_ATTENTION | NONE | SEND | 86400 | Parameters: threshold (see condition name for details). No scripts. |
| PATCHING - Failed patch | Custom Fields | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Parameters: matchAll (see condition name for details). No scripts. |
| DEVICE - High CPU usage | CPU is greater than or equal to 90 % for 15 minutes | True | NEEDS_ATTENTION | NONE | SEND | 86400 | Threshold: ≥ 90 PERCENT. Duration: 15 % No scripts. |
| DEVICE - Disk High active time | Disk Active Time is greater than or equal to 90  % for 60 minutes | True | NEEDS_ATTENTION | NONE | SEND | 86400 | Threshold: ≥ 90 PERCENT. Duration: 60 % No scripts. |
| DEVICE - Free space is low | Disk free space is less than or equal to 15 % for 15 minutes  Exclude boot volume  Exclude recovery volume for window device(s) Exclude removable disk for window device(s) | True | NEEDS_ATTENTION | NONE | SEND | 86400 | Threshold: ≤ 15 PERCENT. Duration: 15 % No scripts. |
| SERVICE - Print Spooler is down | Windows Service 'Spooler' is Down | True | NEEDS_ATTENTION | NONE | SEND | 86400 | Parameters: state, include, alertingDelay (see condition name for details). No scripts. |
| FILE TRANSFER - Important Server Data | Script result condition with input script 'Run File or Folder Exists Alert' with frequency '0 hour(s) 5 minute(s)', timeout '0 hour(s) 3 minute(s)', result code 'ANY 0', with the following output 'does not exist\|unable to find' | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Parameters: output, result, script (see condition name for details). Scripts: Run Important File. |
| Run Patching from Custom Fields | Script result condition with input script 'Run Check-CustomFieldPatchingSchedule' with frequency '0 hour(s) 16 minute(s)', timeout '0 hour(s) 17 minute(s)', result code 'EQ 0', with the following output 'Patching time reached' | True | NEEDS_ATTENTION | NONE | NONE | 2147480000 | Parameters: script, result, output (see condition name for details). Scripts: Run OS patch apply, Run Write Date and Time into Custom Field. |


