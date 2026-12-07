# IT Administrator & Cybersecurity Assignments Repository

**Author:** Osazuwa Matthew Ogbebor (`osazuwamatthewogbebor@gmail.com`)  
**Team Track (Group Projects):** Team E (Backup Resilience, Recovery & Business Continuity)  
**Environment:** Windows 10 Pro (Build 19045), Windows PowerShell 5.1, Windows Batch (`.bat`), XAMPP, Steghide 0.5.1

This repository contains all completed lab reports alongside the original batch scripts, steganography lab files, and synthetic clinic sample data used across the demonstrations.

---

## Repository Structure

```text
IT_Administrator/
├── .gitignore
├── LICENSE
├── README.md
├── Lab_Reports/
│   ├── Individual/
│   │   ├── Presentation_2_System_Administration_Lab_Report.docx
│   │   ├── Batch_Scripting_Mini_Project_Lab_Report.docx
│   │   ├── Presentation_3_Windows_System_Administration_Lab_Report.docx
│   │   └── Presentation_4_Steganography_Lab_Report.docx
│   └── Team_E/
│       ├── Presentation_4_Team_E_Northstar_Health_CIA_Report.docx
│       └── Presentation_6_Cybersecurity_Startup_Journey_Team_E_Report.docx
├── Batch_Scripts/
│   └── Mini_Project-Scripts/
│       ├── System Auditing Scripts/                  (8 .txt batch scripts)
│       ├── Digital Security Automation Scripts/      (7 .txt batch scripts)
│       └── cryptographic_batch_Scripting/            (4 .txt batch scripts)
└── labs/
    ├── steganography/
    │   ├── cover-image.jpg
    │   └── sample_note.txt
    └── northstar_cia/
        └── northstar_patients.csv
```

---

## Report Classification: Individual vs. Team Deliverables

| Report File | Type | Scope & Topic |
| :--- | :--- | :--- |
| `Lab_Reports/Individual/Presentation_2_System_Administration_Lab_Report.docx` | **Individual** | Presentation 2 Windows PowerShell Tasks 1 to 10 (host inventory, storage, services, ports, event logs, local users, Robocopy, CSV export, hotfixes, SHA-256 drift check) |
| `Lab_Reports/Individual/Batch_Scripting_Mini_Project_Lab_Report.docx` | **Individual** | Execution, analysis, and defect review of all 19 Windows Batch security and auditing scripts in `Batch_Scripts/Mini_Project-Scripts/` |
| `Lab_Reports/Individual/Presentation_3_Windows_System_Administration_Lab_Report.docx` | **Individual** | Presentation 3 single-host PowerShell Tasks 01 to 20, local XAMPP verification, inventory/monitoring/backup exercises, JSON/PHP dashboard, and transcript logging (VirtualBox multi-VM tasks excluded) |
| `Lab_Reports/Individual/Presentation_4_Steganography_Lab_Report.docx` | **Individual** | Presentation 4 Practical Lab A: hiding and extracting a payload with Steghide 0.5.1 using `labs/steganography/` and comparing cryptography vs. steganography |
| `Lab_Reports/Team_E/Presentation_4_Team_E_Northstar_Health_CIA_Report.docx` | **Team (Team E)** | Northstar Health Network security engineering plan: Threat Model, Asset Inventory, CIA Triad demonstrations (`labs/northstar_cia/northstar_patients.csv`), RPO/RTO Recovery Plan, Recommendations, and One-Page Incident Response Plan |
| `Lab_Reports/Team_E/Presentation_6_Cybersecurity_Startup_Journey_Team_E_Report.docx` | **Team (Team E)** | VaultKeep NG startup workshop deliverables: Idea discovery, MVP scope, 2-week pilot & trust rules, 30-day Go-To-Market & pricing model, Nigeria compliance register, and 7-slide pitch |

---

## Detailed Report Breakdown & How to Reproduce Each Lab

