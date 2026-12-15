# Windows Authentication Monitoring & Brute-Force Detection Lab

## Project Overview

This project demonstrates Windows authentication monitoring and basic brute-force detection using **Windows Security Event Logs and PowerShell**.

The lab uses a dedicated local Windows account to generate controlled failed authentication attempts. A PowerShell script collects and analyzes failed login events (Event ID 4625) and identifies repeated failures within a defined time window.

The objective is to demonstrate practical Windows log analysis, security event monitoring, and basic detection engineering.

## Objectives

- Enable Windows auditing for successful and failed logon events.
- Understand and investigate Windows Security Event IDs 4624 and 4625.
- Extract authentication details from Windows Event Logs using PowerShell.
- Identify repeated failed login attempts.
- Generate an alert when a detection threshold is reached.

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Windows 10 Pro | Lab environment and log source |
| Windows PowerShell 5.1 | Log collection, parsing and detection |
| Windows Security Event Viewer / Security Log | Authentication event monitoring |
| Local Windows User Account | Controlled authentication testing |

## Lab Environment

- **Operating System:** Windows 10 Pro
- **Computer:** Local Windows workstation
- **Test Account:** `SOC_LabUser`
- **Audit Policy:** Logon Success and Failure
- **Detection Script:** `Detect-BruteForce.ps1`

## Windows Security Events Analysed

| Event ID | Description |
|---|---|
| 4624 | An account was successfully logged on |
| 4625 | An account failed to log on |

The project focuses on Event ID 4625 for detecting repeated authentication failures.

The following fields are extracted from the event logs:

- Timestamp
- Event ID
- Target username
- Logon type
- Source IP address
- Workstation name
- Failure status
- Failure substatus

## Detection Logic

The PowerShell detection script implements the following logic:

1. Collect Event ID 4625 from the Windows Security log.
2. Analyse failed login events from the previous five minutes.
3. Extract the username, source IP address and logon type.
4. Focus on interactive, network and Remote Desktop logons (Logon Types 2, 3 and 10).
5. Group failed attempts by username and source IP address.
6. Trigger an alert when five or more failed attempts are identified within the five-minute window.

**Detection rule:**

- Event ID: `4625`
- Threshold: `5 failed attempts`
- Time window: `5 minutes`
- Grouping: `Username + Source IP`

## Implementation

### 1. Configure Windows Logon Auditing

Enabled auditing for both successful and failed logon events.

Command used:

<p align="center">
  <img src="Project%20-%201/logon-auditpolicy.png" alt="Windows Logon Audit Policy" width="600">
</p>

### 2. Create a Dedicated Test Account

Created a local Windows account named `SOC_LabUser` to generate controlled authentication events.

Verified the account using:

```powershell
Get-LocalUser -Name "SOC_LabUser"
```

### 3. Generate Authentication Events

Used the Windows `runas` command to perform controlled authentication tests.

```powershell
runas /user:DESKTOP-PB39SDT\SOC_LabUser "cmd.exe"
```

Incorrect credentials generated failed authentication events.

### 4. Collect Windows Security Events

Retrieved authentication events using:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624,4625
} -MaxEvents 30
```

### 5. Parse Event Log Data

Used PowerShell XML parsing to extract authentication information from Windows Security events.

The extracted fields included usernames, event IDs, logon types, source IP addresses and failure status codes.

### 6. Execute the Detection Script

Created and executed:

`Detect-BruteForce.ps1`

Execution command:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "$env:USERPROFILE\Desktop\SOC-Lab\Detect-BruteForce.ps1"
```

## Detection Results

The detection script successfully identified five controlled failed authentication attempts within the configured five-minute window.

**Observed alert:**

```text
=== WINDOWS BRUTE-FORCE DETECTION ===
Monitoring failed logins from the last 5 minutes...

[ALERT] POSSIBLE BRUTE-FORCE ACTIVITY
Username: SOC_LabUser
Source IP: ::1
Failed Attempts: 5
Time Window: 5 minutes
```

The source IP `::1` represents the IPv6 loopback address, indicating that the authentication attempts originated locally from the lab workstation.

This was a controlled simulation and not an actual external attack.

## Screenshots & Evidence

Screenshots captured directly from Windows PowerShell will be added below.

### 1. Windows Logon Auditing Configuration

![Windows Logon Auditing](Evidence/Logon-Audit-Policy.png)

### 2. Authentication Event Collection

![Windows Authentication Events](Evidence/Authentication-Events.png)

### 3. Brute-Force Detection Alert

![Brute Force Detection](Evidence/BruteForce-Detection.png)

## Key Skills Demonstrated

- Windows Security Event Log Analysis
- Authentication Monitoring
- Event IDs 4624 and 4625
- PowerShell Scripting
- XML Event Log Parsing
- Failed Login Detection
- Threshold-Based Detection
- Basic Security Monitoring
- SOC Alert Investigation

## Conclusion

This lab provided practical experience in monitoring Windows authentication activity and detecting repeated failed login attempts through PowerShell.

It demonstrates the fundamentals of host-based security monitoring, Windows event analysis and basic detection engineering used in Security Operations Center (SOC) environments.

## Disclaimer

This project was conducted in a controlled local lab environment using a dedicated test account. All authentication tests were performed on my own workstation for educational purposes.
