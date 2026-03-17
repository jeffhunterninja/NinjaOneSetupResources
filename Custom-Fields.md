# Custom Fields

| Name | Field Name | Description | Entity Type | Permissions |
| --- | --- | --- | --- | --- |
| Total Conditions Triggered | totalConditionsTriggered | Count of conditions that have triggered for this device. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Service Account Name | serviceAccountName | This is the account for logging on to this device. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Endpoint Security Compliance | endpointSecurityCompliance | WYSIWYG report of endpoint security compliance status. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Endpoint Hardening Score | endpointHardeningScore | Numeric or text score reflecting endpoint hardening posture. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Site Token | siteToken | Token or identifier for the site or location. | NODE | T:EDITABLE S:READ_ONLY A:READ_WRITE |
| Room Number | roomNumber | Room or location number/identifier. | NODE | T:EDITABLE S:NONE A:READ_WRITE |
| Service Support Information | serviceSupportInformation | Support or service information for the device or site. | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| NinjaOne Instance | ninjaoneInstance | NinjaOne instance identifier or URL. | NODE | T:EDITABLE S:READ_ONLY A:NONE |
| NinjaOne Client ID | ninjaoneClientId | NinjaOne client or tenant ID. | NODE | T:EDITABLE S:READ_ONLY A:NONE |
| Device Alert Rank | deviceAlertRank | Ranking or priority of the device for alerting. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Ninja Service Account | ninjaServiceAccount | NinjaOne service account name or identifier. | NODE | T:READ_ONLY S:READ_WRITE A:READ_WRITE |
| Total Alerting Devices | totalAlertingDevices | Total number of devices currently in an alerting state (e.g. in scope). | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Alert Heat Map | alertHeatMap | Heat map or summary of alert distribution. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Server Roles | serverRoles | Roles installed or assigned to the server (e.g. DC, file server). | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Tree Size | treeSize | Size of a directory tree or similar metric (script-populated). | NODE | T:READ_ONLY S:WRITE_ONLY A:READ_ONLY |
| Script Status | scriptStatus | Status or result of a script execution. | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| Account Number | accountNumber | Account or customer number. | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| End User Check for Windows Updates | endUserCheckForWindowsUpdates | Details if a registry modification has been made to block the end user's ability to check for and install Windows Updates. Tied to the ```Windows Updates - Enable or Disable Check for Updates Button``` script imported from the Template Library | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Endpoint Security Finding List | endpointSecurityFindingList | List or report of endpoint security findings. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Support Phone Number | supportPhoneNumber | Support phone number for the device or organization. | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| Most Frequent Alerts | mostFrequentAlerts | Summary of the most frequently occurring alerts. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Windows Update Diagnostic | windowsUpdateDiagnostic | Diagnostic output or status for Windows Update. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Device Alert Summary | deviceAlertSummary | Summary of alerts for this device. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Event Logs | eventLogs | Event log excerpt or report. | NODE | T:READ_ONLY S:READ_WRITE A:NONE |
| Demo Critical Device | demoCriticalDevice | Flag or marker for demo critical devices. | NODE | T:NONE S:READ_WRITE A:READ_WRITE |
| Printer Drivers | printerDrivers | List or report of installed printer drivers. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Domain Controller Health Report | domainControllerHealthReport | Health report for domain controller(s). | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Internet Speed Report | internetSpeedReport | Internet speed test or connectivity report. | NODE | T:READ_ONLY S:READ_WRITE A:NONE |
| Pending Patches | pendingPatches | List or count of patches pending installation. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Support URL | supportUrl | Support URL for the device or organization. | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| Support Email | supportEmail | Support email address. | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| NinjaOne OAuth ClientID | ninjaoneOauthClientid | NinjaOne OAuth client ID for integrations. | NODE | T:EDITABLE S:READ_ONLY A:NONE |
| Manufacturer | manufacturer | Device or hardware manufacturer. | NODE | T:EDITABLE S:NONE A:READ_WRITE |
| Failed Patches | failedPatches | List or count of patches that failed to install. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Approved Patches | approvedPatches | List or count of approved patches. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Windows 11 Compatibility Check | windows11CompatibilityCheck | Result of Windows 11 compatibility check. | NODE | T:EDITABLE S:WRITE_ONLY A:NONE |
| Maintenance Recurrence | maintenanceRecurrence | Schedule recurrence: Daily / Weekly / Monthly | NODE | T:READ_ONLY S:READ_WRITE A:READ_WRITE |
| Manufacturer null | ninjaOneITAMManufacturer | ITAM manufacturer value (NinjaOne ITAM). | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| Model null | ninjaOneITAMModel | ITAM model value (NinjaOne ITAM). | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| Bitlocker Key | bitlockerKey | Bitlocker recovery key or reference. | NODE | T:EDITABLE S:WRITE_ONLY A:NONE |
| Maintenance Day | maintenanceDay | Day of week for weekly window (e.g. Sunday Tuesday) | NODE | T:READ_ONLY S:READ_WRITE A:READ_WRITE |
| User and Group Report | userAndGroupReport | Report of users and groups (e.g. local or domain). | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| NinjaOne OAuth Client Secret | ninjaoneOauthClientSecret | NinjaOne OAuth client secret for integrations. | NODE | T:EDITABLE S:READ_ONLY A:NONE |
| Model | model | Device or hardware model. | NODE | T:EDITABLE S:NONE A:READ_WRITE |
| Aspect Ratio | aspectRatio | Display aspect ratio. | NODE | T:EDITABLE S:NONE A:READ_WRITE |
| Screen Size | screenSize | Screen size (e.g. inches or diagonal). | NODE | T:EDITABLE S:NONE A:READ_WRITE |
| Resolution Width | ninjaOneITAMResolutionWidth | Display resolution width (ITAM). | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| Resolution Height | ninjaOneITAMResolutionHeight | Display resolution height (ITAM). | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| Windows 11 Readiness | windows11Readiness | Windows 11 readiness assessment or status. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| NinjaOne OAuth RefreshToken | ninjaoneOauthRefreshtoken | NinjaOne OAuth refresh token. | NODE | T:EDITABLE S:READ_ONLY A:NONE |
| Connection Options | connectionOptions | Connection or network options (e.g. display/remote). | NODE | T:EDITABLE S:NONE A:READ_WRITE |
| Maintenance Occurrence | maintenanceOccurrence | For monthly: 1st 2nd 3rd 4th or Last weekday | NODE | T:READ_ONLY S:READ_WRITE A:READ_WRITE |
| WSUS Check | wsusCheck | Checking for WSUS GPO settings that could interfere with NinjaOne Patching | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Speed Test | speedTest | Network speed test result. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| System Performance Check | systemPerformanceCheck | System performance check or report. | NODE | T:READ_ONLY S:READ_WRITE A:NONE |
| Firewall Status | firewallStatus | Firewall status or configuration summary. | NODE | T:EDITABLE S:READ_WRITE A:READ_ONLY |
| Local Users | localUsers | List or count of local user accounts. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Raised Hand | raisedHand | Raised-hand or help-request flag (e.g. for training/demo). | NODE | T:EDITABLE S:READ_WRITE A:READ_ONLY |
| Provisioned Status | provisionedStatus | Provisioning or onboarding status. | NODE | T:EDITABLE S:READ_WRITE A:READ_WRITE |
| Assigned User | assignedUser | Display name or identifier of the assigned user. | NODE | T:READ_ONLY S:READ_WRITE A:READ_WRITE |
| System Restore Report | systemRestoreReport | System Restore points or status report. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Patching Recurrence | patchingRecurrence | Schedule recurrence: Daily / Weekly / Monthly | NODE | T:READ_ONLY S:READ_WRITE A:READ_WRITE |
| SFC | sfc | System File Checker (SFC) scan result. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Scheduled Task Report | scheduledTaskReport | Report of scheduled tasks. | NODE | T:READ_ONLY S:READ_WRITE A:NONE |
| Resolution | resolution | Display resolution (e.g. width x height). | NODE | T:EDITABLE S:NONE A:READ_WRITE |
| Patching Occurrence | patchingOccurrence | For monthly: 1st 2nd 3rd 4th or Last weekday | NODE | T:READ_ONLY S:READ_WRITE A:READ_WRITE |
| Latest User Feedback | latestUserFeedback | Most recent user feedback entry. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Patching Day | patchingDay | Day of week for patching window. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Local User Report | localUserReport | Report of local user accounts. | NODE | T:READ_ONLY S:READ_WRITE A:NONE |
| Disable Patching | disablePatching | Flag to disable patching for this device. | NODE | T:EDITABLE S:READ_ONLY A:READ_WRITE |
| Timezone | timezone | Device timezone (e.g. IANA or display name). | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Patching Start | patchingStart | Patching window start time. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Last Custom Field Patching Date | lastCustomFieldPatchingDate | Last date patching data was written to custom fields. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| User Feedback History | userFeedbackHistory | History of user feedback entries. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Maintenance Start | maintenanceStart | Maintenance window start time. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Block Windows 11 | blockWindows11 | Flag or status for blocking Windows 11 upgrade. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Install Date | installDate | when was the NinjaOne agent installed? | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Maintenance End | maintenanceEnd | Maintenance window end time. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Browser Extensions | browserExtensions | List or report of browser extensions. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Microsoft 365 Device Links | microsoft365DeviceLinks | Microsoft 365 device link or enrollment info. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| Microsoft 365 Device Summary | microsoft365DeviceSummary | Summary of Microsoft 365 device status. | NODE | T:READ_ONLY S:READ_ONLY A:READ_WRITE |
| NinjaOne Client Secret | ninjaoneClientSecret | NinjaOne client secret for API or integrations. | NODE | T:EDITABLE S:READ_ONLY A:NONE |
| Local Admins And Groups | localAdminsAndGroups | Report of local administrators and groups. | NODE | T:READ_ONLY S:READ_WRITE A:NONE |
| Windows 11 Compatibility | windows11Compatibility | Windows 11 compatibility result or details. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Windows Service Account Password | windowsServiceAccountPassword | Reference or status for Windows service account password. | NODE | T:READ_ONLY S:WRITE_ONLY A:READ_ONLY |
| CHKDSK Status | chkdskStatus | CHKDSK or disk check status. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Intune Device Compliance | intuneDeviceCompliance | Intune device compliance status. | NODE | T:EDITABLE S:READ_ONLY A:READ_WRITE |
| Power Settings | powerSettings | Power plan or power settings report. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| File Tree Size | fileTreeSize | Size of a file tree or directory (e.g. script output). | NODE | T:READ_ONLY S:READ_WRITE A:NONE |
| User Events | userEvents | User activity or event log summary. | NODE | T:READ_ONLY S:READ_WRITE A:READ_WRITE |
| PowerShell Version | powershellVersion | Installed PowerShell version. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Printers 🖨️ | printers | List or report of installed printers. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Device Uptime Percentage Monitoring | deviceUptimePercentageMonitoring | Uptime percentage used for monitoring or alerting. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Local Admins | localAdmins | List of local administrator accounts. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Unauthorized Admins | unauthorizedAdmins | List of unauthorized or unexpected local admins. | NODE | T:READ_ONLY S:READ_WRITE A:READ_ONLY |
| Authorized Admins | authorizedAdmins | List of authorized local administrators (allowlist). | NODE | T:EDITABLE S:READ_ONLY A:READ_ONLY |
| Device Uptime Percentage Last 30 Days | deviceUptimePercentageLast30Days | Device uptime percentage over the last 30 days. | NODE | T:READ_ONLY S:READ_WRITE A:NONE |
| Endpoint Hardening JSON | endpointHardeningJson | Endpoint hardening data in JSON format. | NODE | T:NONE S:READ_WRITE A:NONE |