### 1. Presentation 2: System Administration Lab Report (Individual)
- **Report:** `Lab_Reports/Individual/Presentation_2_System_Administration_Lab_Report.docx`
- **Commands Run (Tasks 1 to 10):**
  - **Host Inventory:** `Get-CimInstance Win32_OperatingSystem` formatted as `[pscustomobject]`
  - **Disk & Volume Filter:** `Get-Volume | Where-Object DriveLetter`
  - **Service Inspection:** `Get-Service -Name Spooler,BITS | Select-Object Name, Status, DisplayName`
  - **TCP Port Check:** `Test-NetConnection -ComputerName 'filesrv01' -Port 445 | Select-Object ComputerName, RemotePort, TcpTestSucceeded`
  - **Event Log Review:** `Get-WinEvent -FilterHashtable @{ LogName='System'; Level=1,2; StartTime=(Get-Date).AddHours(-24) } -MaxEvents 20`
  - **Local User Lifecycle:** `Read-Host -AsSecureString`, `New-LocalUser`, `Add-LocalGroupMember`, `Remove-LocalUser`
  - **Folder Copy:** `robocopy 'C:/LabData' 'C:/LabBackup' /E /R:2 /W:2` with `$LASTEXITCODE -ge 8` check
  - **Service Export:** `Get-Service | Select-Object Name, DisplayName, Status | Export-Csv -Path 'C:/Lab/services.csv' -NoTypeInformation`
  - **Update History:** `Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10`
  - **Drift Detection:** `(Get-FileHash 'C:/Lab/app.conf' -Algorithm SHA256).Hash` baseline comparison

---

### 2. Batch Scripting Mini-Project Lab Report (Individual)
- **Report:** `Lab_Reports/Individual/Batch_Scripting_Mini_Project_Lab_Report.docx`
- **Source Scripts Included:** `Batch_Scripts/Mini_Project-Scripts/` (19 original `.txt` scripts across 3 folders)
  - **System Auditing Scripts (8):** `sys_info.txt`, `health_monitor_script.txt`, `audit.txt`, `admin_menu.txt`, `Active Port & Process Auditor.txt`, `Browser Extension & Wallet Injector Auditor.txt`, `Windows Event Log Brute-Force Detector.txt`, `SysAdmin_Dashboard.txt`
  - **Digital Security Automation Scripts (7):** `ARP Spoofing & MITM Detector.txt`, `Alternate Data Streams (ADS) Malware Hunter.txt`, `DNS Cache & Hosts File Hijack Scanner.txt`, `DoD 5220.22-M Style Secure File Shredder.txt`, `Local Privilege & Admin Group Watchdog.txt`, `Persistence Mechanism Hunter (Run Keys & Tasks).txt`, `Rogue Wi-Fi Blocker.txt`
  - **Cryptographic Batch Scripting (4):** `SHA-256 File Integrity Baseline & Verifier.txt`, `EFS (Encrypting File System) Folder Vault.txt`, `Code-Signing Certificate & Binary Verifier.txt`, `FIM_Dashboard.txt`
- **Notable Script Findings Documented:**
  - Unescaped `&` characters in `echo` and `title` lines split commands in `health_monitor_script.txt` and `SysAdmin_Dashboard.txt` unless escaped as `^&`.
  - Unescaped `)` inside `violation(s)` on line 229 of `FIM_Dashboard.txt` prematurely terminates the `if (...)` block in `cmd.exe`, and `[!]` collides with `enabledelayedexpansion`.
  - `ARP Spoofing & MITM Detector.txt` flags broadcast MAC `ff-ff-ff-ff-ff-ff` across `192.168.89.255` and `255.255.255.255` as a benign false positive.
  - `Rogue Wi-Fi Blocker.txt` should validate `%errorlevel%` and elevation before printing confirmation.

#### How to Run the Batch Scripts
1. Copy the `.txt` scripts into a working folder as `.bat` files from PowerShell:
   ```powershell
   New-Item -ItemType Directory -Force "C:\LabScripts" | Out-Null
   Get-ChildItem ".\Batch_Scripts\Mini_Project-Scripts" -Recurse -Filter "*.txt" | ForEach-Object {
       Copy-Item $_.FullName (Join-Path "C:\LabScripts" ($_.BaseName + ".bat")) -Force
   }
   Set-Location "C:\LabScripts"
   ```
2. Invoke scripts containing spaces or `&` in PowerShell using the `&` call operator:
   ```powershell
   & ".\Active Port & Process Auditor.bat"
   & ".\sys_info.bat"
   ```
3. **Recommended Test Precautions:**
   - **File Shredder (`DoD 5220.22-M Style Secure File Shredder.bat`):** Test only on a newly created dummy text file (`"dummy" | Set-Content C:\LabScripts\dummy.txt`).
   - **ADS Hunter (`Alternate Data Streams (ADS) Malware Hunter.bat`):** Create a test directory and attach a harmless NTFS stream before scanning:
     ```powershell
     New-Item -ItemType Directory -Force "C:\LabScripts\ADS_Test" | Out-Null
     "Sample report" | Set-Content "C:\LabScripts\ADS_Test\report.txt"
     Set-Content -Path "C:\LabScripts\ADS_Test\report.txt" -Stream "hidden_payload" -Value "test"
     ```
   - **Temp File Option (`admin_menu.bat` Option 3):** Redirect `$env:TEMP` and `$env:TMP` to a test folder in your shell session before selecting Option 3 so your active Windows temp folder stays untouched.
   - **Elevated Scripts:** Run `Windows Event Log Brute-Force Detector.bat` and `Rogue Wi-Fi Blocker.bat` from an Administrator PowerShell window. After testing `Rogue Wi-Fi Blocker.bat`, clear the WLAN filter rules with:
     ```cmd
     netsh wlan delete filter permission=denyall networktype=infrastructure
     netsh wlan delete filter permission=allow ssid="YOUR_SSID" networktype=infrastructure
     ```

