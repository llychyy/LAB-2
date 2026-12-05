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

---

## 9. Extended Web Enumeration

### 9.1 Extended Web Enumeration Using Gobuster

**Command:**

```bash
gobuster dir -u http://192.168.56.103 -w /usr/share/wordlists/dirb/common.txt -x php,txt,html -t 10
```

The purpose of this step was to expand the web enumeration process by searching for files with specific extensions that might not have been identified during the initial Gobuster scan.

![Extended Web Enumeration Using Gobuster](image%2015.png)

*Figure 15: Extended Web Enumeration Results Using Gobuster*

The scan identified `/index.html` as an accessible resource with HTTP status code 200. Several paths, including `.htaccess`, `.htpasswd`, `.hta` and their extension variants, returned HTTP status code 403, indicating that access was forbidden.

The `/server-status` path also returned HTTP status code 403.

No additional accessible PHP or TXT resources were identified using the selected wordlist.

---

## 10. Full TCP Port Scanning

### 10.1 Full TCP Port Scanning Using Nmap

**Command:**

```bash
sudo nmap -p- --open 192.168.56.103
```

The purpose of this step was to identify any additional open TCP ports that might not have been detected during the initial Nmap scan, which examined the default 1,000 ports.

![Full TCP Port Scanning](image%2016.png)

*Figure 16: Full TCP Port Scanning Results Using Nmap*

The results confirmed that BlueMoon exposed three TCP services:

| Port | Service |
|---|---|
| 21/tcp | FTP |
| 22/tcp | SSH |
| 80/tcp | HTTP |

---

## 11. FTP Security Assessment

### 11.1 FTP Security Assessment Using Nmap

**Command:**

```bash
sudo nmap -p 21 --script ftp-anon,ftp-syst,ftp-bounce 192.168.56.103
```

The purpose of this step was to investigate potential security weaknesses in the FTP service running on port 21 of the BlueMoon target machine.

![FTP Security Assessment](image%2017.png)

*Figure 17: FTP Security Assessment Results Using Nmap*

The FTP assessment did not identify evidence of anonymous FTP access, FTP bounce behaviour or additional system information disclosure.

---

## 12. HTTP Security Assessment

### 12.1 HTTP Security Assessment Using Nmap

**Command:**

```bash
sudo nmap -p 80 --script http-title,http-headers,http-methods 192.168.56.103
```

The purpose of this step was to investigate the HTTP service running on port 80 of the BlueMoon target machine and identify potentially insecure web server configurations.

![HTTP Security Assessment](image%2018.png)

*Figure 18: HTTP Security Assessment Results Using Nmap*

The Nmap scan confirmed that port 80 was open and running an HTTP service. The HTTP response headers also included information such as the server date, last-modified date, content length and connection type.

---

## 13. Investigation of Website Resources

### 13.1 Checking the .blue.jpg Resource

**Command:**

```bash
curl -I http://192.168.56.103/.blue.jpg
```

The purpose of this investigation was to examine the image files identified during the HTML source code analysis of the BlueMoon website. This step aimed to determine whether the referenced files were accessible and whether the server disclosed additional information about these resources.

![Blue Image Resource Investigation](image%2019.png)

*Figure 19: Checking the .blue.jpg Resource Using curl*

The server returned HTTP status code **200 OK**, confirming that the `.blue.jpg` resource was accessible.

The response identified Apache/2.4.38 (Debian) as the web server and image/jpeg as the content type.

### 13.2 Checking the .starts.jpeg Resource

**Command:**

```bash
curl -I http://192.168.56.103/.starts.jpeg
```
![Starts Image Resource Investigation](image%2020.png)

*Figure 20: Checking the .starts.jpeg Resource Using curl*

The `.starts.jpeg` resource was also investigated using curl to determine whether it was accessible through the BlueMoon HTTP service.

Both image files were successfully accessed through the HTTP service, and both responses identified the web server as Apache/2.4.38 (Debian).

---

## 14. Image Metadata Investigation Using ExifTool

### 14.1 Downloading Images Using Wget

The purpose of this investigation was to examine the metadata of image files discovered on the BlueMoon website. The investigation aimed to identify embedded information that could provide additional clues about the target system.

**Command:**

```bash
wget http://192.168.56.103/.blue.jpg
```
![Downloading Blue Image](image%2021.png)

