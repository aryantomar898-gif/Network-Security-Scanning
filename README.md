# 🔐 Network Security & Scanning

![Security](https://img.shields.io/badge/Domain-Network%20Security-blue)
![Level](https://img.shields.io/badge/Level-Intermediate-orange)
![Tools](https://img.shields.io/badge/Tools-Nmap%20%7C%20Wireshark%20%7C%20OpenVAS%20%7C%20Nessus-green)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Kali-red)
![License](https://img.shields.io/badge/License-Educational-lightgrey)

A comprehensive, hands-on network security project covering the full lifecycle of ethical hacking and network analysis — from passive reconnaissance and port scanning to vulnerability assessment, packet capture, and firewall configuration. All exercises are performed in an isolated lab environment using industry-standard tools.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Lab Environment Setup](#-lab-environment-setup)
- [Module 1 — Reconnaissance](#-module-1--reconnaissance)
- [Module 2 — Port & Service Scanning](#-module-2--port--service-scanning)
- [Module 3 — Vulnerability Scanning](#-module-3--vulnerability-scanning)
- [Module 4 — Packet Analysis with Wireshark](#-module-4--packet-analysis-with-wireshark)
- [Module 5 — Firewall Basics](#-module-5--firewall-basics)
- [Tools & Technologies](#️-tools--technologies)
- [Project Structure](#-project-structure)
- [Sample Outputs](#-sample-outputs)
- [Security & Ethics](#-security--ethics)
- [References](#-references)
- [Credits](#-credits)

---

## 📌 Project Overview

This project is a structured cybersecurity lab series built to simulate real-world network security assessments in a safe, controlled environment. Each module builds on the previous one, following the standard penetration testing methodology:

```
Reconnaissance → Scanning → Enumeration → Vulnerability Analysis → Reporting
```

By the end of this project, you will be able to:
- Perform passive and active information gathering on target systems
- Conduct comprehensive port and service scans using Nmap
- Identify and classify vulnerabilities using OpenVAS and Nessus
- Capture, filter, and analyze live network traffic in Wireshark
- Understand and configure basic firewall rules using iptables and UFW

---

## 🖥️ Lab Environment Setup

### Recommended Setup

| Component | Details |
|-----------|---------|
| **Host OS** | Windows 10/11 or Ubuntu 22.04+ |
| **Hypervisor** | VirtualBox 7.x or VMware Workstation Pro 17 |
| **Attacker Machine** | Kali Linux 2024.x (64-bit) |
| **Target Machine** | Metasploitable2 |
| **Network Mode** | Host-Only Adapter (isolated lab network) |

### Network Topology

```
┌─────────────────────────────────────────────┐
│              Host-Only Network               │
│              192.168.56.0/24                 │
│                                              │
│   ┌──────────────┐    ┌──────────────────┐   │
│   │  Kali Linux  │    │  Metasploitable2 │   │
│   │ 192.168.56.10│◄──►│  192.168.56.101  │   │
│   │  (Attacker)  │    │    (Target)      │   │
│   └──────────────┘    └──────────────────┘   │
└─────────────────────────────────────────────┘
```

### Initial Setup Steps

```bash
# 1. Verify network connectivity between VMs
ping 192.168.56.101

# 2. Confirm Kali is up to date
sudo apt update && sudo apt upgrade -y

# 3. Install required tools (most pre-installed on Kali)
sudo apt install nmap wireshark hping3 openvas -y

# 4. Initialize OpenVAS database
sudo gvm-setup
sudo gvm-start
```

---

## 🔍 Module 1 — Reconnaissance

Reconnaissance is the first and most critical phase of any security assessment. The goal is to gather as much information as possible about the target without triggering alerts.

### 1.1 Passive Reconnaissance
Passive recon involves collecting publicly available information without directly interacting with the target.

#### Whois Lookup
```bash
whois example.com
# Returns: registrar info, registration dates, name servers, registrant contact
```

#### DNS Enumeration with Nslookup
```bash
nslookup example.com
nslookup -type=MX example.com    # Mail servers
nslookup -type=NS example.com    # Name servers
nslookup -type=TXT example.com   # TXT/SPF records
```

#### Google Dorking (Search Operators)
```
site:example.com filetype:pdf
intitle:"index of" site:example.com
inurl:admin site:example.com
"password" filetype:xls site:example.com
```

#### Shodan Queries
```
hostname:example.com
org:"Target Organization"
port:22 country:IN
product:"Apache httpd" version:"2.4"
```

### 1.2 Active Reconnaissance
Active recon involves direct interaction with the target network.

#### Ping Sweep (Host Discovery)
```bash
# Discover live hosts in a subnet
nmap -sn 192.168.56.0/24

# Using fping for fast sweep
fping -a -g 192.168.56.0/24 2>/dev/null
```

#### Banner Grabbing
```bash
# Grab service banners with Netcat
nc -v 192.168.56.101 21    # FTP
nc -v 192.168.56.101 22    # SSH
nc -v 192.168.56.101 80    # HTTP

# Using Nmap for banner grabbing
nmap -sV --script=banner 192.168.56.101
```

### 📄 Recon Report Template
```
Target     : 192.168.56.101
Date       : YYYY-MM-DD
Tester     : [Your Name]
Method     : Passive + Active

Findings:
  - Open Ports (preliminary) : 21, 22, 80, 3306
  - OS Guess                 : Linux (Ubuntu/Debian)
  - Web Technologies         : Apache 2.2.x, PHP 5.x
  - Notable Services         : FTP (anonymous login possible)
```

---

## 🔎 Module 2 — Port & Service Scanning

After reconnaissance, we perform detailed scanning to enumerate open ports, running services, and the underlying operating system.

### 2.1 TCP Scans

```bash
# SYN Scan (Stealth Scan) — most common, fast, less likely to be logged
sudo nmap -sS 192.168.56.101

# Full Connect Scan — completes TCP handshake (noisier)
nmap -sT 192.168.56.101

# Scan all 65535 ports
sudo nmap -sS -p- 192.168.56.101

# Scan specific ports
nmap -p 21,22,80,443,3306,8080 192.168.56.101
```

### 2.2 UDP Scan

```bash
# UDP Scan (slower, requires root)
sudo nmap -sU 192.168.56.101

# Top 100 UDP ports only (faster)
sudo nmap -sU --top-ports 100 192.168.56.101
```

### 2.3 Service Version Detection

```bash
# Detect service versions
nmap -sV 192.168.56.101

# Aggressive version detection
nmap -sV --version-intensity 9 192.168.56.101
```

**Sample Output:**
```
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1
80/tcp   open  http        Apache httpd 2.2.8
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
```

### 2.4 OS Detection

```bash
# OS fingerprinting
sudo nmap -O 192.168.56.101

# OS + service + scripts combined
sudo nmap -A 192.168.56.101
```

### 2.5 Nmap Scripting Engine (NSE)

```bash
# Run default safe scripts
nmap -sC 192.168.56.101

# Check for anonymous FTP
nmap --script ftp-anon 192.168.56.101

# HTTP enumeration
nmap --script http-enum 192.168.56.101

# Check for vulnerabilities
nmap --script vuln 192.168.56.101
```

### 2.6 Generating a Scan Report

```bash
# Output to all formats (normal, XML, grepable)
sudo nmap -sV -O -oA scan_report_$(date +%F) 192.168.56.101

# Generate HTML report from XML using xsltproc
xsltproc scan_report.xml -o scan_report.html
```

---

## 🛡️ Module 3 — Vulnerability Scanning

Vulnerability scanning automates the detection of known security weaknesses using CVE databases and plugin libraries.

### 3.1 Setting Up OpenVAS (GVM)

```bash
# Start GVM services
sudo gvm-start

# Access web interface
# Navigate to: https://127.0.0.1:9392
# Default credentials: admin / (set during gvm-setup)

# Update NVT feed
sudo greenbone-nvt-sync
sudo greenbone-scapdata-sync
sudo greenbone-certdata-sync
```

### 3.2 Setting Up Nessus Essentials

```bash
# Download Nessus from: https://www.tenable.com/products/nessus/nessus-essentials
# Install on Kali
sudo dpkg -i Nessus-*.deb
sudo systemctl start nessusd

# Access at: https://localhost:8834
# Register for a free Activation Code at tenable.com
```

### 3.3 Scanning Metasploitable2

**Target:** `192.168.56.101`

Steps:
1. Create a new scan target (IP: `192.168.56.101`)
2. Select scan template: **Full and Fast**
3. Start the scan and wait for completion (~15–30 minutes)

### 3.4 Analyzing Vulnerability Reports

Vulnerabilities are classified by CVSS score:

| Severity | CVSS Score | Example |
|----------|-----------|---------|
| 🔴 **Critical** | 9.0 – 10.0 | Remote Code Execution, unauthenticated root access |
| 🟠 **High** | 7.0 – 8.9 | SQL Injection, privilege escalation |
| 🟡 **Medium** | 4.0 – 6.9 | Information disclosure, weak ciphers |
| 🔵 **Low** | 0.1 – 3.9 | Missing headers, verbose error messages |

**Example Finding (Metasploitable2):**
```
CVE-2011-2523
Title    : vsftpd 2.3.4 Backdoor Command Execution
Severity : Critical (CVSS 10.0)
Port     : 21/tcp
Summary  : A backdoor was introduced into vsftpd 2.3.4 which
           allows remote attackers to execute arbitrary code
           by triggering a ":)" smiley in the username field.
Solution : Upgrade vsftpd to version 2.3.5 or later.
```

### 3.5 Documenting Findings

```
=== Vulnerability Scan Summary ===
Target     : 192.168.56.101 (Metasploitable2)
Scanner    : OpenVAS 22.x
Date       : YYYY-MM-DD

Critical   : 5
High       : 12
Medium     : 18
Low        : 9
Info       : 31

Top Critical Findings:
  1. vsftpd 2.3.4 Backdoor (CVE-2011-2523)       — Port 21
  2. Samba ms-dcerpc RCE (CVE-2007-2447)          — Port 445
  3. UnrealIRCd Backdoor (CVE-2010-2075)           — Port 6667
  4. Java RMI Server Insecure Default Config       — Port 1099
  5. Distcc Daemon Command Execution               — Port 3632
```

---

## 📡 Module 4 — Packet Analysis with Wireshark

Wireshark is a network protocol analyzer that allows you to capture and interactively browse network traffic in real time.

### 4.1 Capturing Traffic

```bash
# Start Wireshark from terminal
sudo wireshark &

# Or use tshark (CLI version)
sudo tshark -i eth0 -w capture.pcap
```

In Wireshark GUI:
- Select the correct interface (e.g., `eth0` or `virbr0`)
- Click the blue shark fin to start capture

### 4.2 Capturing HTTP, FTP, DNS Traffic

```bash
# Generate test traffic to capture
curl http://192.168.56.101/          # HTTP
ftp 192.168.56.101                   # FTP (enter user/pass)
nslookup google.com                  # DNS
```

**Wireshark Display Filters:**

```wireshark
# Filter by protocol
http
ftp
dns

# Filter by IP
ip.addr == 192.168.56.101
ip.src == 192.168.56.10

# Filter by port
tcp.port == 21
udp.port == 53

# Combine filters
ip.addr == 192.168.56.101 && ftp
```

### 4.3 Extracting FTP Credentials (Cleartext)

FTP transmits credentials in plaintext — Wireshark can capture them directly.

```wireshark
# Filter for FTP login traffic
ftp && (ftp.request.command == "USER" || ftp.request.command == "PASS")
```

You will see:
```
USER msfadmin
PASS msfadmin
```

> ⚠️ This demonstrates why FTP is insecure. Always use SFTP or FTPS in production.

### 4.4 Analyzing a SYN Flood Attack

#### Step 1: Simulate the SYN Flood using hping3
```bash
# Simulate SYN flood on port 80 of the target
sudo hping3 -S --flood -V -p 80 192.168.56.101

# With spoofed source IP
sudo hping3 -S --flood -V -p 80 --rand-source 192.168.56.101
```

#### Step 2: Capture and Analyze in Wireshark

Filter to observe the flood:
```wireshark
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

What to look for:
- Thousands of SYN packets per second from same (or random) source
- No corresponding SYN-ACK completion (half-open connections)
- Target becomes unresponsive — classic DoS symptom

#### Step 3: Observe IO Graph
- Go to **Statistics → I/O Graph**
- Look for a sharp vertical spike in packet rate

---

## 🧱 Module 5 — Firewall Basics

### 5.1 Understanding iptables

```bash
# View current rules
sudo iptables -L -v -n

# Allow established connections
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow SSH
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Block all other inbound traffic
sudo iptables -A INPUT -j DROP

# Block a specific IP
sudo iptables -A INPUT -s 192.168.56.50 -j DROP

# Block port 23 (Telnet)
sudo iptables -A INPUT -p tcp --dport 23 -j DROP

# Save rules
sudo iptables-save > /etc/iptables/rules.v4
```

### 5.2 UFW (Uncomplicated Firewall)

```bash
# Enable UFW
sudo ufw enable

# Allow/deny services
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw deny 23/tcp

# Check status
sudo ufw status verbose
```

### 5.3 Testing Firewall Rules

```bash
# Test if port is blocked from attacker machine
nmap -p 23 192.168.56.101      # Should show: filtered
nmap -p 22 192.168.56.101      # Should show: open
```

---

## 🛠️ Tools & Technologies

| Tool | Version | Purpose |
|------|---------|---------|
| **Nmap** | 7.94+ | Port scanning, service detection, OS fingerprinting |
| **Wireshark** | 4.x | Packet capture and traffic analysis |
| **hping3** | 3.0.0 | Packet crafting, SYN flood simulation |
| **OpenVAS / GVM** | 22.x | Vulnerability scanning and reporting |
| **Nessus Essentials** | Latest | Commercial-grade vulnerability scanner (free tier) |
| **Metasploitable2** | — | Intentionally vulnerable Linux VM (scan target) |
| **Kali Linux** | 2024.x | Attacker/security testing OS |
| **Shodan** | Web | OSINT and passive recon |
| **iptables / UFW** | — | Linux firewall management |

---

## 📁 Project Structure

```
network-security-scanning/
│
├── 01-reconnaissance/
│   ├── whois_output.txt
│   ├── nslookup_results.txt
│   ├── shodan_queries.md
│   └── recon_report.md
│
├── 02-port-scanning/
│   ├── scan_report.nmap
│   ├── scan_report.xml
│   ├── scan_report.html
│   └── scan_notes.md
│
├── 03-vulnerability-scanning/
│   ├── openvas_report.pdf
│   ├── nessus_report.pdf
│   ├── findings_summary.md
│   └── cvss_analysis.xlsx
│
├── 04-packet-analysis/
│   ├── captures/
│   │   ├── http_traffic.pcap
│   │   ├── ftp_credentials.pcap
│   │   └── syn_flood.pcap
│   └── analysis_notes.md
│
├── 05-firewall/
│   ├── iptables_rules.v4
│   └── firewall_test_results.md
│
├── screenshots/
│   └── *.png
│
└── README.md
```

---

## 📊 Sample Outputs

### Nmap Full Scan — Metasploitable2
```
Host : 192.168.56.101 (Metasploitable2)
State: Up (0.00035s latency)
OS   : Linux 2.6.X

PORT      STATE  SERVICE      VERSION
21/tcp    open   ftp          vsftpd 2.3.4
22/tcp    open   ssh          OpenSSH 4.7p1
23/tcp    open   telnet       Linux telnetd
25/tcp    open   smtp         Postfix smtpd
80/tcp    open   http         Apache 2.2.8
111/tcp   open   rpcbind      2 (RPC #100000)
139/tcp   open   netbios-ssn  Samba 3.X
445/tcp   open   netbios-ssn  Samba 3.X
3306/tcp  open   mysql        MySQL 5.0.51a
5432/tcp  open   postgresql   PostgreSQL 8.3
6667/tcp  open   irc          UnrealIRCd
8180/tcp  open   http         Apache Tomcat 5.5

OS Details: Linux 2.6.9 - 2.6.33
```

---

## 🔒 Security & Ethics

> **⚠️ IMPORTANT DISCLAIMER**

This project is designed **exclusively for educational purposes** within an isolated, self-contained lab environment.

- ✅ **Do** use these techniques on systems you own or have **explicit written authorization** to test.
- ✅ **Do** perform all exercises on the provided Metasploitable2 VM only.
- ❌ **Do not** run any of these tools against production systems, public servers, or networks without legal permission.
- ❌ **Do not** use techniques from this project for any malicious or unauthorized activity.

Unauthorized scanning, exploitation, or packet capture may violate:
- The Information Technology Act, 2000 — India
- The Computer Fraud and Abuse Act (CFAA) — USA
- The Computer Misuse Act — UK
- Various other national and international cybersecurity laws

---

## 📚 References

- [Nmap Official Documentation](https://nmap.org/docs.html)
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html/)
- [OpenVAS / GVM Documentation](https://greenbone.github.io/docs/)
- [Tenable Nessus Essentials](https://www.tenable.com/products/nessus/nessus-essentials)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [CVE Database](https://cve.mitre.org/)
- [CVSS v3.1 Scoring](https://www.first.org/cvss/)

---

## 🌐 Credits

Project curriculum designed and maintained by **ApexPlanet Software Pvt. Ltd.**

🌍 Website: [www.apexplanet.in](https://www.apexplanet.in)

---

*Last updated: March 2026*