---

### 3. Presentation 3: Windows System Administration Lab Report (Individual)
- **Report:** `Lab_Reports/Individual/Presentation_3_Windows_System_Administration_Lab_Report.docx`
- **Scope:** Single-host PowerShell Tasks 01 to 20, local XAMPP port verification (`localhost:80` and `localhost:3306`), Exercises 1, 3, 4, 5, 6, 10, transcript logging, and read-only service/account/firewall baseline checks (VirtualBox multi-VM tasks excluded).
- **How to Reproduce:**
  ```powershell
  # Tasks 01-05 & Read-Only Baseline
  hostname
  Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
  Get-NetIPConfiguration
  Get-Service Spooler | Select-Object Name, Status, StartType
  Get-LocalUser | Select-Object Name, Enabled
  Get-NetFirewallProfile | Select-Object Name, Enabled

  # Exercise 1: System Inventory CSV
  New-Item -ItemType Directory -Force "C:\AdminLab\Reports" | Out-Null
  $OS = Get-CimInstance Win32_OperatingSystem
  $CS = Get-CimInstance Win32_ComputerSystem
  $Disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
  [PSCustomObject]@{
      Computer   = $env:COMPUTERNAME
      OS         = $OS.Caption
      RAMGB      = [math]::Round($CS.TotalPhysicalMemory / 1GB, 2)
      DiskFreeGB = [math]::Round($Disk.FreeSpace / 1GB, 2)
  } | Export-Csv C:\AdminLab\Reports\Inventory.csv -NoTypeInformation

  # Exercise 4: Disk Threshold Check (< 15%)
  Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" | ForEach-Object {
      $Pct = [math]::Round(($_.FreeSpace / $_.Size) * 100, 2)
      if ($Pct -lt 15) { Write-Warning "$($_.DeviceID) low space: $Pct%" }
      else { Write-Host "$($_.DeviceID) healthy: $Pct%" }
  }

  # Exercise 5: Timestamped XAMPP Backup (use C:\AdminLab\Backups if D: is CD-ROM)
  $Stamp = Get-Date -Format "yyyy-MM-dd_HH-mm-ss"
  $Target = Join-Path "C:\AdminLab\Backups\WebFiles" $Stamp
  New-Item $Target -ItemType Directory -Force | Out-Null
  Copy-Item "C:\xampp\htdocs\*" $Target -Recurse -Force
  ```
  - **Note:** Run state-modifying service, local user, firewall rule, and Security event log commands in an elevated Administrator PowerShell session.

---

### 4. Presentation 4: Steganography Practical Lab Report (Individual)
- **Report:** `Lab_Reports/Individual/Presentation_4_Steganography_Lab_Report.docx`
- **Original Lab Files Included:** `labs/steganography/cover-image.jpg`, `labs/steganography/sample_note.txt`
- **Prerequisites:** Download **Steghide 0.5.1 (Win32)** from SourceForge (`https://sourceforge.net/projects/steghide/`) and place `steghide.exe` on your `PATH`.
- **How to Reproduce:**
  ```powershell
  New-Item -ItemType Directory -Force ".\labs\steganography\lab_output" | Out-Null
  Copy-Item ".\labs\steganography\cover-image.jpg", ".\labs\steganography\sample_note.txt" ".\labs\steganography\lab_output\" -Force
  Set-Location ".\labs\steganography\lab_output"

  $pass = Read-Host "Enter lab passphrase"
  steghide.exe embed -cf cover-image.jpg -ef sample_note.txt -sf stego-image.jpg -p $pass -f
  steghide.exe info stego-image.jpg -p $pass
  steghide.exe extract -sf stego-image.jpg -xf recovered_note.txt -p $pass -f
  Get-Content .\recovered_note.txt
  ```

---

