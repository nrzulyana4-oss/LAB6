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
| **Lab** | Lab 6 – Scanning (Individual) |
| **Tools Used** | Kali Linux, Nmap, Metasploit Framework, Python HTTP Server, Wireshark, Nessus Essentials, dCode |

> **Scope and authorisation.** Active scanning in Labs A and B was limited to my own Kali Linux machine (`localhost` / `10.0.2.15`) and `scanme.nmap.org` (`45.33.32.156`), a host that the Nmap Project provides specifically for legal scanning practice. Lab C was carried out offline using the files supplied for the lab: `packet1.pcap`, `packet2.pcap` and `Network_Scan.nessus`. No other systems were scanned.

## Table of Contents

1. [Introduction and Environment](#1-introduction-and-environment)
2. [Lab A – Nmap Port Scanning](#2-lab-a--nmap-port-scanning)
   - [2.1 Preparing Kali Linux](#21-preparing-kali-linux)
   - [2.2 Setting up a local web server](#22-setting-up-a-local-web-server)
   - [2.3 Scanning port 8000 with different options](#23-scanning-port-8000-with-different-options)
   - [2.4 Scanning different port ranges on localhost](#24-scanning-different-port-ranges-on-localhost)
   - [2.5 Scanning an external target (scanme.nmap.org)](#25-scanning-an-external-target-scanmenmaporg)
   - [2.6 Exploring Nmap's features (-A)](#26-exploring-nmaps-features--a)
3. [Lab B – Metasploit Port Scanning](#3-lab-b--metasploit-port-scanning)
4. [Lab C – File Analysis and Vulnerability Assessment](#4-lab-c--file-analysis-and-vulnerability-assessment)
   - [Question 1 – packet1.pcap](#question-1--packet1pcap)
   - [Question 2 – packet2.pcap](#question-2--packet2pcap)
   - [Question 3 – Interpret the Nmap output](#question-3--interpret-the-nmap-output)
   - [Question 4 – OS fingerprinting (TTL)](#question-4--os-fingerprinting-ttl)
   - [Question 5 – Nessus and Ghostcat](#question-5--nessus-and-ghostcat)
5. [Summary of Findings](#5-summary-of-findings)
6. [General Conclusion](#6-general-conclusion)
7. [Limitations](#7-limitations)
8. [References](#8-references)

---

## 1. Introduction and Environment

Scanning is the phase of a vulnerability assessment where information about a target is collected directly: which hosts respond, which ports are open, and which services and versions run behind those ports. This lab covered that phase from three angles:

- **Lab A** used Nmap with several scan options against a local web server and an authorised external host.
- **Lab B** used the Metasploit Framework's port scanner against the same local service so that its result could be compared with Nmap.
- **Lab C** analysed files produced by captures and scans: two packet captures and a Nessus scan export.

| Item | Value |
|---|---|
| Operating system | Kali Linux 2026.1 (Oracle VirtualBox) |
| Tools | Nmap 7.98, Metasploit Framework 6.4, Wireshark, Nessus Essentials, dCode, an online Base64 decoder |
| Local test service | Python `http.server` on TCP port `8000` |
| Local host IP | `10.0.2.15` (`localhost` / `127.0.0.1`) |
| Authorised external target | `scanme.nmap.org` (`45.33.32.156`) |
| Lab files | `packet1.pcap`, `packet2.pcap`, `Network_Scan.nessus` |

---

## 2. Lab A – Nmap Port Scanning

### 2.1 Preparing Kali Linux

**Goal:** make sure the system's package information is current before starting.

```bash
sudo apt update
```

![apt update](images/laba-01-apt-update.png)

*Figure A1 – `sudo apt update` refreshing the package index. The output fetched about 77.7 MB of package information and reported that 2138 packages could be upgraded.*

**Explanation:** The update completed without errors, which confirms the machine had a working network connection and an up-to-date package index. Upgrading the packages was not required for this lab, so only the index was refreshed.

### 2.2 Setting up a local web server

**Goal:** run a simple service on my own machine that can be scanned safely.

```bash
mkdir lab
cd lab
mkdir http-server
cd http-server
```

![Creating the working directory](images/laba-02-mkdir.png)

*Figure A2 – Creating and entering the `lab/http-server` directory. The prompt updates to `~/lab/http-server`.*

**Explanation:** The `mkdir` commands returned "File exists" because the folders had been created in an earlier session. This has no effect on the lab; the important part is that the working directory is now `~/lab/http-server`.

```bash
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
cat index.html
```

![Creating and checking index.html](images/laba-03-index-html.png)

*Figure A3 – Creating `index.html` with `echo` and confirming its contents with `cat`.*

**Explanation:** `echo` writes a small HTML page into `index.html`, and `cat` prints it back so I can confirm it was saved correctly before serving it.

```bash
python3 -m http.server 8000
```

![Starting the HTTP server](images/laba-04-http-server.png)

*Figure A4 – The server reports "Serving HTTP on 0.0.0.0 port 8000".*

**Explanation:** `python3 -m http.server 8000` serves the current folder over HTTP on port 8000. The address `0.0.0.0` means the server listens on all of the machine's network interfaces, not only the loopback address. This terminal was left running while the scans were performed from a second terminal.

### 2.3 Scanning port 8000 with different options

**Goal:** compare how the output changes when different Nmap options are used on the same port.

#### Basic port scan

```bash
nmap -p 8000 localhost
```

![nmap -p 8000](images/laba-05-basic-scan.png)

*Figure A5 – `8000/tcp open http-alt`, completed in about 0.17 seconds.*

**Explanation:** The port is reported as **open**, meaning a service is accepting TCP connections on it. The service name `http-alt` is taken from Nmap's list of well-known ports; it is an assumption based on the port number, not a confirmation of the actual software.

> **Lecturer's question – What is the output?** Port 8000/tcp is open and labelled `http-alt`, which shows that the Python HTTP server is reachable on port 8000.

#### Service and version detection (`-sV`)

```bash
nmap -sV -p 8000 localhost
```

![nmap -sV](images/laba-06-version-sV.png)

*Figure A6 – `8000/tcp open http SimpleHTTPServer 0.6 (Python 3.13.12)`, completed in about 6.45 seconds.*

**Explanation:** With `-sV`, Nmap sends extra probes to the open port and analyses the responses. This allowed it to identify the real software, **SimpleHTTPServer 0.6 running on Python 3.13.12**, instead of just guessing from the port number. The scan took about 6.45 seconds compared with 0.17 for the basic scan — the extra time is the cost of interacting with the service. In a real assessment, version information is valuable because it can be matched against known vulnerabilities.

#### Verbose scan (`-v`)

```bash
nmap -v -p 8000 localhost
```

![nmap -v](images/laba-07-verbose-v.png)

*Figure A7 – Verbose output showing "Initiating SYN Stealth Scan", "Discovered open port 8000/tcp on 127.0.0.1" and "Raw packets sent: 1 (44B) | Rcvd: 2 (88B)".*

**Explanation:** The result is the same (port 8000 open), but `-v` displays what Nmap is doing during the scan. It shows that the default scan type is a **SYN stealth scan**, and that only one packet was sent and two received to determine the port state. Verbose mode is useful for understanding and troubleshooting a scan rather than for obtaining new results.

#### TCP connect scan (`-sT`)

```bash
nmap -sT -p 8000 localhost
```

![nmap -sT](images/laba-08-connect-sT.png)

*Figure A8 – `8000/tcp open http-alt`, completed in about 0.02 seconds.*

**Explanation:** `-sT` completes the full TCP three-way handshake (SYN, SYN/ACK, ACK), the same way a normal application connects. The port state is the same, but because a complete connection is made, this technique is more likely to be logged by the target than a SYN scan.

#### Comparison of the four scans

| Command | Function | Result for port 8000 |
|---|---|---|
| `nmap -p 8000 localhost` | Basic port scan | Open, `http-alt` (service guessed from port number) |
| `nmap -sV -p 8000 localhost` | Service and version detection | Open, `SimpleHTTPServer 0.6 (Python 3.13.12)` |
| `nmap -v -p 8000 localhost` | Verbose output | Open, with details of the SYN scan process |
| `nmap -sT -p 8000 localhost` | TCP connect scan | Open, using a full TCP handshake |

> **Question – Is there any difference between the outputs?** Yes. All four scans agree that port 8000 is open, but they differ in the amount of detail and the method used. The basic scan only gives the port state and an assumed service name. `-sV` identifies the actual software and version. `-v` explains the scanning process. `-sT` reaches the same result through a full TCP connection, which is easier for the target to detect.

### 2.4 Scanning different port ranges on localhost

**Goal:** show how the chosen port range affects what Nmap reports.

```bash
nmap -p 1-100 localhost
nmap -p 1-1000 localhost
```

![Scanning ports 1-100 and 1-1000 on localhost](images/laba-09-port-ranges.png)

*Figure A9 – Both scans report all scanned ports as closed and do not show port 8000.*

**Explanation:** Both scans reported all of the scanned ports as closed and did **not** show port 8000, because 8000 is outside both ranges. This confirms that Nmap only checks the ports it is told to, so the range must actually include the target port. It is a useful reminder that a "clean" scan result can simply mean the right port was never scanned.

### 2.5 Scanning an external target (scanme.nmap.org)

**Goal:** scan an authorised external host using the first 100 ports and then ports 1–1000, and compare the results.

```bash
nmap -p 1-100 scanme.nmap.org
nmap -p 1-1000 scanme.nmap.org
```

![Scanning scanme.nmap.org](images/laba-10-scanme.png)

*Figure A10 – Ports 21 (ftp), 22 (ssh) and 80 (http) open on both ranges; most other ports reported as filtered.*

**Explanation:** Three services are exposed on the external host: **FTP on port 21**, **SSH on port 22** (remote administration) and **HTTP on port 80** (web server). The remaining ports fall into two categories:

- **Closed:** the host replied with a TCP reset, meaning it is reachable but nothing is listening on those ports.
- **Filtered:** no reply was received, which usually means a firewall is dropping the packets, so Nmap cannot determine whether those ports are open.

| Criteria | Ports 1–100 | Ports 1–1000 |
|---|---|---|
| Ports scanned | 100 | 1,000 |
| Open ports | 21, 22, 80 | 21, 22, 80 |
| Other ports | mostly closed / filtered | 986 filtered |

> **Question – What is the difference between scanning the first 100 ports and ports 1–1000?** The main difference is coverage. The 1–1000 scan examined ten times more ports and therefore reported far more filtered ports, but it did not reveal any additional open services — both ranges found only FTP (21), SSH (22) and HTTP (80). This is because all of the open services on this host happen to use low port numbers that already fall within the first 100. Scanning a wider range is still good practice, because a service could be running on a higher port.

### 2.6 Exploring Nmap's features (`-A`)

**Goal:** following the task's suggestion to look at `nmap --help` and test another feature, run an aggressive scan.

```bash
nmap -A -p 8000 localhost
```

![nmap -A](images/laba-11-aggressive-A.png)

*Figure A11 – Aggressive scan: service `SimpleHTTPServer 0.6 (Python 3.13.12)`, HTTP script results (`http-server-header: SimpleHTTP/0.6 Python/3.13.12`, "Site doesn't have a title"), and OS detection reporting Linux 5.0 – 6.2.*

**Explanation:** `-A` combines OS detection, version detection, script scanning and traceroute into a single option. For port 8000 it confirmed the Python service, returned extra HTTP details from Nmap's scripts, and estimated the operating system as **Linux (kernel 5.0 – 6.2)** at a network distance of 0 hops (the local machine). This shows how one option can return far more information than a basic port scan, at the cost of being much noisier and more detectable.

### Lab A conclusion

Port 8000 on the local machine was reported as open in every scan; the options only changed how much detail was obtained and how visible the scan was. Restricting the scan to ranges 1–100 and 1–1000 returned nothing because the service sits outside those ranges. On `scanme.nmap.org`, FTP, SSH and HTTP were the only exposed services in both port ranges, and the large number of filtered ports showed that the host is protected by packet filtering. This lab showed that the choice of scan type, port range and options directly affects the detail, speed and visibility of the results.

---

## 3. Lab B – Metasploit Port Scanning

**Goal:** use Metasploit's port scanner against the same local service used in Lab A (`10.0.2.15`, port 8000) and compare the result with Nmap.

### 3.1 Keeping the service running

![HTTP server running](images/labb-01-server-8000.png)

*Figure B1 – The Python HTTP server from Lab A left running on port 8000, so there is a live service for Metasploit to find.*

### 3.2 Starting Metasploit

```bash
sudo msfconsole
```

![msfconsole](images/labb-02-msfconsole.png)

*Figure B2 – The Metasploit Framework console loaded and ready at the `msf >` prompt.*

**Explanation:** Metasploit was started with `sudo` because the SYN scanner crafts raw packets, which requires administrator privileges.

### 3.3 Finding and selecting the scanner

```
search portscan
use auxiliary/scanner/portscan/syn
```

![search portscan](images/labb-03-search-portscan.png)

*Figure B3 – `search portscan` lists the available modules, including `portscan/syn` (TCP SYN Port Scanner) and `portscan/tcp` (TCP Port Scanner).*

**Explanation:** The search lists several port-scanning techniques. As required by the lab, the **SYN scanner** was selected first. It sends a SYN packet to each port and treats a SYN/ACK reply as an open port, without completing the full TCP handshake.

### 3.4 Configuring and running the SYN scanner

```
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
run
```

![SYN scan](images/labb-04-syn-scan.png)

*Figure B4 – The SYN scanner completes ("Scanned 1 of 1 hosts (100% complete)") but does not report port 8000 as open.*

| Option | Value | Meaning |
|---|---|---|
| `RHOSTS` | `10.0.2.15` | Target host (my own machine, same service as Lab A) |
| `PORTS` | `8000` | Port to scan (the same port scanned with Nmap) |
| `THREADS` | `20` | Number of concurrent scanning threads, as required |

**Explanation:** The module ran successfully but did **not** report port 8000 as open, even though the service was running. The reason is that a raw **SYN scan against the scanner's own machine is unreliable**: the reply is handled internally by the operating system over the loopback path and is not captured on the network interface, so the open port is missed. An empty result here does not mean the port is closed — it means this technique could not confirm it on the local host.

### 3.5 Confirming the result with the TCP connect scanner

```
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.0.2.15
set PORTS 8000
set THREADS 20
run
```

![TCP scan](images/labb-05-tcp-open.png)

*Figure B5 – The TCP connect scanner reports `10.0.2.15:8000 - TCP OPEN`.*

**Explanation:** The TCP connect scanner opens a normal TCP connection instead of sending raw packets, so it is reliable on the local host. With the same target, port and thread settings, it reported **`10.0.2.15:8000 - TCP OPEN`**, confirming that port 8000 is open.

### 3.6 Is the result the same as Nmap?

| Tool / method | Target | Result for port 8000 |
|---|---|---|
| Nmap (`nmap -p 8000 localhost`) | `127.0.0.1` | **Open** |
| Metasploit SYN scanner | `10.0.2.15` | Not detected (unreliable on local host) |
| Metasploit TCP scanner | `10.0.2.15` | **TCP OPEN** |

> **Answer – What is the result? Is it the same as Nmap?** The final result is that **port 8000 is open**, which is **the same as the Nmap result** from Lab A. Both tools identify the same open port on the same machine. The small difference is in presentation and technique: Nmap also attaches a service label (`http-alt`) and version (`SimpleHTTPServer 0.6`), while the Metasploit scanner simply reports the port as open. There was also a practical difference — the SYN scanner could not detect the port on the local host, so the TCP connect scanner was used to confirm it. The main lesson is that a scan result, especially an empty one, should be verified with a second method before it is trusted.

### Lab B conclusion

Metasploit confirmed the same open port (8000) that Nmap found, so the two tools agree. The exercise also showed a practical limitation: the SYN scanner needs root privileges and does not work reliably against the scanner's own machine, where the TCP connect scanner is the better choice. Comparing tools and techniques prevented an empty SYN result from being mistaken for a closed port.

---

## 4. Lab C – File Analysis and Vulnerability Assessment

For Lab C, I analysed the provided packet captures with Wireshark and reviewed the provided Nessus scan in Nessus Essentials. All work in this part was offline, using the supplied files.

### Question 1 – packet1.pcap

**Task:** analyse `packet1.pcap` and find the hidden flag.

**Explanation:** `packet1.pcap` contains mostly ICMP Echo Request and Echo Reply packets (ping) between `172.24.20.31` and `171.64.20.62`. Because ping traffic normally looks harmless, any hidden information would have to be inside the ICMP payload.

![ICMP traffic](images/labc-01-icmp-traffic.png)

*Figure C1 – The ICMP Echo Request/Reply traffic in `packet1.pcap`.*

The ping packets are all the same length, so I filtered by frame length to spot anything that did not fit.

![Base64 packet](images/labc-02-base64-packet.png)

*Figure C2 – Filtering with `frame.len == 70` isolates a single Echo Reply (frame 37). Its payload is not random padding — it contains the readable string `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`.*

**Explanation:** Frame 37 stood out because its length differed from the standard ping packets. The bytes pane showed a string made only of letters and digits, which is typical of **Base64** encoding. I decoded it with an online Base64 decoder.

![Base64 decode](images/labc-03-base64-decode.png)

*Figure C3 – Decoding the Base64 string returns the flag.*

> ### Flag 1: `SUCTF2023{ai_is_cool}`

**Interpretation:** The flag was hidden in the payload of a single ICMP packet. This is an example of a **covert channel**: data is concealed inside traffic that normally appears harmless and is rarely inspected. Base64 does not protect the data; it only changes its appearance, so anyone who extracts the payload can read it.

### Question 2 – packet2.pcap

**Task:** analyse `packet2.pcap` and find the hidden flag.

**Explanation:** Unlike `packet1.pcap`, this capture also contains TCP and FTP traffic. I followed the TCP streams to read the conversations.

![TCP stream 0](images/labc-04-tcp-stream.png)

*Figure C4 – Following the first TCP stream shows a short conversation: "Hello", "How are you?", "Are you a robot?".*

**Explanation:** This first stream is a short text conversation. It does not contain the flag, but the question "Are you a robot?" hints at the AI theme seen in Flag 1.

![FTP login](images/labc-05-ftp-login.png)

*Figure C5 – The FTP control channel: the client logs in as `anonymous` (`230 Login OK`), checks the system type, and requests the file `global_thermonuclear_war.gamerules.txt`.*

**Explanation:** The client logged in as **anonymous**, which requires no real password, and requested a file. FTP sends this in plain text, so the commands and file name are all readable in the capture.

![FTP data](images/labc-06-ftp-data.png)

*Figure C6 – The FTP data transfer, opened in passive mode (PASV) by the `RETR` command.*

![tinyurl](images/labc-07-tinyurl.png)

*Figure C7 – Following the FTP data stream shows the transferred file content: a single URL, `https://tinyurl.com/yr5zprz4`.*

**Explanation:** Instead of a normal text file, the FTP data stream carried only one line — a shortened URL. The transferred "file" was therefore just a link, which I opened in a browser.

![Club Tux document](images/labc-08-club-tux-doc.png)

*Figure C8 – The link opens a Google Docs document titled "Club Tux" containing a sequence of square, cross and circle symbols.*

**Explanation:** The symbols are built from tic-tac-toe grid segments, some containing an X or an O. This matches the **Tic-Tac-Toe cipher** (also called the noughts-and-crosses cipher), a symbol-substitution cipher. These are not standard pigpen symbols — the X and O marks identify it as the tic-tac-toe variant. I entered the symbols into the dCode Tic-Tac-Toe decoder in order.

![dCode decode](images/labc-09-tictactoe-decode.png)

*Figure C9 – dCode's Tic-Tac-Toe Cipher decoder returns `EXMACHINAAVA` (a reference to the AI film *Ex Machina* and its character Ava).*

> ### Flag 2: `SUCTF2023{EXMACHINAAVA}`

**Interpretation:** The flag was not stored directly in the capture. The FTP transfer delivered a link, and the link led to a document containing an encoded message. From a security perspective, the capture highlights two weaknesses: **anonymous FTP** lets anyone log in without credentials, and **FTP is unencrypted**, so the commands, file name and file content were all readable in plain text.

### Question 3 – Interpret the Nmap output

**Task:** interpret the following Nmap output and answer five questions.

```
PORT     STATE SERVICE       VERSION
21/tcp   open  ftp           vsftpd 2.3.4
22/tcp   open  ssh           OpenSSH 5.3p1
80/tcp   open  http          Apache 2.2.8
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds  Windows 7 Professional 7601 Service Pack 1
```

**1. What can an attacker do with each port?**

| Port / Service | What an attacker may try |
|---|---|
| **21/tcp – FTP (vsftpd 2.3.4)** | Log in anonymously, guess credentials, or upload/download files if permissions allow. |
| **22/tcp – SSH (OpenSSH 5.3p1)** | Brute-force weak passwords or exploit known weaknesses in an old SSH build. |
| **80/tcp – HTTP (Apache 2.2.8)** | Enumerate directories and web apps, then run web attacks against whatever is hosted. |
| **139/tcp – NetBIOS session** | Enumerate the host, its shares and usernames over legacy Windows networking. |
| **445/tcp – SMB (Windows 7 SP1)** | List shares and users, test authentication, and check for SMB exploits. |

**2. What vulnerabilities are likely present based on the versions?** `vsftpd 2.3.4` is the exact version tied to a well-known backdoored build (**CVE-2011-2523**), so the build should be verified. `OpenSSH 5.3p1` and `Apache 2.2.8` (2008) are old enough to be missing several security fixes. The **Windows 7 SP1** host exposing SMB on 139/445 is the biggest concern, as that platform is end-of-support and is the usual target for the SMBv1 **EternalBlue** family (**MS17-010 / CVE-2017-0144**).

**3. Which one is the highest risk and why?** **445/tcp (SMB on Windows 7 SP1)**. SMBv1 on an unpatched, end-of-support Windows 7 machine is exactly what EternalBlue targets, giving **unauthenticated remote code execution with SYSTEM-level access**. Port 21 is a close second because of the vsftpd 2.3.4 backdoor history, but SMB wins because the likely exploit needs no credentials and lands with the highest privilege.

**4. What attack path can be built from this?** Enumerate the SMB and FTP services to collect share names, usernames and readable files → run the EternalBlue exploit against port 445 for a SYSTEM shell (or fall back to the vsftpd 2.3.4 backdoor on port 21 for a root shell) → use the outdated Apache and SSH services for persistence or to pivot further into the network. This is a possible path from the exposed services, not proof that the host was compromised.

**5. What should be the remediation?**

- Replace or upgrade the end-of-support software, especially Windows 7 and Apache 2.2.8.
- Disable SMBv1, restrict SMB to trusted segments, and apply all outstanding patches (MS17-010).
- Verify the installed vsftpd build, remove any backdoored version, and disable anonymous FTP unless it is genuinely needed.
- Lock down SSH: key-based login, disable weak algorithms, and limit access to trusted IPs.
- Place a firewall in front of the host to allow only required ports, then re-scan after fixing.

### Question 4 – OS fingerprinting (TTL)

**Task:** identify the operating system behind three hosts using their TTL values.

**Explanation:** TTL (Time To Live) is a field in the IP header that is reduced by one at every router a packet passes through. Because each operating system starts from a well-known default TTL, the value seen in a capture can be used as a first guess at the OS, after rounding up to the nearest common default.

| Operating system / device | Common initial TTL |
|---|---|
| Linux / Unix-like (also macOS, many embedded devices) | 64 |
| Windows family | 128 |
| Network devices (Cisco routers / switches) | 255 |

![TTL 64](images/labc-10-ttl-64.png)

*Figure C10 – `ping -c5 localhost` returns `ttl=64` on every reply.*

> **Answer (Image 1):** The traffic is a ping to the loopback address, so it never leaves the machine and the TTL is not decremented. A starting TTL of **64** is the standard default for **Linux / Unix-like** systems, so this host is most likely Linux.

![TTL 255](images/labc-11-ttl-255.png)

*Figure C11 – Wireshark IPv4 header showing `Time to live: 255` on traffic labelled "CLIENT FastEthernet0/0 to SW12".*

> **Answer (Image 2):** A starting TTL of **255** is the maximum value and the typical default for **network devices** such as Cisco routers and switches. The "FastEthernet0/0 to SW12" label confirms the traffic is moving through switch/router interfaces, so the source is most likely a network device.

![TTL 128](images/labc-12-ttl-128.png)

*Figure C12 – A ping to `192.168.122.239` returns `ttl=128` on every reply.*

> **Answer (Image 3):** A starting TTL of **128** is the well-known default for the **Windows** family. Even after a few hops a value at or just below 128 rounds up to 128, so this host is most likely running Windows.

**Overall:** the three TTL values of 64, 255 and 128 map cleanly to a Linux/Unix host, a network device, and a Windows host. TTL is only a first indication — it drops over hops and can be changed manually — so it should be confirmed with stronger techniques such as active OS fingerprinting (`nmap -O`) or service banner grabbing.

### Question 5 – Nessus and Ghostcat

**Task:** import `Network_Scan.nessus` into Nessus Essentials and analyse the critical/high vulnerability known as Ghostcat.

I imported the file into Nessus Essentials. The imported scan is named **My Basic Network Scan** and contains one host, `192.168.232.139`.

![Nessus overview](images/labc-13-nessus-folder.png)

*Figure C13 – The imported scan listed under My Scans in Nessus Essentials.*

![Nessus host](images/labc-14-nessus-host.png)

*Figure C14 – Host `192.168.232.139` with its severity breakdown.*

| Severity | Number of findings |
|---|---|
| Critical | 9 |
| High | 7 |
| Medium | 30 |
| Low | 6 |
| Informational | 131 |

**Explanation:** The host has a significant number of critical and high findings. The Ghostcat vulnerability is the high/critical Apache Tomcat finding.

![Ghostcat plugin](images/labc-15-ghostcat-plugin.png)

*Figure C15 – Plugin 134862, "Apache Tomcat AJP Connector Request Injection (Ghostcat)".*

**Explanation:** According to the Nessus description, Ghostcat allows a remote, unauthenticated attacker to read files from a vulnerable Tomcat server and, where the application allows file uploads, to upload a malicious JSP file and potentially execute code on the server.

![Plugin output](images/labc-16-plugin-output.png)

*Figure C16 – Plugin output confirming the service is AJP13 on port 8009/TCP, with CVSS v3.0 base score 9.8 and CVSS v2.0 base score 7.5.*

![Vulnerability information](images/labc-17-vuln-info.png)

*Figure C17 – Vulnerability Information: Exploit Available = true, Exploited by Nessus = true, service `cpe:/a:apache:tomcat`.*

![CVE references](images/labc-18-cve-refs.png)

*Figure C18 – Reference Information: CVE-2020-1938 and CVE-2020-1745.*

**Answers**

| Item | Answer | Evidence |
|---|---|---|
| Plugin | **134862** – Apache Tomcat AJP Connector Request Injection (Ghostcat) | Figure C15 |
| 1. Affected port | **8009** (the AJP connector port) | Figure C16 |
| 2. Affected protocol | **TCP**, service **AJP13** (Apache JServ Protocol) | Figure C16 |
| 3. CVSS score | **9.8 (CVSS v3.0)**; **7.5 (CVSS v2.0)** | Figure C16 |
| 4. Related exploit | **Yes** – Exploit Available = true, Exploited by Nessus = true (a Metasploit module exists) | Figure C17 |
| 5. CVE | **CVE-2020-1938** (Ghostcat), also **CVE-2020-1745** | Figure C18 |

**Interpretation:**

- **What it is:** Tomcat's AJP connector on port 8009 is meant to talk to a trusted front-end web server and accepts requests on that basis. Ghostcat abuses this trust, letting an attacker read files inside the web application, such as configuration files that may contain credentials.
- **Why the score is so high:** the vulnerability can be exploited remotely over the network, needs no authentication or user interaction, and has publicly available exploits.
- **What "Exploit Available" means:** a working exploit exists and Nessus confirmed the weakness with its own check. It does **not** mean the host has actually been attacked.

**Recommended solutions:**

1. Restrict access to the AJP connector and require authorisation on it (a shared secret).
2. Disable the AJP connector if it is not required.
3. Restrict access to port 8009 using firewall rules so only trusted hosts can reach it.
4. Upgrade Apache Tomcat to a patched release (7.0.100, 8.5.51, 9.0.31 or later).
5. Run another vulnerability scan after applying the fixes to confirm the issue is resolved.

---

## 5. Summary of Findings

| Part | Main finding |
|---|---|
| Lab A – local server | Port 8000 was open in every scan. `-sV` identified `SimpleHTTPServer 0.6 (Python 3.13.12)`, `-v` showed a SYN stealth scan, `-sT` confirmed it with a full handshake, and `-A` estimated the OS as Linux 5.0–6.2 |
| Lab A – scanme.nmap.org | Ports 21 (FTP), 22 (SSH) and 80 (HTTP) were open in both the 1–100 and 1–1000 scans; most other ports were filtered |
| Lab B | Metasploit's TCP scanner confirmed port 8000 open, matching Nmap. The SYN scanner could not detect it on the local host (loopback limitation) |
| Lab C · Q1 | `SUCTF2023{ai_is_cool}`, hidden as Base64 in the payload of ICMP frame 37 |
| Lab C · Q2 | `SUCTF2023{EXMACHINAAVA}`, reached through an anonymous FTP transfer containing a link to a Tic-Tac-Toe cipher |
| Lab C · Q3 | Highest risk: SMB / port 445 on Windows 7 SP1 (EternalBlue, MS17-010) |
| Lab C · Q4 | TTL 64 → Linux, 255 → network device, 128 → Windows |
| Lab C · Q5 | Ghostcat (Plugin 134862): port 8009/TCP (AJP13), Critical, CVSS v3.0 9.8, CVE-2020-1938, exploit available |

---

## 6. General Conclusion

This lab covered the scanning phase of a vulnerability assessment using three different approaches, and several lessons appeared throughout.

First, **the scan options determine the quality of the results.** A basic Nmap scan only confirmed that port 8000 was open and guessed the service from the port number, while `-sV` identified the exact software and version, and `-A` added OS detection and HTTP details. The chosen port range also mattered: scanning 1–100 and 1–1000 on the local host returned nothing because the service was on port 8000, outside those ranges.

Second, **one tool or technique should not be relied on alone.** Metasploit's SYN scanner returned no result on the local host, while its TCP scanner and Nmap both confirmed the open port. Comparing methods prevented an empty result from being mistaken for a closed port.

Third, **important information is often hidden in ordinary-looking traffic.** The first flag was hidden inside one ping packet, and the second was reached through an anonymous FTP transfer that contained only a link. Both were found by looking for what was different from normal traffic.

Finally, the Nessus analysis showed how a single exposed and outdated service — Tomcat's AJP connector — can create a critical risk. The fix follows the same principles seen throughout the lab: patch software, disable services that are not needed, and restrict access to those that remain.

---

## 7. Limitations

- **External scanning was limited** to `scanme.nmap.org`, which is authorised for practice. Its results describe the host only at the time of scanning, as public test hosts can change.
- **Metasploit's SYN scanner could not confirm the local port.** Scanning the scanner's own machine with raw SYN packets is unreliable; the TCP connect scanner was used instead. The module's `TIMEOUT` was not increased to test this further.
- **Lab C was performed offline** on provided files. The Nessus results were imported, not produced by my own scan, and the Ghostcat exploit was not executed.
- **Flag 2 relied on external resources** (a Google Docs link and the dCode online decoder). The decoded letters `EXMACHINAAVA` were taken exactly as the decoder returned them.

---

## 8. References

1. Vulnerability Analysis – Lab 6: Scanning (lab brief and task sheet).
2. Nmap Project. *Nmap Reference Guide.* <https://nmap.org/book/man.html>
3. Nmap Project. *scanme.nmap.org* (authorised test host). <http://scanme.nmap.org>
4. Rapid7. *Metasploit Framework Documentation.* <https://docs.metasploit.com>
5. Wireshark Foundation. *Wireshark Documentation.* <https://www.wireshark.org/docs/>
6. Tenable. *Nessus Essentials.* <https://www.tenable.com/products/nessus>
7. dCode. *Tic-Tac-Toe Cipher.* <https://www.dcode.fr/tic-tac-toe-cipher>
8. Tenable. *Plugin 134862: Apache Tomcat AJP Connector Request Injection (Ghostcat).* <https://www.tenable.com/plugins/nessus/134862>
9. NIST NVD. *CVE-2020-1938.* <https://nvd.nist.gov/vuln/detail/CVE-2020-1938>
10. NIST NVD. *CVE-2017-0144 (EternalBlue / MS17-010).* <https://nvd.nist.gov/vuln/detail/CVE-2017-0144>
