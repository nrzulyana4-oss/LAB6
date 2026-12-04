# Lab 6 – Scanning

**Vulnerability Analysis – Individual Practical Report**

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-004880?style=flat&logo=&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat&logo=metasploit&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
![Nessus](https://img.shields.io/badge/Nessus-00A98F?style=flat&logo=tenable&logoColor=white)
![Python](https://img.shields.io/badge/Python%203-3776AB?style=flat&logo=python&logoColor=white)

| | |
|---|---|
| **Student Name** | Siti Nurzulyana binti Yusree |
| **Student ID** | 52215125509 |
| **Course** | IKB21004 / IKB21403 – Vulnerability Analysis |
| **Lab** | Lab 6 – Scanning |
| **Tools Used** | Kali Linux, Nmap, Metasploit Framework, Python HTTP Server, Wireshark, Nessus Essentials |

## Overview

This repository documents **Lab 6 (Scanning)** for Vulnerability Analysis. The lab is split into three parts that move from basic port scanning to packet and vulnerability analysis:

- **Lab A – Nmap Port Scanning** — build a local web server and scan it with Nmap using several scan types and options.
- **Lab B – Metasploit Port Scanning** — scan the same server with Metasploit and compare the result against Nmap.
- **Lab C – File Analysis & Scanning Result** — analyse two packet captures, interpret an Nmap output, fingerprint operating systems from TTL values, and review a Nessus scan for the Ghostcat vulnerability.

## Summary of Results

| Part | What was done | Key result |
|------|---------------|------------|
| **Lab A** | Nmap scan of the local HTTP server (`-sV`, `-v`, `-sT`, `-A`) | Port **8000/tcp open** — identified as `SimpleHTTPServer 0.6 (Python 3.13.12)` |
| **Lab B** | Metasploit port scan of the same host | Port **8000/tcp OPEN** — **matches** the Nmap result |
| **Lab C · Q1** | Decode hidden data in `packet1.pcap` | Flag: `SUCTF2023{ai_is_cool}` |
| **Lab C · Q2** | Follow FTP → URL → cipher in `packet2.pcap` | Flag: `SUCTF2023{EXMACHINAAVA}` |
| **Lab C · Q3** | Interpret a 5-port Nmap output | Highest risk: **SMB / 445** (EternalBlue on Windows 7 SP1) |
| **Lab C · Q4** | OS fingerprinting via TTL | TTL **64 → Linux**, **255 → network device**, **128 → Windows** |
| **Lab C · Q5** | Nessus "Ghostcat" finding | Port **8009/AJP13**, **CVSS 9.8**, **CVE-2020-1938** |

## Repository Structure

```
LAB6/
├── README.md
└── images/      # all screenshots used as evidence (laba-*, labb-*, labc-*)
```

## Table of Contents

- [Overview](#overview)
- [Summary of Results](#summary-of-results)
- [Repository Structure](#repository-structure)
- [Lab A — Nmap Port Scanning](#lab-a-nmap-port-scanning)
- [Lab B — Metasploit Port Scanning](#lab-b-metasploit-port-scanning)
- [Lab C — File Analysis & Scanning Result](#lab-c-file-analysis--scanning-result)
  - [Question 1 — packet1.pcap flag](#question-1-analyse-packet1pcap-and-find-the-flag)
  - [Question 2 — packet2.pcap flag](#question-2-analyse-packet2pcap-and-find-the-flag)
  - [Question 3 — Interpret the Nmap output](#question-3-interpret-the-nmap-output)
  - [Question 4 — OS fingerprinting (TTL)](#question-4-identify-the-os-using-ttl)
  - [Question 5 — Nessus (Ghostcat)](#question-5-analyse-the-nessus-file-ghostcat)
- [References](#references)

---

## Lab A: Nmap Port Scanning

### Introduction

This practical is about using Nmap to check an open port and find out what service is running behind it. I set up a simple local web server in Kali Linux using Python, then scanned it with Nmap from a second terminal. The main target was my own machine (localhost, 127.0.0.1), so most of the activity stayed inside my own lab environment. I tried several different Nmap options to see how the output changes, scanned different port ranges, and finished by scanning an external practice host to compare the results.

### Objectives

- Set up a simple HTTP server on TCP port 8000.
- Use Nmap to check whether port 8000 is open.
- Try different Nmap scan options (`-sV`, `-v`, `-sT`, `-A`) and compare the output.
- Scan different port ranges and an external host to see how the results change.

### Tools and Environment

- Kali Linux 2026.1 running in Oracle VirtualBox.
- Nmap 7.98 for port and service scanning.
- Python 3 built-in HTTP server providing the test service on TCP port 8000.

---

### Procedure

#### Step 1: Update the package list

I opened the Kali terminal and ran `sudo apt update` to refresh the system's package information before starting. The output showed the repositories being read and reported that 2138 packages could be upgraded.

```bash
sudo apt update
```

![Updating the package information with sudo apt update](images/laba-01-apt-update.png)

#### Step 2: Create the working folders

I created a folder called `lab` and moved into it, then created a subfolder called `http-server` and moved into that. The prompt updated to `~/lab/http-server` to confirm the location. (The “File exists” message simply means the folders were already created in an earlier session, which is not an error.)

```bash
mkdir lab
cd lab
mkdir http-server
cd http-server
```

![Creating the lab and http-server folders](images/laba-02-mkdir.png)

#### Step 3: Create and check the test page

Inside the `http-server` folder I created an `index.html` file with the heading “Welcome to the Nmap Lab” using the `echo` command, then used `cat index.html` to confirm the content had been saved correctly.

```bash
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
cat index.html
```

![Creating index.html and checking its contents with cat](images/laba-03-index-html.png)

#### Step 4: Start the Python HTTP server

I started the server from the `http-server` folder. The terminal showed “Serving HTTP on 0.0.0.0 port 8000”, which means the test service was now running and ready to be scanned. This terminal was left running while I scanned from a second terminal.

```bash
python3 -m http.server 8000
```

![Starting the Python HTTP server on port 8000](images/laba-04-http-server.png)

#### Step 5: Basic Nmap port scan

From a second terminal I ran a basic scan against the port. Nmap reported port 8000/tcp as open and labelled the service as `http-alt`.

```bash
nmap -p 8000 localhost
```

![Basic Nmap scan showing TCP port 8000 as open](images/laba-05-basic-scan.png)

> **What is the output?**
> Port 8000/tcp is shown as **open**, and Nmap labels the service as `http-alt`. This label is only Nmap's guess taken from its services file (port 8000 is commonly used as an alternative HTTP port); it is not a confirmed check of the actual software running there.

#### Step 6: Service and version detection (-sV)

The `-sV` option asks Nmap to probe the service and identify its version. Instead of just the `http-alt` label, Nmap reported the service as `http` running **SimpleHTTPServer 0.6 (Python 3.13.12)**, which matches the Python server I had started.

```bash
nmap -sV -p 8000 localhost
```

![Service/version detection identifying the Python HTTP server](images/laba-06-version-sV.png)

#### Step 7: Verbose scan (-v)

The `-v` option runs the same scan but prints more detail while it works. The verbose output showed the stages of the scan, including “Initiating SYN Stealth Scan” and “Discovered open port 8000/tcp”, before giving the same final result of port 8000 open.

```bash
nmap -v -p 8000 localhost
```

![Verbose scan output showing the scan stages](images/laba-07-verbose-v.png)

#### Step 8: TCP connect scan (-sT)

The `-sT` option performs a full TCP connect scan, meaning it completes the normal three-way handshake instead of using half-open raw packets. The result again showed port 8000 open with the `http-alt` label, confirming the earlier scans.

```bash
nmap -sT -p 8000 localhost
```

![TCP connect scan confirming port 8000 is open](images/laba-08-connect-sT.png)

> **Is there any difference in the output?**
> Yes, but mostly in the level of detail and the method, not in the final answer. The basic scan only gives the port state plus a service label (`http-alt`). Adding `-sV` adds real service and version detection (SimpleHTTPServer 0.6, Python 3.13.12). The `-v` option does not change the result but shows the scan steps as they happen. The `-sT` option changes the scanning technique (a full TCP connect instead of the default SYN scan) but still returns the same open result. So every method agreed that port 8000 was open — the options just change how much information is shown and how the scan is performed.

#### Step 9: Scan different port ranges

To see how the chosen range affects the result, I scanned ports 1–100 and 1–1000 on localhost. Both scans reported all of the scanned ports as closed and did **not** show port 8000, because 8000 is outside both ranges. This shows that Nmap only checks the ports you tell it to, so the range has to actually include the port you are looking for.

```bash
nmap -p 1-100 localhost
nmap -p 1-1000 localhost
```

![Scanning ports 1-100 and 1-1000 on localhost](images/laba-09-port-ranges.png)

#### Step 10: Scan another host (Question 12)

I then scanned a different host to compare, using `scanme.nmap.org`, which is a server Nmap provides specifically for legal scanning practice. The 1–100 scan found ports 21 (ftp), 22 (ssh) and 80 (http) open. The wider 1–1000 scan found the same three open ports, with most of the remaining ports reported as filtered (no response), which usually means a firewall is dropping the packets.

```bash
nmap -p 1-100 scanme.nmap.org
nmap -p 1-1000 scanme.nmap.org
```

![Scanning scanme.nmap.org across the 1-100 and 1-1000 port ranges](images/laba-10-scanme.png)

> **Question 12 – scan one other site (first 100 ports, then 1–1000):**
> On `scanme.nmap.org`, the 1–100 scan found ports 21/ftp, 22/ssh and 80/http open. The 1–1000 scan returned the same three open ports (they all sit below 100), with the rest filtered. Because the open ports here all fall within the first 100, the wider range did not reveal anything new in this case — but it still confirms that the chosen port range decides how much of the host is actually checked.

#### Step 11: Extra feature – aggressive scan (-A)

Following the task's suggestion to look at `nmap --help` and try other features, I ran an aggressive scan with `-A`, which combines OS detection, version detection, script scanning and traceroute. For port 8000 it confirmed SimpleHTTPServer 0.6 (Python 3.13.12), added HTTP script results such as the server header, and estimated the operating system as Linux (kernel 5.x–6.x). This shows how a single option can return much more detail than a basic port scan.

```bash
nmap -A -p 8000 localhost
```

![Aggressive scan (-A) returning version, HTTP script and OS details](images/laba-11-aggressive-A.png)

---

### Findings and Analysis

Across all of the scans, TCP port 8000 was consistently reported as open while the Python HTTP server was running. The basic scan only labelled it `http-alt`, but the service/version scan identified it properly as SimpleHTTPServer 0.6 (Python 3.13.12), and the aggressive scan added OS and HTTP details on top of that. The verbose SYN scan and the TCP connect scan both agreed that the port was open, which shows the result is reliable regardless of the technique used. Scanning the 1–100 and 1–1000 ranges on localhost returned nothing for the server because 8000 sits outside those ranges — a clear reminder that the port range must include the target port. The external scan of `scanme.nmap.org` behaved like a normal internet-facing host, exposing FTP (21), SSH (22) and HTTP (80) while filtering the rest.

### Conclusion

This practical showed how Nmap can be used to find open ports and identify the services behind them. I set up a local HTTP server on port 8000, confirmed that it was open, and saw how different options change the output: `-sV` adds version detail, `-v` shows the scanning process, `-sT` changes the scan method, and `-A` gives the most complete picture. I also learned that the chosen port range directly affects what Nmap reports, and I compared a local target with the official `scanme.nmap.org` practice host. Overall, this gave me a clearer understanding of the scanning stage of a vulnerability assessment and how to read Nmap's output responsibly.


---

## Lab B: Metasploit Port Scanning

### Introduction

This part of the practical uses the Metasploit Framework to perform a port scan, and then compares the result with the Nmap scan from Lab A. The target is the same local web server that was set up in Lab A (the Python HTTP server listening on TCP port 8000), so the two tools can be compared directly on the same host and port. The aim is to see whether Metasploit reports the same open port that Nmap did.

### Objectives

- Use the Metasploit Framework to scan for an open port.
- Run the SYN port scanner module against the local HTTP server on port 8000.
- Confirm the open port using the TCP connect scanner.
- Compare the Metasploit result with the Nmap result from Lab A.

### Tools and Environment

- Kali Linux 2026.1 running in Oracle VirtualBox.
- Metasploit Framework 6.4 (run with `sudo` for raw-packet scanning).
- Python 3 HTTP server providing the test service on TCP port 8000 (from Lab A).

---

### Procedure

#### Step 1: Keep the HTTP server running

Before scanning, I made sure the Python HTTP server from Lab A was still running on port 8000, since this is the service Metasploit will look for. The terminal showed “Serving HTTP on 0.0.0.0 port 8000”, which means port 8000 was open and listening.

```bash
cd ~/lab/http-server
python3 -m http.server 8000
```

![The Python HTTP server from Lab A still running on port 8000](images/labb-01-server-8000.png)

#### Step 2: Open the Metasploit console

I opened Metasploit with `sudo` so that it has the privileges needed for raw-packet (SYN) scanning. After a short load it showed the Metasploit banner and the `msf >` prompt, ready to accept commands.

```bash
sudo msfconsole
```

![Starting the Metasploit Framework console with sudo](images/labb-02-msfconsole.png)

#### Step 3: Search for the port scanner modules

I searched for the available port scanning modules. Metasploit listed several auxiliary scanners, including `auxiliary/scanner/portscan/syn` (the TCP SYN Port Scanner) and `auxiliary/scanner/portscan/tcp` (the TCP Port Scanner).

```
search portscan
```

![Searching for the portscan modules in Metasploit](images/labb-03-search-portscan.png)

#### Step 4: Run the SYN port scanner

Following the lab steps, I first selected the SYN scanner and set the options to match the Nmap target from Lab A — the local machine (`10.0.2.15`) on port 8000, with 20 threads.

```
use auxiliary/scanner/portscan/syn
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
run
```

The module ran and reported “Scanned 1 of 1 hosts (100% complete)”, but it did **not** list port 8000 as open. This is because a raw SYN scan against the scanner's own machine does not work reliably — the reply is handled internally by the operating system (loopback) and is not captured on the network interface, so the open port is missed even though the service is running.

![The SYN scanner completes but does not detect the open port on the local host](images/labb-04-syn-scan.png)

#### Step 5: Confirm with the TCP connect scanner

To get a reliable result on the local host, I switched to the TCP connect scanner, which opens a normal TCP connection instead of sending raw packets. I kept the same target, port and thread settings.

```
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
run
```

This time the scanner reported `10.0.2.15:8000 - TCP OPEN`, confirming that port 8000 was open on the host.

![The TCP connect scanner confirming 10.0.2.15:8000 is open](images/labb-05-tcp-open.png)

---

### Result and Comparison with Nmap

> **What is the result? Is it the same as the result in Nmap?**
> The result is that **TCP port 8000 is open** on the host (`10.0.2.15:8000 - TCP OPEN`). This is the **same result** as Nmap in Lab A, where `nmap -p 8000 localhost` also reported port 8000 as open on the same machine. So both tools agree that port 8000 is open. The small differences are in presentation: Nmap also attaches a service label (`http-alt`) and a version (SimpleHTTPServer 0.6) when asked, while the Metasploit scanner simply reports the port as open. There was also a practical difference during the scan — the SYN scanner did not detect the port on the local host (because raw SYN scanning a machine's own IP is unreliable), so the TCP connect scanner was used to confirm the open port. The final finding, an open port 8000, matches Nmap.

### Conclusion

In this part I used the Metasploit Framework to port scan the same HTTP server that was tested with Nmap in Lab A. The SYN scanner completed but could not detect the port on the local host, so I used the TCP connect scanner, which confirmed that port 8000 was open. This matches the Nmap result, showing that different tools can be used to reach the same conclusion during the scanning stage of a vulnerability assessment. The exercise also showed a useful practical lesson: the SYN scanner needs root privileges and does not work reliably against the scanner's own machine, where a TCP connect scan is the better choice.


---

## Lab C: File Analysis & Scanning Result

### Introduction

This report covers the File Analysis and Scanning task for Vulnerability Analysis. The task asked me to go through two packet capture files, read an Nmap scan result, work out the operating system behind a few TTL values, and review a Nessus scan that flagged the Ghostcat vulnerability. Everything below is based on the files we were given in the lab, which I opened and checked myself using Wireshark and Nessus Essentials.

### Tools and Files Used

- **Wireshark** – to open the packet captures and follow the TCP/ICMP streams
- **Nessus Essentials** – to import and read the supplied scan export
- An online Base64 decoder – to decode the hidden string in Packet 1
- Files used: `packet1.pcap`, `packet2.pcap`, `Network_Scan.nessus`

---

### Question 1: Analyse packet1.pcap and Find the Flag

I opened `packet1.pcap` in Wireshark. The capture is made up of ICMP traffic, mostly Echo Request and Echo Reply packets, going between 172.24.20.31 and 171.64.20.62. At first glance it just looks like a normal series of pings.

![ICMP Echo Request/Reply traffic in packet1.pcap](images/labc-01-icmp-traffic.png)

The ping packets are all the same length, so I filtered by frame length to spot anything that didn't fit. Using `frame.len == 70` pulled out a single Echo Reply (frame 37). Looking at the bytes pane of that packet, the payload was not random padding – it contained a readable string: `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`. The trailing characters and the overall look pointed to Base64.

![The odd-length packet (frame 37) with the Base64 string visible in the payload](images/labc-02-base64-packet.png)

I copied the string into a Base64 decoder and it came back as a clean CTF-style flag, which confirms the data was hidden inside the ICMP payload rather than shown directly in the packet list.

![Decoding the Base64 payload reveals the flag](images/labc-03-base64-decode.png)

> **Answer:** `SUCTF2023{ai_is_cool}`

---

### Question 2: Analyse packet2.pcap and Find the Flag

`packet2.pcap` is a TCP capture between the same two hosts, and it contains an FTP session. Following the first TCP stream shows a short back-and-forth message: “Hello / How are you? / Are you a robot?”, which is the hint for the rest of the capture.

![Following the first TCP stream shows the opening messages](images/labc-04-tcp-stream.png)

The FTP control channel then shows the client logging in with the anonymous account (`USER anonymous`, `PASS`, `230 Login OK`), checking the system type, and finally requesting a file named `global_thermonuclear_war.gamerules.txt`.

![FTP control channel – anonymous login and the requested file](images/labc-05-ftp-login.png)

To see what was actually transferred, I followed the FTP-DATA stream opened by the passive-mode RETR command. Instead of a normal text file, the data was a single shortened URL: `https://tinyurl.com/yr5zprz4`.

![The FTP data transfer (PASV / RETR) carrying the file content](images/labc-06-ftp-data.png)

![Following the data stream shows the hidden URL](images/labc-07-tinyurl.png)

The link opens a Google document titled “Club Tux”, which only contains a row of box, circle and cross symbols. These are not standard pigpen symbols – the noughts and crosses give it away as a **tic-tac-toe cipher** (also called the noughts-and-crosses cipher). I entered the symbols into an online tic-tac-toe cipher decoder (dcode.fr) by clicking each symbol in order, which mapped them back to their letters and returned the decoded text `EXMACHINAAVA` (a reference to the AI film *Ex Machina* and its character Ava, matching the “ai” theme from Packet 1).

![The linked Club Tux document with the tic-tac-toe cipher symbols](images/labc-08-club-tux-doc.png)

![Decoding the symbols with the tic-tac-toe cipher decoder returns EXMACHINAAVA](images/labc-09-tictactoe-decode.png)

> **Answer:** `SUCTF2023{EXMACHINAAVA}`

---

### Question 3: Interpret the Nmap Output

The scan shows five open TCP ports. An open port means a service is accepting connections, which gives an attacker a possible way in. The version numbers are useful because they point to software that may be old or already known to be vulnerable.

| Port / Service | What an attacker may try | Likely concern |
|---|---|---|
| **21/tcp – FTP (vsftpd 2.3.4)** | Log in with the anonymous account, guess credentials, or pull/push files if permissions allow. | vsftpd 2.3.4 is the version tied to the backdoored build (CVE-2011-2523). Anonymous access can leak files. |
| **22/tcp – SSH (OpenSSH 5.3p1)** | Brute-force weak passwords or try known weaknesses in an old SSH build. | An outdated release that may miss fixes and allow user enumeration or weak-cipher negotiation. |
| **80/tcp – HTTP (Apache 2.2.8)** | Enumerate directories and apps, then run web attacks against whatever is hosted. | Apache 2.2.8 (2008) is very old and has several public CVEs if it was never patched. |
| **139/tcp – NetBIOS session** | Enumerate host, shares and usernames over legacy Windows networking. | Information disclosure and weak share permissions can expose files or accounts. |
| **445/tcp – SMB (Windows 7 SP1)** | List shares and users, test authentication, and check for SMB exploits. | Windows 7 SP1 is end-of-support and the likely home of SMBv1 bugs such as EternalBlue (MS17-010 / CVE-2017-0144). |

**Likely vulnerabilities based on the versions.** vsftpd 2.3.4 is the exact version linked to the backdoored release (CVE-2011-2523), so the build should be verified. OpenSSH 5.3p1 and Apache 2.2.8 are both old enough that they likely miss several security fixes. The Windows 7 SP1 host exposing SMB on 139/445 is the biggest concern, since that platform is end-of-support and is the usual target for the SMBv1 EternalBlue family (MS17-010).

**Highest risk and why.** I would rate 445/tcp (SMB on Windows 7 SP1) as the highest risk. SMBv1 on an unpatched, end-of-support Windows 7 machine is exactly what EternalBlue targets, and that gives unauthenticated remote code execution with SYSTEM level access. Port 21 is a close second because of the vsftpd 2.3.4 backdoor history, but SMB wins because the likely exploit needs no credentials and lands with the highest privilege.

**Possible attack path.** A realistic path would start by enumerating the SMB and FTP services to collect share names, usernames and any readable files. From there an attacker could run the EternalBlue exploit against port 445 to get a SYSTEM shell, or fall back to the vsftpd 2.3.4 backdoor on port 21 for a root shell. Once on the box, the outdated Apache and SSH services could be used for persistence or to pivot further into the network. This is a possible path from the exposed services, not proof the host was actually compromised.

**Recommended remediation.**

- Replace or upgrade the end-of-support software, especially Windows 7 and Apache 2.2.8.
- Disable SMBv1, restrict SMB to trusted segments, and apply all outstanding patches (MS17-010).
- Confirm the installed vsftpd build, remove any backdoored version, and turn off anonymous FTP unless it is genuinely needed.
- Lock down SSH: key-based login, disable weak algorithms, and limit access to trusted IPs.
- Put a firewall in front of the host to allow only required ports, then re-scan after fixing.

---

### Question 4: Identify the OS using TTL

TTL (Time To Live) is an 8-bit field in the IP header that is set by the sending host and then reduced by one at every router (hop) the packet passes through. Its real purpose is to stop packets from looping around a network forever – once the TTL reaches zero the packet is dropped. For analysis, though, it is also a useful clue, because each operating system starts its packets from a well-known default value. By looking at the TTL in a captured packet and rounding up to the nearest common default, we can make a reasonable first guess at what kind of system sent it.

| Operating system / device | Common initial TTL |
|---|---|
| Linux / Unix-like (also macOS, many embedded devices) | 64 |
| Windows family | 128 |
| Network devices (Cisco routers / switches) | 255 |

#### Image 1 – TTL 64

![ping -c5 localhost returning ttl=64 on every reply](images/labc-10-ttl-64.png)

> **Answer:** This capture is the output of `ping -c5 localhost`, and every reply shows `ttl=64`. Because the traffic is sent to the loopback address (::1) and never actually leaves the machine, it does not pass through any router, so the value has not been decremented – 64 is the host's true starting TTL. An initial TTL of 64 is the standard default for Linux and other Unix-like systems (and also macOS and many embedded/IoT devices). Based on this, the host is most likely running **Linux / Unix**.

#### Image 2 – TTL 255

![Wireshark IPv4 header showing Time to live: 255](images/labc-11-ttl-255.png)

> **Answer:** This packet is opened in Wireshark with the IPv4 header field “Time to live: 255” highlighted. The capture is labelled “CLIENT FastEthernet0/0 to SW12”, which already hints that the traffic is passing through switch and router interfaces. A starting TTL of 255 is the maximum possible value and is the typical default for network infrastructure devices such as Cisco routers and switches. This indicates the packet most likely came from a **network device** rather than a normal desktop or server OS.

#### Image 3 – TTL 128

![ping to 192.168.122.239 returning ttl=128 on every reply](images/labc-12-ttl-128.png)

> **Answer:** This capture is a ping to 192.168.122.239, and all five replies come back with `ttl=128`. An initial TTL of 128 is the well-known default for the Windows family of operating systems. Even if the packets had crossed a few router hops on the way (which would lower the value slightly), a reading at or just below 128 still rounds up to 128, so this host is most likely running **Windows**.

**Overall analysis.** Taken together, the three TTL values of 64, 255 and 128 map cleanly to a Linux/Unix host, a network device, and a Windows host. TTL fingerprinting is handy because it needs nothing more than a single captured packet, but it has clear limitations. The value drops by one at each hop, so a TTL seen partway across a network is usually a little lower than the original default and has to be rounded up to the nearest common value. TTL can also be changed manually in a system's configuration, so an administrator could deliberately set an unusual number to disguise the host. For these reasons, TTL should be treated as a quick first indication of the operating system rather than firm proof, and ideally confirmed with stronger techniques such as active OS fingerprinting (for example `nmap -O`) or service banner grabbing.

---

### Question 5: Analyse the Nessus File (Ghostcat)

I imported the supplied `Network_Scan.nessus` export into Nessus Essentials and opened the results. The scan ran against the host 192.168.232.139 and returned a mix of findings across different severities.

![The imported scan listed under My Scans in Nessus Essentials](images/labc-13-nessus-folder.png)

![Host 192.168.232.139 with its vulnerability severity breakdown](images/labc-14-nessus-host.png)

I focused on the high-severity finding named “Apache Tomcat AJP Connector Request Injection (Ghostcat)”, which is Nessus plugin ID 134862. The description explains it as a file read/inclusion flaw in the AJP connector that a remote, unauthenticated attacker can use to read application files, and potentially reach remote code execution where file uploads are allowed.

![The Ghostcat finding detail (plugin ID 134862)](images/labc-15-ghostcat-plugin.png)

The plugin output confirms the affected service is AJP13 running on port 8009/TCP on the target host. The risk information panel lists a CVSS v3.0 base score of 9.8 and a CVSS v2.0 base score of 7.5.

![Plugin output showing port 8009/tcp (ajp13) and the CVSS scoring](images/labc-16-plugin-output.png)

The vulnerability information also marks Exploit Available and Exploited by Nessus as true, and the reference section lists the CVE identifiers for the finding.

![Vulnerability information – exploit availability flags](images/labc-17-vuln-info.png)

![CVE references listed for the finding](images/labc-18-cve-refs.png)

#### Answers

1. **Affected port number:** 8009 (the AJP connector port).
2. **Affected protocol:** TCP – the service is AJP13 (Apache JServ Protocol).
3. **CVSS score:** CVSS v3.0 base score 9.8 (High). Nessus also shows a CVSS v2.0 base score of 7.5.
4. **Exploit available:** Yes. Nessus marks both “Exploit Available” and “Exploited by Nessus” as true, and public exploit code (including a Metasploit module) exists for Ghostcat. This means a working exploit is out there, not that this host was actually breached.
5. **CVE:** CVE-2020-1938 is the main CVE for Ghostcat. The export also references CVE-2020-1745.

The recommended fix is to restrict access to the AJP connector, require authorisation on it, and upgrade Tomcat to a patched release (7.0.100, 8.5.51, 9.0.31 or later).

---

### Conclusion

Working through this task gave me a clearer idea of how packet captures and vulnerability scans fit together. In Wireshark I was able to pull a hidden Base64 flag out of ICMP traffic in Packet 1, and trace an FTP session down to a linked document and a cipher in Packet 2. Reading the Nmap result made me think about open ports and software versions as real entry points rather than just a list, and the TTL activity showed how even a small header field can hint at the operating system. Finally, importing the Nessus file and digging into the Ghostcat finding showed how a scanner reports a serious issue, with the port, CVSS score and CVE all in one place. Overall it was good practice in turning raw scan data into findings I can actually explain.


---

## References

1. Nmap – Free network scanner. <https://nmap.org>
2. Nmap – `scanme.nmap.org`, the official host provided for legal scan practice. <http://scanme.nmap.org>
3. Metasploit Framework documentation (Rapid7). <https://docs.metasploit.com>
4. Wireshark – Network protocol analyzer. <https://www.wireshark.org>
5. Tenable Nessus Essentials. <https://www.tenable.com/products/nessus>
6. dCode – Tic-Tac-Toe (noughts-and-crosses) cipher decoder. <https://www.dcode.fr/tic-tac-toe-cipher>
7. CVE-2020-1938 – Apache Tomcat AJP Connector "Ghostcat". <https://nvd.nist.gov/vuln/detail/CVE-2020-1938>
8. CVE-2020-1745 – AJP connector file read / inclusion. <https://nvd.nist.gov/vuln/detail/CVE-2020-1745>
9. CVE-2011-2523 – vsftpd 2.3.4 backdoor. <https://nvd.nist.gov/vuln/detail/CVE-2011-2523>
10. CVE-2017-0144 – Windows SMBv1 "EternalBlue" (MS17-010). <https://nvd.nist.gov/vuln/detail/CVE-2017-0144>
