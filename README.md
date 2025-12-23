# November22Threathunt
Incident Response report from Threat Hunt

<img width="547" height="857" alt="Screenshot 2025-12-23 at 1 23 05 PM" src="https://github.com/user-attachments/assets/00871195-4d10-462a-a5f5-648efacef260" />


📝 INCIDENT RESPONSE REPORT

Date of Report: 2025-11-22  
Severity Level: HIGH  
Report Status: Open  
Escalated To: Incident Response Team  
Incident ID: AZUKI-2025-NOV-PORT-OF-ENTRY
Analyst: Brian Sanford

 📌 SUMMARY OF FINDINGS

- External attacker gained initial access on **11/19/2025** via a **RemoteInteractive (RDP) login** using the compromised account **kenji.sato** from external IP **88.97.178.12**.
- Post-login activity shows **immediate hands-on-keyboard behavior**, indicating interactive control rather than automated malware.
- **Network discovery** was performed using `ARP.EXE -a` to enumerate internal IP and MAC addresses.
- **Defensive evasion** was observed through the creation of a hidden and system-marked staging directory at `C:\ProgramData\WindowsCache` and the addition of **Microsoft Defender exclusions** for `.bat`, `.ps1`, `.exe`, and key folder paths.
- The attacker used **living-off-the-land techniques**, abusing `certutil.exe` to download a malicious payload (`svchost.exe`) from **78.141.196.6**.
- **Persistence** was established via a scheduled task named **“Windows Update Check”**, configured to execute the malicious payload daily with **SYSTEM privileges**.
- **Command-and-control (C2)** communication was confirmed between the malicious `svchost.exe` and **78.141.196.6** over **port 443**, blending with normal HTTPS traffic.
- **Credential dumping** occurred using a renamed **Mimikatz** binary (`mm.exe`) executing `sekurlsa::logonpasswords` against **LSASS** memory.
- **Data collection and exfiltration** included staging sensitive files into `export-data.zip` and uploading them via **Discord webhooks**, confirming data theft.
- The attacker performed **anti-forensics and persistence hardening**, including clearing Windows Security logs, creating a hidden local administrator account (**support**), and laterally moving via `mstsc.exe` to internal host **10.1.0.188**.

👤 WHO

Attacker Source IPs  
Initial Access IP: 88.97.178.12  
Lateral Movement: 10.1.0.188  
External C2: 78.141.196.6  
Compromised  
Accounts: Kenji.sato 
Systems: azuki-sl

📂 WHAT (Event Summary)

## 🚩 Flags & Indicators of Compromise (IOCs)

| Flag # | IOC Category | Flag Answer | Timestamp |
|------:|-------------|-------------|-----------|
| 1 | Initial access source IP | **88.97.178.12** | 2025-11-19T18:36:18Z |
| 2 | Compromised user account | **kenji.sato** | 2025-11-19T18:36:18Z |
| 3 | Network reconnaissance tool | **ARP.EXE** | 2025-11-19T19:04:01.773778Z |
| 4 | Malware staging directory | `C:\ProgramData\WindowsCache` | 2025-11-19T19:05:33.7665036Z |
| 5 | Windows Defender file extension exclusions | **3 extensions added** | 2025-11-19T18:49:27–29Z |
| 6 | Windows Defender folder path exclusion | `C:\Users\KENJI~1.SAT\AppData\Local\Temp` | 2025-11-19T18:49:27.6830204Z |
| 7 | Download utility abuse (LOLBin) | **certutil.exe** | 2025-11-19T19:07:21.0804181Z |
| 8 | Persistence – Scheduled Task name | **Windows Update Check** | 2025-11-19T19:07:46.9796512Z |
| 9 | Scheduled Task target (malware path) | `C:\ProgramData\WindowsCache\svchost.exe` | 2025-11-19T19:07:46.9796512Z |
| 10 | Command-and-control (C2) server | **78.141.196.6** | 2025-11-19T19:08:xxZ |
| 11 | C2 communication port | **443** | 2025-11-19T19:08:xxZ |
| 12 | Credential theft tool | **mm.exe** | 2025-11-19T19:08:26.2804285Z |
| 13 | Credential extraction module | **sekurlsa::logonpasswords** | 2025-11-19T19:08:26.2804285Z |
| 14 | Data staging archive | **export-data.zip** | 2025-11-19T19:09:21.3267384Z |
| 15 | Exfiltration channel | **Discord** | 2025-11-19T19:09:21.3267384Z |
| 16 | First event log cleared | **Security** | 2025-11-19T19:11:39.0934399Z |
| 17 | Persistence account created | **support** | 2025-11-19T19:09:48.8932721Z |
| 18 | Malicious script executed | **wupdate.ps1** | 2025-11-19T18:37:41.1147957Z |
| 19 | Lateral movement target | **10.1.0.188** | 2025-11-20T15:01:53.2817053Z |
| 20 | Lateral movement tool | **mstsc.exe** | 2025-11-19T19:10:41.372526Z |