*Figure 21: Downloading .blue.jpg Using Wget*

The `.blue.jpg` image was successfully downloaded from the BlueMoon web server.

**Command:**

```bash
wget http://192.168.56.103/.starts.jpeg
```
![Downloading Starts Image](image%2022.png)

*Figure 22: Downloading .starts.jpeg Using Wget*

The `.starts.jpeg` image was successfully downloaded from the BlueMoon web server.

### 14.2 Image Metadata Analysis Using ExifTool

The purpose of this step was to examine the metadata embedded within the downloaded image files from the BlueMoon web server. This investigation aimed to identify additional information that might provide useful clues for vulnerability identification and further security assessment.

**First Command:**

```bash
exiftool .blue.jpg
```

![ExifTool Blue Image Analysis](image%2023.png)

*Figure 23: Metadata Analysis of .blue.jpg Using ExifTool*

**Second Command:**

```bash
exiftool .starts.jpeg
```

![ExifTool Starts Image Analysis](image%2024.png)

*Figure 24: Metadata Analysis of .starts.jpeg Using ExifTool*

Both images were successfully analysed using ExifTool.

## 15. Embedded Text Investigation Using Strings

The purpose of this investigation was to examine the downloaded BlueMoon image files for readable text sequences that might contain hidden messages, file references or other useful information.

### 15.1 Analyse the .blue.jpg File

The following command was used to extract readable text sequences from the `.blue.jpg` image file.

```bash
strings -n 8 .blue.jpg | less
```

![Strings analysis of .blue.jpg](image%2025.png)

**Figure 25:** Strings analysis of the `.blue.jpg` image file.

Most of the extracted sequences appeared to be random text associated with the JPEG image's binary data. No obvious passwords, meaningful hidden messages or authentication credentials were identified in the displayed output.

### 15.2 Analyse the .starts.jpeg File

The following command was used to extract readable text sequences from the `.starts.jpeg` image file.

```bash
strings -n 8 .starts.jpeg | less
```

![Strings analysis of .starts.jpeg](image%2026.png)

**Figure 26:** Strings analysis of the `.starts.jpeg` image file.

Most of the displayed sequences appeared to be random characters associated with the compressed JPEG data. No obvious passwords, hidden messages or authentication credentials were identified in the displayed output.

## 16. Known Vulnerability Research Using SearchSploit

The purpose of this investigation was to identify publicly documented vulnerabilities associated with the software versions discovered during the BlueMoon service enumeration.

### 16.1 Search for FTP Vulnerabilities

The following command was used to search for known vulnerabilities related to vsFTPd version 3.0.3.

```bash
searchsploit vsftpd 3.0.3
```

![SearchSploit results for vsFTPd 3.0.3](image%2027.png)

**Figure 27:** SearchSploit results for vsFTPd 3.0.3.

### 16.2 Search for SSH Vulnerabilities

The following command was used to search for known vulnerabilities associated with OpenSSH version 7.9.

```bash
searchsploit OpenSSH 7.9
```

![SearchSploit results for OpenSSH 7.9](image%2028.png)

**Figure 28:** SearchSploit results for OpenSSH 7.9.

### 16.3 Search for Apache Vulnerabilities

The following command was used to search for publicly documented vulnerabilities related to Apache version 2.4.38.

```bash
searchsploit Apache 2.4.38
```

![SearchSploit results for Apache 2.4.38](image%2029.png)

**Figure 29:** SearchSploit results for Apache 2.4.38.

### 16.4 Findings

The SearchSploit search returned multiple exploit references associated with Apache-related software. The results included references involving remote code execution, denial of service, directory traversal, remote buffer overflow and local file inclusion.

However, several results referred to other products, such as Apache Tomcat, Apache CXF and Apache OpenMeetings. Therefore, these results do not confirm that the identified vulnerabilities are applicable to the Apache service running on the BlueMoon machine. The search also returned no shellcode results.

## 17. Embedded File Signature Analysis Using Binwalk

The purpose of this investigation was to examine the downloaded BlueMoon image files for embedded files, compressed archives or additional data that might provide useful information for identifying a potential initial-access vulnerability.

### 17.1 Analyse the Downloaded Image Files

The following command was used to scan both image files for embedded file signatures.

```bash
binwalk .blue.jpg .starts.jpeg
```

![Binwalk analysis of downloaded image files](image%2030.png)