### 5. Presentation 4: Northstar Health Network CIA Triad Report (Team E)
- **Report:** `Lab_Reports/Team_E/Presentation_4_Team_E_Northstar_Health_CIA_Report.docx`
- **Synthetic Dataset Included:** `labs/northstar_cia/northstar_patients.csv`
- **Deliverables Included:**
  - Team Roles & Responsible Use matrix
  - Threat Model & 5-Class Asset Inventory (Patient Records, Lab Results, Staff Accounts, Appointment Schedules, Backup Archives)
  - CIA Controls Mapped to Incidents 1 to 3 (Disclosure, Tampering, Outage)
  - Live Task 1 (ACL + EFS AES-256), Task 2 (SHA-256 1-character tamper detection), and Task 3 (Robocopy backup + verified restore) demonstrations
  - Business Continuity RPO/RTO Recovery Plan, Findings & Recommended Actions, and a standalone **One-Page Incident Response Plan**
- **How to Reproduce Tasks 1 to 3:**
  ```powershell
  # Task 1: Confidentiality (ACL + EFS) on synthetic patient CSV copy
  New-Item -ItemType Directory -Force ".\labs\northstar_cia\demo_output\Confidential" | Out-Null
  $pFile = ".\labs\northstar_cia\demo_output\Confidential\northstar_patients.csv"
  Copy-Item ".\labs\northstar_cia\northstar_patients.csv" $pFile -Force
  icacls $pFile /inheritance:r /grant:r "$($env:USERNAME):(F)"
  cipher /e $pFile
  cipher /c $pFile

  # Task 2: Integrity (SHA-256 1-character change check)
  New-Item -ItemType Directory -Force ".\labs\northstar_cia\demo_output\Integrity" | Out-Null
  $lab = ".\labs\northstar_cia\demo_output\Integrity\lab_result_NS104.txt"
  "Patient: NS-104 | Test: Fasting Glucose | Result: 94 mg/dL | Status: Normal" | Set-Content $lab
  $orig = (Get-FileHash $lab -Algorithm SHA256).Hash
  "Patient: NS-104 | Test: Fasting Glucose | Result: 95 mg/dL | Status: Normal" | Set-Content $lab
  $curr = (Get-FileHash $lab -Algorithm SHA256).Hash
  "Original: $orig"; "Modified: $curr"; "Match: $($orig -eq $curr)"

  # Task 3: Availability (Robocopy backup + verified restore)
  robocopy "C:\ClinicData" "C:\BackupVault" /E /R:2 /W:1
  robocopy "C:\BackupVault" "C:\RestoredClinic" /E /R:2 /W:1
  ```
  - Back up EFS certificates via `certmgr.msc` whenever applying EFS on real records.

---

### 6. Presentation 6: Cybersecurity Startup Journey Report (Team E)
- **Report:** `Lab_Reports/Team_E/Presentation_6_Cybersecurity_Startup_Journey_Team_E_Report.docx`
- **Startup Concept:** **VaultKeep NG** (Backup Resilience, Verified Recovery & Business Continuity for 10 to 60 employee Nigerian SMEs).
- **Deliverables Included:**
  - **Stage 1 (Idea):** Target customer segment, one-sentence problem statement, value proposition, Team E Q5 evidence & 3 validation actions, 3 testable startup assumptions, and 6-field discovery interview scorecard.
  - **Stage 2 (Build):** One-page MVP scope, Team E Q5 acceptance test, 2-week pilot schedule & exit criteria, pre-engagement authorisation checklist, data-handling rules, and Team E Q5 pivot/stop success metrics.
  - **Stage 3 (Grow):** Positioning message, first 20 prospects list, 2 primary acquisition channels, sales funnel, and Team E Q5 pricing hypothesis (`N150,000/month` starter retainer, cost-to-serve breakdown, `~64.7%` estimated gross margin).
  - **Stage 4 (Compliance):** Team E Q5 legal/sector/insurance analysis and Nigeria Risk & Compliance Register (CAC, NDPA 2023 / NDPC GAID, Cybercrimes Amendment Act 2024).
  - **Final Pitch & Action Plan:** 7-slide pitch structure (3-minute pitch + clear ask), 30-day measurable milestones, and pre-pilot recommendations.

---

## Report Verification Standards
All `.docx` reports in this repository follow a uniform Calibri layout with embedded PowerShell execution screenshots, structured observation tables, and prioritised recommendations.

---

## Author, License & Copyright

- **Author:** Osazuwa Matthew Ogbebor
- **Email:** `osazuwamatthewogbebor@gmail.com`
- **Team Track:** Team E (Backup Resilience, Recovery & Business Continuity)
- **License:** MIT License (see [LICENSE](LICENSE))
- **Copyright:** Copyright (c) 2026 Osazuwa Matthew Ogbebor. All rights reserved under the terms of the MIT License.
