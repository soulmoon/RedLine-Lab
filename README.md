# 🕵️‍♂️ RedLine Lab  

Employ Volatility to analyze a memory dump, identifying suspicious processes, network IOCs, memory protections, and attacker's command-and-control infrastructure.

---

## 📂 Category
- 🖥️ Endpoint Forensics  

## 🎯 Tactics
- ⬆️ Privilege Escalation  
- 🛡️ Defense Evasion  
- 📡 Command and Control  

## 🛠️ Tools
- Volatility  
- Strings  

---

## 📖 Scenario  
As a member of the Security Blue team, your assignment is to analyze a memory dump using Redline and Volatility tools. Your goal is to trace the steps taken by the attacker on the compromised machine and determine how they managed to bypass the Network Intrusion Detection System (NIDS). Your investigation will identify the specific malware family employed in the attack and its characteristics. Additionally, your task is to identify and mitigate any traces or footprints left by the attacker.  

---

## ❓ Questions  

**Q1**  
What is the name of the suspicious process?  
>> oneetx.exe  
<img width="940" height="381" alt="image" src="https://github.com/user-attachments/assets/23ffb993-9b2b-4597-8e14-fe28b05ff4fa" />

**Q2**  
What is the child process name of the suspicious process?  
>> rundll32.exe  
<img width="940" height="354" alt="image" src="https://github.com/user-attachments/assets/2fd18cf5-100d-4c51-8b52-e91354e98a1c" />

**Q3**  
What is the memory protection applied to the suspicious process memory region?  
>> PAGE_EXECUTE_READWRITE
<img width="940" height="176" alt="image" src="https://github.com/user-attachments/assets/cb1dab61-76ff-4fbd-a9a1-308c63b74131" />

**Q4**  
What is the name of the process responsible for the VPN connection?  
>> outline.exe  
<img width="940" height="113" alt="image" src="https://github.com/user-attachments/assets/cba6355c-9949-4376-975a-dd0f0c82a1db" />
<img width="940" height="202" alt="image" src="https://github.com/user-attachments/assets/dc1ba9af-e6b5-4c82-a503-14822d300d8b" />

**Q5**  
What is the attacker's IP address?  
>> 77.91.124.20  
<img width="940" height="127" alt="image" src="https://github.com/user-attachments/assets/248de806-bf85-47dd-8a80-a54f6ed62ae7" />

**Q6**  
What is the full URL of the PHP file that the attacker visited?  
>> http://77.91.124.20/store/games/index.php  

**Q7**  
What is the full path of the malicious executable?  
>> C:\Users\Tammam\AppData\Local\Temp\c3912af058\oneetx.exe  
<img width="940" height="57" alt="image" src="https://github.com/user-attachments/assets/d3b522c9-4254-420c-b5b7-b931c2e73eee" />

---

## 📝 Volatility Commands Reference  

| **Q#** | **Command** | **Purpose / Expected Outcome** |
|--------|-------------|-------------------------------|
| Q1 | `python3 vol.py -f /home/kali/Downloads/temp_extract_dir/MemoryDump.mem windows.pstree.PsTree` | List all processes hierarchically; identify suspicious process (oneetx.exe). |
| Q2 | `python3 vol.py -f /home/kali/Downloads/temp_extract_dir/MemoryDump.mem windows.pstree.PsTree` | Find child processes of suspicious process (rundll32.exe). |
| Q3 | 1. `python3 vol.py -f /home/kali/Downloads/temp_extract_dir/MemoryDump.mem windows.pstree.PsTree` <br> 2. `python3 vol.py -f /home/kali/Downloads/temp_extract_dir/MemoryDump.mem windows.vadinfo.VadInfo --pid <PID>` | Check memory protection for suspicious process memory regions. |
| Q4 | `python3 vol.py -f /home/kali/Downloads/temp_extract_dir/MemoryDump.mem windows.pslist` | Identify network-related processes; find VPN process (outline.exe). |
| Q5 | `python3 vol.py -f /home/kali/Downloads/temp_extract_dir/MemoryDump.mem windows.netscan.NetScan | grep oneetx.exe` | List network connections for suspicious process; find attacker IP (77.91.124.20). |
| Q6 | N/A | Determine the full URL visited by the attacker from network analysis. |
| Q7 | `python3 vol.py -f /home/kali/Downloads/temp_extract_dir/MemoryDump.mem windows.pstree.PsTree` | Locate full path of malicious executable (oneetx.exe). |

---

## ⚡ Quick Reference Cheat Sheet – RedLine Lab

| **Analysis Area** | **Plugin / Command** | **Target / Indicator** | **Notes** |
|------------------|-------------------|----------------------|-----------|
| Suspicious Process | `windows.pstree.PsTree` | oneetx.exe | Hierarchical process view; identify unusual processes. |
| Child Process | `windows.pstree.PsTree` | rundll32.exe | Shows child processes of suspicious process. |
| Memory Protection | `windows.vadinfo.VadInfo --pid <PID>` | oneetx.exe memory regions | Check memory permissions; detect RWX regions used by malware. |
| VPN / Network Process | `windows.pslist` | outline.exe | Identify processes creating network connections (VPN or C2). |
| Network Connections | `windows.netscan.NetScan | grep oneetx.exe` | Attacker IP: 77.91.124.20 | Lists network connections for suspicious process. |
| Malicious URL | N/A | http://77.91.124.20/store/games/index.php | Extracted from network analysis or memory strings. |
| Malicious Executable Path | `windows.pstree.PsTree` | C:\Users\Tammam\AppData\Local\Temp\c3912af058\oneetx.exe | Locate file path of malware on the host. |
| Memory Strings / IOC | `strings` | Malware indicators, URLs, domains | Use for quick IOC extraction from memory dumps. |
| Persistence / Defense Evasion | `malfind` | Suspicious RWX memory regions | Identify code injection or shellcode in memory. |

### ✅ How to Use
1. Start with **PsTree** to identify suspicious processes and their children.  
2. Check **VadInfo** or **malfind** for memory protections and suspicious RWX regions.  
3. Identify network activity with **pslist** and **netscan** to find VPN or C2 communications.  
4. Extract URLs, IPs, and file paths for further IOC analysis.  
5. Cross-reference findings with strings or other memory artifacts for attack indicators.  

---

This cheat sheet lets you **analyze memory dumps quickly**: suspicious processes, their network connections, memory protections, and potential malware artifacts all in one table.  

---