**Figure 30:** Binwalk analysis of `.blue.jpg` and `.starts.jpeg`.

### 17.2 Findings

The Binwalk scan successfully analysed both image files.

For `.blue.jpg`, Binwalk scanned 436 signatures and identified JPEG image data using the JFIF 1.01 standard at offset 0.

For `.starts.jpeg`, Binwalk also scanned 436 signatures and identified JPEG image data using the JFIF 1.01 standard at offset 0.

No additional recognizable file signatures were reported for either image.

## 18. Targeted Web Application Investigation

The purpose of this investigation was to examine the HTTP response and HTML source code of the BlueMoon homepage to identify possible application-specific clues or resources relevant to gaining initial access.

### 18.1 Inspect the Homepage

The following command was used to retrieve the HTTP response and HTML source code of the BlueMoon homepage.

```bash
curl -i http://192.168.56.103/
```

![Targeted web application investigation using curl](image%2031.png)

**Figure 31:** HTTP response and homepage source code retrieved using curl.

### 18.2 Findings

The investigation confirmed that the homepage contained a simple HTML structure with limited interactive functionality.

The two referenced image files had already been investigated during the previous metadata and file signature analyses.

No additional resources or confirmed exploitable vulnerabilities were identified through the homepage source code.

## 19. Additional Web Directory Enumeration

The purpose of this investigation was to identify potentially hidden directories and files on the BlueMoon web server that were not discovered during the previous enumeration.

### 19.1 Perform Extended Directory Enumeration

The following command was used to perform directory enumeration with a larger wordlist.

```bash
gobuster dir -u http://192.168.56.103 -w /usr/share/dirbuster/wordlists/directory-list-2.3-small.txt -t 10
```

![Extended directory enumeration using Gobuster](image%2032.png)

**Figure 32:** Extended directory enumeration using Gobuster.

### 19.2 Findings

The Gobuster scan completed successfully, reaching 100% progress.

## 20. Web File Enumeration Using GoBuster

The purpose of this investigation was to identify potentially hidden web files on the BlueMoon server by extending the previous directory enumeration to include common file extensions.

### 20.1 Enumerate Web Files

The following command was used to search for files with PHP, HTML and TXT extensions.

```bash
gobuster dir -u http://192.168.56.103 -w /usr/share/dirbuster/wordlists/directory-list-2.3-small.txt -x php,html,txt -t 10
```

![Web file enumeration using Gobuster](image%2033.png)

**Figure 33:** Web file enumeration using Gobuster.

## 21. FTP Banner Investigation Using Netcat

The purpose of this investigation was to examine the FTP service banner on the BlueMoon target machine to identify information about the running service and determine whether it provided useful clues for further security assessment.

### 21.1 Connect to the FTP Service

The following command was used to establish a connection to the FTP service on port 21.

```bash
nc -nv 192.168.56.103 21
```

![FTP banner investigation using Netcat](image%2034.png)

**Figure 34:** FTP service banner retrieved using Netcat.

### 21.2 Findings

The Netcat connection was established successfully. The output confirmed that port 21 was open and that the FTP server was running vsFTPd 3.0.3.

The server returned response code 220, indicating that it was ready to accept FTP commands.

## 22. Investigation of Web Server Configuration

The purpose of this investigation was to examine the BlueMoon web server's HTTP configuration for additional information that might help identify a potential initial-access route.

### 22.1 Inspect HTTP Response Headers Using cURL

The following command was used to retrieve the HTTP response headers from the BlueMoon web server.

```bash
curl -I http://192.168.56.103/
```

![HTTP response headers using curl](image%2035.png)

**Figure 35:** HTTP response headers retrieved using cURL.

### 22.2 Identify Web Server Information Using Nmap

The following command was used to identify the web server version and retrieve its HTTP headers.

```bash
sudo nmap -sV -p 80 --script http-headers 192.168.56.103
```

![HTTP header enumeration using Nmap](image%2036.png)

**Figure 36:** HTTP header enumeration using Nmap.

### 22.3 Findings

Both investigations confirmed that the BlueMoon web server was accessible on port 80 and running Apache HTTP Server 2.4.38 (Debian).

## 23. Investigation of Hidden Web Directory

The purpose of this investigation was to examine a potentially hidden directory on the BlueMoon web server that could contain useful information for identifying an initial-access vulnerability and locating the three required flags.

