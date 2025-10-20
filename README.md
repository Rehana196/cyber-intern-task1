# cyber-intern-task1
Cyber Security Internship Task 1: Network Reconnaissance. This repository contains the results of an Nmap port scan on a local network, including packet analysis with Wireshark and a security assessment of discovered open ports.
## 1. Nmap Scan Results (Step 4)
Here is the output from the nmap -sS 192.168.56.1 scan:
[nmap-output.png.docx](https://github.com/user-attachments/files/23002653/nmap-output.png.docx)
## 2. Wireshark Analysis (Step 5)
I used Wireshark to capture the Nmap scan. The capture confirmed the TCP SYN scan:
* *Open Ports (e.g., 445):* My IP (10.0.2.15) sent a [SYN] packet, and the target (192.168.56.1) replied with [SYN, ACK]. My machine then sent [RST].
* *Closed Ports:* My IP sent [SYN], and the target replied with [RST, ACK].
* *Filtered Ports:* My IP sent [SYN], but no response was received.
 [wireshark_output.docx](https://github.com/user-attachments/files/23002790/wireshark_output.docx)
## 3. Research on Open Ports (Step 6)
* *135/tcp (msrpc):* Microsoft Remote Procedure Call. A core Windows service that allows programs to communicate over a network.
* *139/tcp (netbios-ssn):* NetBIOS Session Service. An older protocol used for Windows file and printer sharing.
* *445/tcp (microsoft-ds):* The main port for SMB (Server Message Block), which is the modern protocol for Windows file and printer sharing.
* *5357/tcp (wsdapi):* Web Services for Devices. Used by Windows to discover devices like printers and other computers on the network.
## 4. Security Risk Analysis (Step 7)
The target 192.168.56.1 appears to be a Windows machine with high-risk ports exposed.
* *High Risk (Ports 135, 139, 445):* These ports are famously targeted by hackers. They are vulnerable to remote code execution exploits like *EternalBlue (MS17-010)*, which was used by the WannaCry ransomware. An attacker could use these ports to gain full control of the system, steal files, or install malware.
* *Low Risk (Port 5357):* This port is less dangerous, but it confirms the machine is a modern Windows device, which helps an attacker narrow down which exploits to use.
## 5.scan results file(Step 8)
[scan_results.txt.docx](https://github.com/user-attachments/files/23003093/scan_results.txt.docx)

