# HTB Sherlock: Assistant — Windows PCA Log Investigation

**Platform:** Hack The Box (Sherlocks)  
**Machine:** Windows Workstation (`cyberjunkie`)  
**Incident Date:** April 8, 2026 (UTC)  
**Logs Reviewed:** `PcaAppLaunchDic.txt`, `PcaGeneralDb0.txt`  
**Result:** True Positive (Data Archiving, Cloud Upload & File Wiping)  

---

## What Happened
After an attacker got onto the `cyberjunkie` machine over RDP, they used a few downloaded utilities to pack up files, move them off the system, and wipe their tracks. By checking Windows Program Compatibility Assistant (PCA) logs (`PcaAppLaunchDic.txt` and `PcaGeneralDb0.txt`), I traced every program they ran and how long each step took.

---

## Timeline of Activity (`2026-04-08` UTC)

* **11:30:26** – The attacker tried running `C:\Users\cyberjunkie\Downloads\7z2600-x64.exe` to install 7-Zip, but the first setup failed (`Installer failed` / exit code `0x1` in `PcaGeneralDb0.txt`).
* **11:30:39** – They ran `7z2600-x64.exe` a second time and the installation went through (`result: 0`).
* **11:32:00 – 11:32:08** – They launched `C:\Users\cyberjunkie\Downloads\rclone-v1.73.3-windows-amd64\rclone.exe` (`rclone v1.73.3`) directly from the GUI. Since `rclone` is a command-line tool, they killed it 8 seconds later (`exit code 0x1`).
* **11:37:07 – 11:40:03** – They opened 7-Zip File Manager (`C:\Program Files\7-Zip\7zFM.exe`) and spent 175 seconds collecting and zipping files.
* **11:40:16** – Right after closing 7-Zip, they opened `WindowsTerminal.exe` to run `rclone` from the command line.
* **11:42:11 – 11:43:38** – They installed `C:\Users\cyberjunkie\Downloads\Eraser 6.2.0.2996.exe` and ran `C:\Program Files\Eraser\Eraser.exe` to overwrite and permanently destroy the files they staged.

---

## Artifacts & Paths Found
* `C:\Users\cyberjunkie\Downloads\7z2600-x64.exe` & `C:\Program Files\7-Zip\7zFM.exe` (7-Zip)
* `C:\Users\cyberjunkie\Downloads\rclone-v1.73.3-windows-amd64\rclone.exe` (`rclone v1.73.3`)
* `C:\Users\cyberjunkie\Downloads\Eraser 6.2.0.2996.exe` & `C:\Program Files\Eraser\Eraser.exe` (Eraser)

---

## Screenshots
<img width="1920" height="1200" alt="Screenshot (5)" src="https://github.com/user-attachments/assets/6bbe0cdd-3c43-4a88-823a-7ba5adb7df8f" />
<img width="1920" height="1200" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/d7b27b25-fdbe-4b4b-b893-568b53023194" />

---

## MITRE ATT&CK Mapping
* **T1560.001** – Archive Collected Data: Archive via Utility (`7zFM.exe`)
* **T1567.002** – Exfiltration Over Web Service: Exfiltration to Cloud Storage (`rclone.exe`)
* **T1059** – Command and Scripting Interpreter (`WindowsTerminal.exe`)
* **T1070.004** – Indicator Removal: File Deletion (`Eraser.exe`)

---

## Cleanup & Next Steps
1. Kill active RDP sessions for `cyberjunkie`, reset the account password, and require MFA/NLA for remote logins.
2. Check firewall and proxy logs around `11:40 UTC` to see which cloud storage service `rclone.exe` connected to.
3. Uninstall 7-Zip, Rclone, and Eraser from the machine, and check Windows Security logs (`Event ID 4624`) to find the source IP of the RDP login.
4.