⏱ WHEN (UTC Timeline) 
11-19 Initial access 2025-11-19T18:36:18Z 
11-19 Malware staging 2025-11-19T19:05:33.7665036Z 
11-19 Persistence Mechanism 2025-11-19T19:07:46.9796512Z 
11-19 C2 server 2025-11-19T19:08:xxZ 
11-19 Credential theft 2025-11-19T19:09:21.3267384Z 
11-19 Persistence account created 2025-11-19T19:09:48.8932721Z 
11-19 Payload executed 2025-11-19T18:37:41.1147957Z 
11-19 Lateral movement target 2025-11-20T15:01:53.2817053Z

## 🖥 WHERE (Infrastructure Impact)

### Compromised Host
- **azuki-sl**

### Attacker Infrastructure
- **External IPs:**
  - 88.97.178.12 (Initial access / RDP)
  - 78.141.196.6 (Payload hosting & C2)
- **Internal movement IP:**
  - 10.1.0.188

### Malware / Staging Locations
- `C:\ProgramData\WindowsCache`
- `C:\ProgramData\WindowsCache\svchost.exe`
- `C:\Users\KENJI~1.SAT\AppData\Local\Temp`
- `C:\Users\KENJI~1.SAT\AppData\Local\Temp\wupdate.ps1`

### Data Staging & Exfiltration Artifacts
- `C:\ProgramData\WindowsCache\export-data.zip`
- Discord Webhook (used for data exfiltration)

### Persistence Mechanisms
- **Scheduled Task:** `Windows Update Check`
- **Hidden Local Admin Account:** `support`

### Lateral Movement Targets
- **Internal Host:** `10.1.0.188`
- **Remote Access Tool:** `mstsc.exe`


## ❓ WHY (Attacker Motivation & Root Cause)

### Root Cause
- Compromise of valid user credentials (**kenji.sato**) enabled unauthorized **RemoteInteractive (RDP)** access from an external IP.
- Lack of conditional access or strong MFA enforcement allowed the attacker to authenticate without additional challenge.

### Attacker Objectives
- **Establish persistent access** to the compromised system using scheduled tasks and hidden administrator accounts.
- **Harvest credentials** by dumping LSASS memory using a Mimikatz-based tool to expand access across the environment.
- **Discover internal network assets** to identify high-value systems for lateral movement.
- **Collect and stage sensitive business data**, including supplier contracts and pricing information.
- **Exfiltrate stolen data** using legitimate cloud services (Discord) to evade detection.
- **Maintain stealth and evade defenses** through Microsoft Defender exclusions, log clearing, and use of living-off-the-land binaries.

### Business Impact
- Exposure of confidential supplier and pricing data, directly enabling competitor undercutting.
- Increased risk of broader domain compromise due to credential theft and lateral movement.
- Potential regulatory and reputational impact due to unauthorized data disclosure.

## ⚙️ HOW (Full Attack Chain)

- Initial access achieved via **RemoteInteractive (RDP)** login using compromised credentials (**kenji.sato**) from external IP **88.97.178.12**.
- Attacker established an **interactive session** and immediately executed hands-on-keyboard commands, indicating manual control.
- **Initial payload retrieval** performed via PowerShell (`wupdate.ps1`) downloaded from **78.141.196.6** to a Defender-excluded Temp directory.
- **Internal network reconnaissance** conducted using `ARP.EXE -a` to enumerate local IP and MAC addresses.
- **Privilege and context validation** performed to confirm access level and system environment.
- **Hidden staging directory** created at `C:\ProgramData\WindowsCache` using `attrib.exe +h +s` to conceal malicious artifacts.
- **Microsoft Defender evasion** implemented by adding file extension (`.bat`, `.ps1`, `.exe`) and folder path exclusions.
- **Living-off-the-land binary abuse** used to download the primary malware payload via `certutil.exe`, saving a malicious `svchost.exe` to the staging directory.
- **Persistence mechanism** established through a scheduled task named **“Windows Update Check”**, configured to execute the malicious binary daily with **SYSTEM** privileges.
- **Command-and-control communication** initiated between the malicious `svchost.exe` and **78.141.196.6** over **HTTPS (port 443)**.
- **Credential dumping** executed using a renamed Mimikatz binary (`mm.exe`) with the `sekurlsa::logonpasswords` module targeting LSASS memory.
- **Data collection and staging** performed by compressing sensitive files into `export-data.zip` within the hidden staging directory.
- **Data exfiltration** carried out using `curl.exe` to upload the archive to a **Discord webhook**, leveraging legitimate cloud infrastructure.
- **Anti-forensics activity** observed, including clearing Windows Security event logs via `wevtutil.exe`.
- **Persistence hardening** achieved by creating a hidden local administrator account (**support**).
- **Lateral movement** conducted using stored credentials (`cmdkey.exe`) and **RDP (`mstsc.exe`)** to internal host **10.1.0.188**.

