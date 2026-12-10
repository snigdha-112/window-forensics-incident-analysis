# window-forensics-incident-analysis
Digital forensics : investigating a hacked Windows system using FTK Imager and Autopsy, covering disk imaging, registry forensics, dirty hive detection, and event log analysis.
.

# Overview
A disk image of the compromised machine was created and treated as evidence. A duplicate copy was used for analysis so the original stayed untouched.

# Objectives
- Create a forensic image of the hacked system
- Extract and examine Windows registry files
- Detect whether the system is a dirty or clean hive
- Identify the user active during the attack
- Analyze event logs to trace suspicious activity

# Tools Used
- FTK Imager (disk imaging)
- Autopsy (file extraction and analysis)
- Hex viewer (header inspection)
- Windows Event Viewer (log analysis)

# Methodology
1. Created an image of the hacked system with FTK Imager
2. Saved it as an evidence file and made a duplicate for investigation
3. Extracted registry files: NTUSER.dat, UsrClass.dat, SAM, SECURITY, SOFTWARE, SYSTEM
4. Checked for a dirty hive by comparing header HEX values
5. Identified the active user from the security logs
6. Examined Security.evtx, Application.evtx, and System.evtx


# Key Findings

- **Dirty hive detected:** The HEX values at the 4th and 8th positions of NTUSER.dat did not match, which indicated the system image had been compromised.
- **Evidence preserved:** The hacked system was imaged with FTK Imager and a duplicate was used for analysis, so the original evidence stayed unchanged.
- **User activity traced:** UserAssist, RunMRU, and RecentDocs showed which programs and commands each user ran, with timestamps.
- **Logs analyzed:** Security.evtx, Application.evtx, System.evtx, and the PowerShell operational log were used to track logons, process creation (Event ID 4688), and allowed or blocked connections (Event IDs 5156 and 5157).
- **Hardware and USB history reviewed:** The registry showed that a webcam, microphone, and keyboard were connected. USB device history was checked for possible data transfer.
- **Background process found:** A VMware Tools entry was found running at startup under the Run registry key.
- **Media and browser artifacts examined:** Photos, videos, audio files, and browser history were checked for timestamps and metadata, and for hidden data using steganography.
- **Attacker traces checked:** UserAssist, RunMRU, and RecentDocs were used to look for the attacker's commands and for evidence that traces had been deleted.
# ScreenShots:
- **Suspicious user/account:**
- <img width="692" height="367" alt="image" src="https://github.com/user-attachments/assets/1974141f-c5b9-4e14-8983-566d49811771" />

- **Suspicious files or processes:**
- <img width="693" height="362" alt="image" src="https://github.com/user-attachments/assets/1ddd6271-1315-42ce-bacd-3914e6471661" />


# Report
Full report: Windows-Forensic-incident-Analysis.pdf

