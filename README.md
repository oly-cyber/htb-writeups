🔓 HackTheBox Writeups
Personal writeups of HackTheBox machines — documenting techniques, tools, and lessons learned.
⚠️ Writeups are published only for retired machines, in compliance with HackTheBox rules.

📊 Progress
  

📋 Starting Point
Tier 1
Machine
OS
Difficulty
Techniques
Writeup
Pennyworth
Linux
Easy
Default Credentials, Jenkins RCE, Groovy Reverse Shell
📄 Read
Archetype
Windows
Easy
SMB Enumeration, MSSQL xp_cmdshell, PowerShell Reverse Shell, PrivEsc
📄 Read
Oopsie
Linux
Easy
Cookie Manipulation, File Upload, PHP Shell, SUID PATH Hijacking
📄 Read
Tier 2
Machine
OS
Difficulty
Techniques
Writeup
Bike
Linux
Very Easy
SSTI, Handlebars, Burp Suite, RCE
📄 Read
Ignition
Linux
Very Easy
Virtual Host, Gobuster, Default Credentials (Magento)
📄 Read
Vaccine
Linux
Very Easy
FTP Anonymous, Hash Cracking, SQL Injection, vi PrivEsc
📄 Read
Unified
Linux
Very Easy
Log4Shell CVE-2021-44228, JNDI Injection, MongoDB, SSH
📄 Read
Included
Linux
Easy
LFI, TFTP Upload, RCE Chain, LXD PrivEsc
📄 Read

🧠 Techniques Covered
Category
Techniques
Reconnaissance
Nmap TCP/UDP, Gobuster, SMB Enumeration
Web Attacks
LFI, SSTI, SQL Injection, Cookie Manipulation, File Upload
Exploitation
Log4Shell, xp_cmdshell, Default Credentials, Reverse Shells
Post-Exploitation
Shell stabilization, credential hunting, history files
Privilege Escalation
SUID PATH Hijacking, LXD containers, sudo vi, PowerShell history
Tools
Burp Suite, sqlmap, Impacket, Netcat, John the Ripper, TFTP

📁 Repository Structure
htb-writeups/
├── README.md
└── StartingPoint/
    ├── Tier1/
    │   ├── pennyworth.md
    │   ├── archetype.md
    │   └── oopsie.md
    └── Tier2/
        ├── bike.md
        ├── ignition.md
        ├── vaccine.md
        ├── unified.md
        └── included.md

📝 Writeup Format
Each writeup includes:
Overview — what the machine is about
Vulnerabilities found — what was exploited and why it's a problem
Step-by-step walkthrough — with commands and explanations
Lessons learned — key takeaways for defenders and attackers

Writeups by Olga (oly-cyber) · 2025-2026