## 🚨 IMPACT ASSESSMENT

### Actual Impact
- Compromise of valid corporate credentials via unauthorized RDP access.
- Full takeover of a privileged user account (**kenji.sato**), enabling unrestricted system control.
- Theft of authentication material through **LSASS memory dumping** using a Mimikatz-based tool.
- Exfiltration of sensitive administrative and operational data packaged into `export-data.zip`.
- Abuse of trusted cloud infrastructure (**Discord webhooks**) to covertly transfer stolen data outside the environment.
- Establishment of multiple persistence mechanisms, including a **scheduled task** running with SYSTEM privileges and creation of a **hidden local administrator account**.

### Risk Level
**CRITICAL**

🛠 RECOMMENDATIONS  

🔥 IMMEDIATE  
Disable kenji.sato account
Disconnect azuki-sl from the network  
Block 78.141.196.6  
Reset all privileged credentials  

## ⏳ SHORT-TERM ACTIONS (1–7 DAYS)

- Perform an **enterprise-wide credential reset**, prioritizing privileged, service, and recently used accounts.
- **Isolate and rebuild the compromised host (azuki-sl)** from a known-good image to ensure complete eradication.
- Remove unauthorized artifacts, including the **scheduled task “Windows Update Check”**, malicious binaries, and hidden directories.
- Conduct a **domain-wide audit of registry autoruns, scheduled tasks, and startup folders** to identify persistence mechanisms.
- Review and remediate **Microsoft Defender exclusions**, restoring secure default configurations.
- Invalidate and rotate any credentials potentially exposed through **LSASS memory dumping**.
- Deploy **enhanced RDP monitoring and alerting**, focusing on RemoteInteractive logons from external IP addresses.
- Block known **IOC IPs and domains** (e.g., `78.141.196.6`, `88.97.178.12`) at network and endpoint controls.
- Preserve and centralize **forensic artifacts and logs** for follow-on investigation and threat intelligence sharing.


## 🛡 LONG-TERM RECOMMENDATIONS

- Enforce **multi-factor authentication (MFA)** for all privileged and remote-access accounts, including RDP access.
- Restrict and harden **Remote Desktop Services**, including IP allowlists and conditional access policies.
- Implement **network segmentation** to limit lateral movement between user workstations and sensitive servers.
- Enable **LSASS protection (RunAsPPL)** to prevent credential dumping from memory.
- Strengthen **Microsoft Defender for Endpoint** policies to block or alert on abuse of LOLBins such as `certutil.exe`, `schtasks.exe`, `wevtutil.exe`, `curl.exe`, and `attrib.exe`.
- Monitor and alert on **Defender exclusion changes**, including file extension and folder path exclusions.
- Apply **scheduled task creation monitoring**, especially tasks configured to run as SYSTEM or with deceptive names.
- Block or tightly control outbound connections to **non-business cloud services** (e.g., Discord webhooks) to reduce exfiltration risk.
- Implement enhanced **PowerShell logging** (Script Block, Module, and Transcription logging) and retain logs centrally.
- Conduct regular **credential hygiene reviews**, including password rotation and removal of unauthorized local administrator accounts.


 📎 APPENDIX A 
 
## 🎯 MITRE ATT&CK Technique Mapping

