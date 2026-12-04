# LAB 2: Vulnerability Analysis

## 1. Introduction

System hacking is a cybersecurity activity that involves identifying and exploiting vulnerabilities in computer systems to understand potential security risks. In ethical hacking, these activities are performed in a controlled environment to evaluate system security and identify weaknesses that attackers could exploit.

In this lab, Kali Linux was used as the attacker machine, while BlueMoon was used as the vulnerable target machine. Both machines were configured using Oracle VirtualBox to create an isolated testing environment.

The purpose of this lab is to practise the stages of system hacking, including reconnaissance, scanning, gaining access and privilege escalation. The findings will be documented to demonstrate the techniques used, their results and the security measures that could prevent similar attacks.


## 2. Objectives

1.	To identify the IP address of the vulnerable target machine.
2.	To discover active hosts, open ports and running services using network scanning tools.
3.	To identify and investigate vulnerabilities in the target system.
4.	To demonstrate initial access and privilege escalation within an authorised virtual lab.
5.	To recommend appropriate security controls to reduce the identified risks.


## 3. Lab Environment

- Attacker Machine : Kali Linux
- Target Machine : BlueMoon


## 4. Reconnaissance

Reconnaissance is the process of gathering information about a target system before conducting further security testing. During this stage, the IP addresses of the attacker and target machines are identified.

### 4.1 Identifying the Attacker IP Address

**Command:**
```bash
ip -4 addr
```
This command displays the IPv4 addresses assigned to the network interfaces on Kali Linux. It was used to identify the attacker's IP address and determine the network range for subsequent scanning

![Identifying the Attacker IP Address](image.png)

*Figure 1: Identifying the Attacker IP Address*

The result showed that the IP address was **192.168.56.104/24** on the eth0 interface. This indicates that the machine belongs to the 192.168.56.0/24 network.

### 4.2 Discovering Active Hosts Using Netdiscover

**Command:**
```bash
sudo netdiscover
```

Netdiscover is a network reconnaissance tool that uses ARP requests to discover active devices on a local network. This command was executed to identify possible target machines connected to the host-only network

![Discovering Active Hosts Using Netdiscover](image%202.png)

*Figure 2: Discovering Active Hosts Using Netdiscover*

The scan identified three responding IP addresses:

- 192.168.53.1
- 192.168.56.100
- 192.168.56.103

The results also displayed MAC addresses and associated vendor information. The addresses 192.168.56.100 and 192.168.56.103 were identified as possible virtual machine addresses requiring further verification.

### 4.3 Host Discovery Using Nmap

**Command:**
```bash
sudo nmap -sn 132.168.56.0/24
```

Nmap was used to perform host discovery on the isolated virtual network. The `-sn` option instructs Nmap to identify active hosts without performing a port scan.


![Host Discovery Using Nmap](image%203.png)

*Figure 3: Host Discovery Using Nmap*


The Nmap scan successfully examined 256 IP addresses and identified four active hosts:

- 192.168.56.1
- 192.168.56.100
- 192.168.56.103
- 192.168.56.104

The results also displayed MAC addresses, including Oracle VirtualBox network interface information for two of the discovered devices.

### 4.4 Finding BlueMoon IP Address

We going to identified which one is BlueMoon IP address using MAC address. From Nmap scan, we got four IP address and four MAC address, 192.168.56.1 is for VirtualBox host adapter, and 192.168.56.104 is for Kali Linux. There left with two possible IP address which is 192.168.56.100 and 192.168.56.103. When we check MAC address for BlueMoon at Network setting, we can see that the BlueMoon MAC address is 080027FD48A4 which belongs to 192.168.56.103 IP address.


![Finding BlueMoon IP Address](image%204.png)

*Figure 4: Finding BlueMoon IP Address*

The results is 192.168.56.103 is belongs to BlueMoon.


---

## 5. Nmap Port and Service Scanning

### 5.1 Nmap Port and Service Scanning

**Command:**
```bash
sudo nmap -sC -Sv -Pn -vv 192.168.56.103
```

The purpose of this scanning process was to identify open ports, active services and software versions running on the BlueMoon target machine. This information is important because exposed services may contain vulnerabilities that could be exploited to gain unauthorised access.


![Nmap Port and Service Scanning - First Screenshot](image%205.png)

*Figure 5: Nmap Port and Service Scanning (Part 1)*

![Nmap Port and Service Scanning - Second Screenshot](image%206.png)

*Figure 6: Nmap Port and Service Scanning (Part 2)*