### 23.1 Access the Hidden Directory

The following command was used to access the potentially hidden directory on the BlueMoon web server.

```bash
curl -i http://192.168.56.103/hidden_text
```

![Investigation of hidden web directory](image%2037.png)

**Figure 37:** Accessing the hidden directory using cURL.

![Hidden directory investigation - Screenshot 2](image%2038.png)

**Figure 38:** Showing the HTTP response and HTML source code.

### 23.2 Findings

The command returned an HTTP 200 OK response, confirming that the `/hidden_text` directory was accessible.

The HTML source displayed a maintenance message and contained a hyperlink labelled "Thank You ..." pointing to a hidden PNG file named `.QR_C0d3.png`.

## 24. Discovery of Hidden QR Code

The purpose of this investigation was to examine the hidden image resource discovered in the BlueMoon web server and determine whether it contained information that could assist in locating the three required flags.

### 24.1 Access the Hidden QR Code Image

The following URL was identified as the hidden PNG image resource.

```text
http://192.168.56.103/.QR_C0d3.png
```

![Hidden QR code image](image%2039.png)

**Figure 39:** Hidden QR code image discovered on the BlueMoon web server.

## 25. Successful Login to the BlueMoon Target Machine

The authentication attempt using the `userftp` account was successful. The BlueMoon system displayed the Debian GNU/Linux welcome message and provided a `$` command prompt, indicating that an interactive shell session had been established.

![Successful login to BlueMoon target machine](image%2040.png)

**Figure 40:** Successful authentication and interactive shell access to the BlueMoon target machine.

## 26. User Account and Directory Enumeration

After successfully accessing the BlueMoon target machine, several commands were executed to identify the current user, working directory, user permissions and available home directories.

### 26.1 Execute User Enumeration Commands

The following commands were used to gather information about the current user and system directories.

```bash
whoami
pwd
ls -la
id
ls -la /home
```

![User account and directory enumeration](image%2041.png)

**Figure 41:** User account and directory enumeration commands.

## 27. Investigation of the UserFTP Files Directory

The purpose of this investigation was to examine the files directory belonging to the `userftp` account and identify any files that might contain useful information for further investigation.

### 27.1 Navigate and Identify Available Files

The following commands were used to access the directory, list its contents and identify the file types.

```bash
cd /home/userftp/files
ls -la
file *
```

![Investigation of userftp files directory](image%2042.png)

**Figure 42:** Files discovered in the `userftp` directory.

The investigation identified two files: `information.txt` and `p_list.txt`.

### 27.2 Examine the Information File

The following command was used to display the contents of `information.txt`.

```bash
cat information.txt
```

![Contents of information.txt](image%2043.png)

**Figure 43:** Contents of the `information.txt` file.

### 27.3 Findings

The `information.txt` file contained a message addressed to the user `robin`, warning about password weakness and referring to a password list.

## 28. Examination of Password List

The purpose of this investigation was to examine the password candidates stored in the `p_lists.txt` file, which was discovered in the previous investigation.

### 28.1 Display the Password List

The following command was used to display the contents of the password list.

```bash
cat p_lists.txt
```

![Contents of p_lists.txt](image%2044.png)

**Figure 44:** Password candidates contained in `p_lists.txt`.

### 28.2 Findings

Examination of `p_lists.txt` revealed multiple password candidates, including combinations of letters, numbers, and commonly used password patterns.

## 29. SSH Password Testing Using Hydra

To evaluate the security of the robin account by testing the password candidates discovered in p_lists.txt against the SSH service running on the BlueMoon target machine.

### 29.1 Retrieve the Password List and Perform SSH Password Testing

The following commands were used to connect to the FTP service, download the password list and test the password candidates against the SSH service.

```bash
ftp 192.168.56.103
hydra -l robin -P p_lists.txt ssh://192.168.56.103 -t 4 -f
```

![FTP password list download and Hydra SSH testing](image%2045.png)

**Figure 45:** FTP password list download and SSH password testing using Hydra.

### 29.2 Findings

The FTP authentication was successful, and the password list containing 363 bytes was downloaded.

The Hydra command was then executed to test the password candidates against the SSH service running on the BlueMoon target machine.

## 30. Successful SSH Login to Robin Account

The purpose of this investigation was to authenticate to the BlueMoon target machine using the credentials identified through Hydra and investigate the account for the first hidden flag.