| Tactic               | Technique                                   | Technique ID |
|----------------------|---------------------------------------------|--------------|
| Initial Access       | Valid Accounts (RDP)                         | T1078        |
| Initial Access       | Remote Services (RDP)                        | T1133        |
| Execution            | PowerShell                                   | T1059.001    |
| Execution            | Command and Scripting Interpreter (CMD)     | T1059.003    |
| Discovery            | Network Service Discovery (ARP)              | T1016        |
| Discovery            | File and Directory Discovery                 | T1083        |
| Discovery            | Process Discovery                            | T1057        |
| Defense Evasion      | Modify Defender Exclusions                   | T1562.001    |
| Defense Evasion      | Masquerading (Hidden/System Files)           | T1036.004    |
| Defense Evasion      | Living Off the Land (Certutil)               | T1105        |
| Persistence          | Scheduled Task/Job                           | T1053.005    |
| Persistence          | Create Account (Local Administrator)         | T1136.001    |
| Credential Access    | OS Credential Dumping (LSASS)                | T1003.001    |
| Lateral Movement     | Remote Desktop Protocol                      | T1021.001    |
| Lateral Movement     | Use of Stored Credentials                   | T1550.002    |
| Collection           | Archive Collected Data (ZIP)                 | T1560.001    |
| Command and Control  | Web Protocols (HTTPS)                        | T1071.001    |
| Exfiltration         | Exfiltration to Cloud Storage (Discord)      | T1567.002    |
| Impact               | Clear Windows Event Logs                     | T1070.001    |




# 📚 APPENDIX D — KQL QUERIES

## Query 1 – Broad Activity Starting Point
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  

Use Case: 
Establishes a full baseline of process execution on the compromised host during the suspected attack window. 
Analyst Intent: 
This query is intentionally broad to avoid premature filtering. It ensures no early attacker activity is missed before narrowing into specific techniques or tools. 

## Query 2 – RemoteInteractive Logon Detection (Initial Access)
DeviceLogonEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where LogonType == "RemoteInteractive"  
| project Timestamp, DeviceName, AccountName, LogonType, ActionType, RemoteIP  
| order by Timestamp asc  

Use Case: 
Identifies successful RDP logons to the system. 
Analyst Intent: 
RemoteInteractive logons from external sources are a common initial access vector. This query isolates human‑driven access as opposed to background system activity. 

## Query 3 – Remote IP Attribution for Compromised Account
DeviceLogonEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where AccountName == "kenji.sato"  
| distinct RemoteIP  

Use Case: 
Identifies all IP addresses associated with the compromised account’s logons. 
Analyst Intent: 
Separating internal vs external IPs allows attribution of the initial breach source and confirms credential misuse rather than local compromise. 

## Query 4 – Post-Access Command Execution Timeline
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19T18:36:21Z)  
| where Timestamp < datetime(2025-11-19T20:36:21Z)  
| where DeviceName == "azuki-sl"  
| where AccountName == "kenji.sato"  
| project Timestamp, FileName, ProcessCommandLine, AccountName  
| order by Timestamp asc  

Use Case: 
Builds a chronological execution chain immediately following initial access. 
Analyst Intent: 
This reveals attacker intent, tradecraft maturity, and sequencing of discovery, staging, persistence, and exfiltration activities. 

## Query 5 – Network Discovery Activity
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where ProcessCommandLine has "arp -a"  
| project Timestamp, FileName, ProcessCommandLine  

Use Case: 
Detects enumeration of internal network topology. 
Analyst Intent: 
ARP enumeration strongly indicates hands‑on‑keyboard reconnaissance and preparation for lateral movement. 
 
## Query 6 – Hidden/System Directory Creation (Defense Evasion)
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where ProcessCommandLine has_any ("attrib", "mkdir", "md", "New-Item")  
| project Timestamp, FileName, ProcessCommandLine  

Use Case: 
Detects creation or modification of directories used for covert storage. 
Analyst Intent: 
The use of +h +s attributes is a classic masquerading technique used to hide malware, tools, and stolen data. 

## Query 7 – Defender File Extension Exclusions
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where RegistryKey has @"Exclusions\Extensions"  
| project Timestamp, RegistryValueName, RegistryValueData, ActionType  

Use Case: 
Identifies antivirus exclusions for specific file types. 
Analyst Intent: 
Attackers reduce detection probability by excluding executable and script extensions commonly used in their toolchain. 

## Query 8 – Defender Folder Path Exclusions
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where RegistryKey has @"Exclusions\Paths"  
| project Timestamp, RegistryValueName, RegistryValueData, ActionType  

Use Case: 
Detects folders explicitly excluded from antivirus scanning. 
Analyst Intent: 
Path exclusions allow entire malware staging directories to operate without inspection, enabling long‑term persistence. 

## Query 9 – External Payload Download Detection (LOLBin Abuse)
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where ProcessCommandLine has_any ("http", "https")  
| project Timestamp, FileName, ProcessCommandLine, AccountName  