After confirming that the BlueMoon target machine was assigned the IP address 192.168.56.103, Nmap was used to perform a detailed port and service scan.
The -sC option executed default Nmap scripts, while -sV attempted to identify the versions of running services. The -Pn option skipped the initial host discovery check, and -vv provided additional details about the scanning process.


The Nmap scan identified three open TCP ports:

| Port | Service | Description |
|---|---|---|
| 21/tcp | FTP | File transfer service |
| 22/tcp | SSH | Secure remote access service |
| 80/tcp | HTTP | Web server service |

---

## 6. Web Application Investigation

### 6.1 Web Application Investigation

**Target URL:** http://192.168.56.103

The purpose of this step was to investigate the HTTP service identified during the Nmap scan and examine the web application for potentially exposed resources.

![BlueMoon Web Application](image%207.png)

*Figure 7: BlueMoon Web Application in Firefox*

The BlueMoon target IP address was entered into the Firefox web browser in Kali Linux. The website was inspected to identify visible pages, links and other features that might provide useful information for subsequent security testing.

### 6.2 Directory Enumeration Using Gobuster

**Command:**
    
    gobuster dir -u http://192.168.56.103 -w /usr/share/wordlists/dirb/common.txt -t 10

This step was performed to discover hidden or unlinked directories and files on the BlueMoon web server. This process helps identify potentially exposed resources that may contain useful information or security weaknesses.

![Gobuster Directory Enumeration](image%208.png)

*Figure 8: Directory Enumeration Results Using Gobuster*

The Gobuster scan successfully tested 4,613 entries and completed with 100% progress. Five paths were reported:

| Path | Status Code | Description |
|---|---:|---|
| /.htaccess | 403 | Access forbidden |
| /.hta | 403 | Access forbidden |
| /.htppasswd | 403 | Access forbidden |
| /index.html | 200 | Access homepage |
| /server-status | 403 | Access forbidden |


### 6.3 HTML Source Code Investigation

The purpose of this step was to examine the HTML source code of the BlueMoon website for additional information that might not be visible on the webpage.

![HTML Source Code Investigation](image%209.png)

*Figure 9: HTML Source Code Investigation*

The source code revealed a simple HTML webpage containing the title "BlueMoon:2021", a welcome message and two image file references:

- `.blue.jpg` – Referenced as the website favicon.
- `.starts.jpeg` – Referenced as the homepage image.

---

## 7. FTP Service Investigation

### 7.1 FTP Connection and Anonymous Login Investigation

**Command:**

```bash
ftp 192.168.56.103
```

The purpose of this step was to investigate the FTP service discovered on port 21 and determine whether the target machine allowed anonymous access.

![FTP Connection and Anonymous Login](image%2010.png)

*Figure 10: FTP Connection and Anonymous Login Investigation*

The FTP connection was established successfully. However, the anonymous login attempt was rejected because FTP access was restricted, reducing the risk of unauthenticated users accessing files through this service.

### 7.2 Terminating the FTP Session

**Command:**

```bash
bye
```

The purpose of this step was to properly terminate the FTP session after completing the anonymous login investigation. Closing the session ensures that the FTP client disconnects from the target server before proceeding with other security testing activities.

![Terminating FTP Session](image%2011.png)

*Figure 11: Terminating the FTP Session*

This confirmed that the FTP session was terminated successfully.

### 7.3 FTP Enumeration Using Nmap

**Command:**

```bash
sudo nmap -p 21 -sV --script ftp-anon,ftp-syst 192.168.56.103
```

The purpose of this step was to further investigate the FTP service running on port 21 of the BlueMoon target machine and determine whether it exposed additional information.

![FTP Enumeration Using Nmap](image%2012.png)

*Figure 12: FTP Enumeration Results Using Nmap*

The Nmap scan confirmed that port 21 was open and running the FTP service vsFTPd 3.0.3.


---

## 8. SSH Service Enumeration

### 8.1 SSH Service Enumeration Using Nmap

**Command:**

```bash
sudo nmap -p 22 -sV --script ssh-hostkey,ssh2-enum-algos 192.168.56.103
```

The purpose of this step was to investigate the SSH service running on port 22 of the BlueMoon target machine. SSH provides secure remote access, and examining its configuration can help identify potential security weaknesses.

![SSH Service Enumeration - Part 1](image%2013.png)

*Figure 13: SSH Service Enumeration (Part 1)*

![SSH Service Enumeration - Part 2](image%2014.png)

*Figure 14: SSH Service Enumeration (Part 2)*

The Nmap scan confirmed that port 22 was open and running OpenSSH 7.9p1 Debian 10+deb10u2, using SSH protocol version 2.0.





