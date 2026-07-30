# soc-day01-nmap-scan-analysis
Nmap service version scan analysis — port enumeration, flag identification, and triage documentation using Kali Linux
## Lab Overview

| Field | Details |
|---|---|
| Attack Type | Nmap Service Version Scan |
| Detection Platform | Manual Analysis — Kali Linux Terminal |
| Log Source | Nmap -sV output saved to library_audit.txt |
| Target | scanme.nmap.org (45.33.32.156) |
| Scan Source | Kali Linux running Nmap 7.98 |
| Outcome | 4 flags identified — outdated SSH, filtered Windows ports, port 31337 open, port 5060 tcpwrapped |

## Findings

### Flag 1 — Port 22, OpenSSH 6.6.1p1
Version from 2014. Outdated SSH with known CVEs. Internet-facing server running ancient software is a patching priority.

### Flag 2 — Ports 135, 139, 445 Filtered
Windows services (MSRPC, NetBIOS, SMB) showing on a Linux host. These are the ports WannaCry ransomware exploited. Filtered means a firewall is blocking probes but something is behind that wall.

### Flag 3 — Port 31337 tcpwrapped
Port 31337 has documented history as the default port for Back Orifice, one of the first RATs ever built. Open port 31337 on any unknown host gets escalated immediately.

### Flag 4 — Port 5060 tcpwrapped
SIP — Session Initiation Protocol — used for VoIP. Unusual on a web server. Possible covert channel.

## Triage Note

**Observed:** Nmap -sV scan on scanme.nmap.org (45.33.32.156). Port 22 open running OpenSSH 6.6.1p1 from 2014. Ports 135, 139, 445 filtered — Windows services on a Linux host. Port 31337 and 5060 open and tcpwrapped.

**Severity:** Medium — target is a public Nmap test server, no breach occurred. Findings documented as scan analysis practice.

**Ruled out:** Confirmed authorized scan. scanme.nmap.org is a legal public practice target maintained by the Nmap project.

**Recommendation:** Flag OpenSSH version for CVE lookup. Treat port 31337 as high-interest RAT indicator on any future unknown host. Ports 135/139/445 filtered on Linux warrants investigation if seen in production.

## Tools Used
- Nmap 7.98
- Kali Linux terminal
- Manual log analysis

- ## MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Active Reconnaissance | T1595 | Nmap used to enumerate open ports and service versions |