### 30.1 Connect to the Robin Account Through SSH

The following command was used to establish an SSH connection to the BlueMoon target machine using the `robin` account.

```bash id="8bdh7c"
ssh robin@192.168.56.103
```

![Successful SSH login to Robin account](image%2046.png)

**Figure 46:** Successful SSH login to the BlueMoon target machine using the `robin` account.

### 30.2 Findings

The successful login demonstrated that the password discovered through Hydra was valid for the `robin` account.

This confirmed the weak-password vulnerability identified during the previous investigation and showed that the account could be accessed remotely through SSH.

## 31. Investigation of Robin Home Directory

The purpose of this investigation was to examine the files and directories accessible through the `robin` account to identify and retrieve the first hidden flag within the BlueMoon target machine.

### 31.1 Enumerate the Robin Home Directory

The following commands were used to identify the authenticated user, current working directory and available files.

```bash
whoami
pwd
ls -la
cat user1.txt
```

![Investigation of Robin home directory](image%2047.png)

**Figure 47:** Robin home directory enumeration and retrieval of the first flag.

### 31.2 Findings

The investigation confirmed that the authenticated username was `robin` and the current working directory was `/home/robin`.

Directory enumeration revealed several files and directories, including `.local`, `project`, and `user1.txt`.

The `cat user1.txt` command successfully displayed the first flag, confirming that Flag 1 had been obtained.

## 32. Investigation of Robin Project Directory

The purpose of this investigation was to examine the project directory associated with the `robin` account to identify potential vulnerabilities, sensitive information, or clues that could assist in locating the second hidden flag.

### 32.1 Examine the Project Directory

The following commands were used to access the project directory, list its contents and identify the file types.

```bash
cd /home/robin/project
ls -la
file *
```

![Investigation of Robin project directory](image%2048.png)

**Figure 48:** Enumeration of files in the Robin project directory.

### 32.2 Findings

The investigation revealed a file named `feedback.sh` within the `/home/robin/project` directory.

The file was owned by the `robin` account and had executable permissions for its owner.

The `file` command identified `feedback.sh` as a Bourne-Again shell script containing ASCII text.

## 33. Source Code Analysis of feedback.sh

The purpose of this investigation was to examine the source code of the `feedback.sh` shell script and identify potential security weaknesses that could assist in accessing the second hidden flag.

### 33.1 Examine the Script Source Code

The following command was used to display the source code of the `feedback.sh` script.

```bash
cat /home/robin/project/feedback.sh
```

![Source code analysis of feedback.sh](image%2049.png)

**Figure 49:** Source code of the `feedback.sh` shell script.

### 33.2 Findings

The investigation revealed that `feedback.sh` is a Bash script designed to collect feedback from users. The script accepts user input through the `read` command and stores it in the `feedback` variable.

## 34. Investigation of Sudo Privileges

The purpose of this investigation was to examine the sudo permissions assigned to the `robin` account and determine whether the vulnerable `feedback.sh` script could be executed with another user's privileges.

### 34.1 Check Sudo Permissions

The following command was used to display the sudo permissions assigned to the current user.

```bash
sudo -l
```

![Sudo privileges of robin account](image%2050.png)

**Figure 50:** Sudo permissions assigned to the `robin` account.

### 34.2 Findings

The `sudo -l` command revealed the following permission:

```text
(jerry) NOPASSWD: /home/robin/project/feedback.sh
```

This confirmed that the `robin` account was permitted to execute the `feedback.sh` script with the privileges of the `jerry` account without entering a sudo password.

## 35. Privilege Escalation Testing Through feedback.sh

The purpose of this investigation was to test whether the command-execution vulnerability in `feedback.sh` could be used to execute commands with the privileges of the `jerry` account and locate the second hidden flag.

### 35.1 Execute the Script as Jerry

The following command was used to execute the `feedback.sh` script with the privileges of the `jerry` account.

```bash
sudo -u jerry /home/robin/project/feedback.sh
```

![Privilege escalation through feedback.sh](image%2051.png)

**Figure 51:** Executing `feedback.sh` with Jerry's privileges.

### 35.2 Findings

The investigation successfully retrieved the second flag from `/home/jerry/user2.txt`.

The output displayed the message "You Found User-2 Flag", followed by the flag value and a message indicating that the root-level objective remained.