Use Case: 
Surfaces processes downloading external resources. 
Analyst Intent: 
Identifies living‑off‑the‑land binaries (e.g., certutil.exe) used to evade perimeter and endpoint detection. 

## Query 10 – Scheduled Task Persistence Creation
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where FileName == "schtasks.exe"  
| project Timestamp, FileName, ProcessCommandLine  

Use Case: 
Detects creation or modification of scheduled tasks. 
Analyst Intent: 
Scheduled tasks running as SYSTEM provide reliable reboot‑resistant persistence and often masquerade as legitimate maintenance jobs. 

## Query 11 – Suspicious svchost.exe Network Activity
DeviceNetworkEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where InitiatingProcessFileName == "svchost.exe"  
| project Timestamp, RemoteIP, RemotePort, InitiatingProcessFolderPath  

Use Case: 
Identifies outbound network connections made by suspicious binaries. 
Analyst Intent: 
Mapping process → destination IP enables confirmation of active C2 communication and infrastructure attribution. 

## Query 12 – Command & Control Port Identification
DeviceNetworkEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where RemoteIP == "78.141.196.6"  
| project Timestamp, RemoteIP, RemotePort, InitiatingProcessFileName  

Use Case: 
Identifies ports used for command‑and‑control traffic. 
Analyst Intent:  
Use of TCP 443 indicates encrypted HTTPS traffic designed to blend into normal enterprise web traffic.  

## Query 13 – Credential Dumping Detection (LSASS Access)
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where ProcessCommandLine has_any ("lsass", "sekurlsa", "MiniDump", "comsvcs.dll")  
| project Timestamp, FileName, ProcessCommandLine  

Use Case: 
Detects attempts to access or dump LSASS memory. 
Analyst Intent: 
Credential dumping represents a major escalation point enabling domain compromise and lateral spread. 

## Query 14 – Data Staging via Archive Creation
DeviceFileEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where FileName endswith ".zip"  
| project Timestamp, FileName, FolderPath, ActionType  

Use Case: 
Identifies compressed archives used for data collection. 
Analyst Intent: 
Attackers consolidate stolen data to reduce exfiltration size and minimize network noise. 

## Query 15 – Cloud-Based Data Exfiltration Detection
DeviceNetworkEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where InitiatingProcessCommandLine has_any ("curl", "http", "https")  
| project Timestamp, RemoteIP, RemotePort, InitiatingProcessCommandLine  

Use Case: 
Detects outbound data transfers to cloud services. 
Analyst Intent: 
Abusing legitimate platforms (e.g., Discord webhooks) bypasses traditional DLP and egress filtering controls. 

## Query 16 – Event Log Clearing (Anti-Forensics)
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where ProcessCommandLine has "wevtutil"  
| project Timestamp, FileName, ProcessCommandLine  

Use Case: 
Detects attempts to erase forensic evidence. 
Analyst Intent: 
Log clearing indicates end‑stage attacker activity and intent to delay detection and response. 

## Query 17 – Backdoor Account Creation
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where ProcessCommandLine has "/add"  
| project Timestamp, FileName, ProcessCommandLine

Use Case: 
Identifies creation of new local users and privilege escalation. 
Analyst Intent: 
Hidden admin accounts provide durable access even if original credentials are revoked. 

## Query 18 – Early-Stage Script Execution
DeviceFileEvents  
| where Timestamp >= datetime(2025-11-19T18:36:18Z)  
| where Timestamp < datetime(2025-11-19T18:41:18Z)  
| where DeviceName == "azuki-sl"  
| distinct InitiatingProcessCommandLine  

Use Case: 
Identifies scripts executed immediately after initial access. 
Analyst Intent: 
Early automation reveals attacker tooling, staging logic, and entry‑point methodology. 

## Query 19 – Lateral Movement Detection
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where ProcessCommandLine has_any ("cmdkey", "mstsc")  
| project Timestamp, FileName, ProcessCommandLine  

Use Case: 
Detects credential reuse and RDP‑based lateral movement. 
Analyst Intent: 
Use of native Windows tools allows attackers to blend into legitimate admin activity. 

## Query 20 – RDP-Based Lateral Movement Tool Confirmation
DeviceProcessEvents  
| where Timestamp >= datetime(2025-11-19)  
| where Timestamp < datetime(2025-11-20)  
| where DeviceName == "azuki-sl"  
| where FileName == "mstsc.exe"  
| project Timestamp, FileName, ProcessCommandLine  








