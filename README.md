# Task 4 – Windows Firewall Configuration

## Overview
This project demonstrates basic firewall configuration using Windows Defender Firewall. An inbound rule was created to block TCP traffic on port 23 (Telnet).

## Objective
To understand firewall rules and how they control incoming network traffic.

## Tools Used
- Windows Defender Firewall
- Command Prompt
- Windows PowerShell

## Commands Used

**1. Check port 23:**
```cmd
netstat -ano | findstr ":23"
```

**2. Test TCP connectivity (PowerShell):**
```powershell
Test-NetConnection -ComputerName <target-IP> -Port 23
```

*Note: The connectivity test was unsuccessful because the destination host was unreachable. It did not confirm firewall blocking.*

## Firewall Configuration
1. Opened `wf.msc`.
2. Viewed existing inbound rules.
3. Created a new inbound rule.
4. Selected TCP and local port 23.
5. Selected Block the connection.
6. Applied the rule to Domain, Private and Public profiles.
7. Verified the rule properties.
8. Deleted the temporary rule to restore the original configuration.

## Observation
The firewall rule was successfully created and its configuration was verified. No service was listening on port 23 during testing.

## Conclusion
Gained practical experience in Windows Firewall configuration, port blocking and network traffic filtering.

## Screenshots
All practical screenshots are available in the `screenshots` folder.

**Internship:** Cyber Security  
**Task:** 04 – Setup and Use a Firewall