## 36. Investigation of Jerry Group Privileges

The purpose of this investigation was to investigate the group memberships and privileges associated with the `jerry` account and identify potential security weaknesses that could assist in obtaining root-level access and retrieving the third hidden flag.

### 36.1 Identify Jerry's Group Memberships

The `id` command was executed through the feedback script to identify the group memberships associated with the `jerry` account.

```bash
sudo -u jerry /home/robin/project/feedback.sh
```

When prompted, the following input was entered:

```bash
id
```

![Jerry group privileges investigation](image%2052.png)

**Figure 52:** Identification of Jerry's group memberships.

### 36.2 Findings

This confirmed that Jerry's account belonged to both the `jerry` group and the `docker` group.

## 37. Investigation of Docker Access

The purpose of this investigation was to determine whether the `jerry` account could access the Docker service and investigate whether its Docker group membership provided a potential path toward root-level access.

### 37.1 Examine Docker Containers

The following command was executed through the feedback script to list the available Docker containers.

```bash
sudo -u jerry /home/robin/project/feedback.sh
```

When prompted, the following input was entered:

```bash
docker ps -a
```

![Docker container investigation](image%2053.png)

**Figure 53:** Docker container enumeration using `docker ps -a`.

### 37.2 Findings

The command successfully displayed information about an existing Docker container named `suspicious_lamport`.

The container used the `alpine` image, had the command `/bin/sh`, and was in an exited state with exit code 0.

## 38. Docker Image Investigation

The purpose of this investigation was to identify the Docker images available on the BlueMoon target machine and determine whether they could be relevant to the final privilege-escalation stage.

### 38.1 List Available Docker Images

The following command was executed through the feedback script to display the available Docker images.

```bash
sudo -u jerry /home/robin/project/feedback.sh
```

When prompted, the following input was entered:

```bash
docker images
```

![Docker image investigation](image%2054.png)

**Figure 54:** Available Docker images on the BlueMoon target machine.

### 38.2 Findings

The investigation identified one locally available Docker image named `alpine` with the tag `latest`.

The image had an ID of `28f6e2705743` and a size of approximately 5.61 MB.

## 39. Docker Privilege Escalation and Root Flag Investigation

The purpose of this investigation was to investigate whether the Docker permissions associated with the `jerry` account could be used to access the root directory and retrieve the third hidden flag.

### 39.1 Retrieve the Root Flag

The following command was executed through the feedback script to access the root flag using the available Alpine Docker image.

```bash
sudo -u jerry /home/robin/project/feedback.sh
```

When prompted, the following Docker command was entered:

```bash
docker run --rm -v /:/host alpine cat /host/root/root.txt
```

![Docker privilege escalation and root flag](image%2055.png)

**Figure 55:** Docker privilege escalation and retrieval of the root flag.

### 39.2 Findings

The Docker command executed successfully and displayed the contents of `/root/root.txt`.

The output included the messages "Congratulations", "You Reached Root", and "Root-Flag", followed by the final flag value.

## 40. Conclusion

In conclusion, the vulnerability assessment conducted on the BlueMoon2021 target machine was successfully completed, with all three hidden flags retrieved. Throughout the investigation, various security assessment tools and techniques were used, including Nmap, Gobuster, FTP, Hydra, SSH, and Docker, to identify vulnerabilities and examine the security weaknesses present in the target system.

The assessment revealed several significant security weaknesses, including weak password security, insecure handling of user input, misconfigured sudo permissions, and excessive Docker group privileges. The weak password associated with the `robin` account allowed successful SSH authentication, leading to the discovery of the first flag. Further investigation identified a command execution vulnerability in the `feedback.sh` script, which enabled commands to be executed with the privileges of the `jerry` account and allowed the second flag to be retrieved. Finally, Jerry's membership in the Docker group enabled access to the host filesystem through a Docker container, resulting in the successful retrieval of the third flag from the root directory.

Overall, this assessment demonstrated how multiple security weaknesses can be combined to compromise different levels of a system. The findings highlight the importance of implementing strong password policies, validating user input, restricting sudo permissions, and managing privileged group memberships appropriately. By addressing these vulnerabilities, organizations can reduce the risk of unauthorized access, privilege escalation, and exposure of sensitive information.

This lab also provided valuable practical experience in vulnerability identification, exploitation, and security assessment within a controlled virtual environment.








