# Kali Tools

## Information Gathering tools

### 1. NMap
High Level Summary
> Nmap (Network Mapper) is a powerful and widely used open-source tool for network exploration and security auditing.Nmap operates by sending packets to the target network and analyzing the responses to gather information about hosts, open ports, services running on those ports, and other details.

Recomendations
>This Tool is majorly used in port scanning and security audititng

Methodologies
>Its free utility tool available in kali linux

`nmap -sn 10.0.2.1`

The nmap -sn command is used for ping sweep scanning in the powerful network scanner Nmap.It tells Nmap to perform a quick scan to discover live hosts on a network without attempting to connect to any ports or services.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/b7eb23ee-c093-4c84-b341-909360626cad)

`nmap 10.0.2.1`

The nmap command is used for understanding the state and service of the ports under a specific ip adress.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/8511d120-08b8-4d50-97df-4a17a2a2b001)

`nmap -sV 10.0.2.1`

The nmap -sV command is used to perform service version detection during a port scan.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/66149f23-d881-4825-99e3-e19322dc8e1e)

`sudo nmap -O 10.0.2.1`
 
The nmap -O command is used for operating system detection during a network scan.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/5b0652b7-8cf8-48f6-98f3-3a2bccdf3320)

`sudo nmap amrita.edu -Pn -F --osscan-guess`

Here the -Pn command skips the host discovery, -F is for fast mode and --osscan-guess is for agressive os detection.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/f9d32d84-5f5e-4cad-8e31-ca345fe9efe0)

Service Enumeration
> N.A.

### 2. Netcat

High Level Summary
>Netcat, often abbreviated as "nc," is a versatile and powerful command-line networking tool used for various networking tasks it provides a simple yet effective way to read and write data across network connections using TCP or UDP protocols.

Recommendations
>Security Considerations: Be aware of the security implications when using Netcat, especially when dealing with remote connections.

>Be Cautious with Backdoors: While Netcat can be used for legitimate purposes, creating backdoors with it for unauthorized access is a security risk

>Firewall Settings: Check and adjust firewall settings as needed. Some operations with Netcat may require specific ports to be open, and modifying firewall rules may be necessary.

Methodologies
>Netcat is used for port scanning, file transfer, remote shell access, chat servers, port forwarding, banner grabbing, proxying.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/01608161-21f0-4c67-a77f-57b1d7a35286)

I was able to chat between two diffrent terminals using the loopback address in the same machine using netcat.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/ad23f6f6-0d73-494e-ae16-78d1673abbdf)

Different functions available in netcat.

Service Enumeration
> Use Netcat to connect to specific ports on a target machine and gather information about the services running on those ports.

>Example:` nc -v target_host target_port`

### 3. DMitry

High Level Summary
>DMitry is an open-source command-line tool designed for intelligence gathering during the reconnaissance phase of penetration testing or network assessments. It aims to collect as much information as possible about a target domain, including subdomains, IP addresses, network infrastructure, and more.

Recommendations
>Information Gathering Tool through which we can get all basic required information of it

Methodologies
>DMitry (Deepmagic Information Gathering Tool) is a reconnaissance tool designed for gathering intelligence about a target during network assessments or penetration testing.

`dmitry -i 8.8.8.8`

In this command the 'i' flag perform a whois lookup on the IP address of a host.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/e014ee83-0577-4844-ae49-c51b19181653)
![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/931140e3-1f96-4570-bc22-7c702aee2073)

`dmitry -w google.com`

Here the 'w' flag perform a whois lookup on the domain name of a host

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/75f02e69-ba1c-4fae-9468-33788e96c5a4)

`dmitry -s google.com`

Here the 's' flag Perform a search for possible subdomains

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/4d9179e5-6916-4646-9fb8-8e4a75dafed3)

`dmitry -e google.com`

Here the 'e' flag perform a search for possible email addresses

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/2d07fd18-e8de-45f6-9450-743b51f60550)

Service Enumeration
>By this we can get to know which all are live application running on the system

## Vulnerability Analysis Tools

### 1. Legion

High Level Summary
>Legion tool is a super-extensible and semi-automated network penetration testing framework.GUI with panels and a long list of options that allow pentesters to quickly find and exploit attack vectors on hosts. It has the feature of real-time auto-saving of project results and tasks. 

Recommendations
>Automatic detection of CVEs (Common Vulnerabilities and Exposures) and CPEs (Common Platform Enumeration).

Methedologies
>Its free utility tool available in kali linux which is GUI Based and also we can customize it.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/7475aafa-d75b-428c-a913-f453143e58c9)

we can use the ip address or url check the Vulnerability Analysis

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/beb20536-6259-4ac4-a04b-1b5d755214da)

Several tools will be used for information gathering and find out the cVe(Common Vulnerability and exposure of the url or ip address)

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/d17402d6-6c8a-463c-a602-28b3f9576280)

Host, Port and protocol of the url

Service Enumeration
>N.A.

Penetration
>We can get the information of open ports of host and many more options like auto detecting CVE

###  2. Lynis

High Level Summary
>Lynis is a widely used open-source security auditing tool for Unix and Linux-based systems. It is designed to perform system and security audits to identify potential vulnerabilities and configuration issues.

Recommendations
>Regularly run Lynis, address identified vulnerabilities and implement recommended hardening measures to ensure ongoing security compliance on your Linux system.

Methodologies
>Analyze the pentest report to identify high-priority vulnerabilities and misconfigurations flagged by the testers.

`lynis audit system --forensics --verbose`

Here the 'forensics' flag perform forensics on a running or mounted system and the 'verbose' flag gives a detailed output on screen.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/3bbefe67-49cf-42b9-9d1b-a4b0d1e08909)

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/5019b0d9-5436-4641-8698-f1dcdf9eb09a)

Lynis checks the system for security-related information, such as user accounts, system configurations, file permissions, and network settings. It identifies potential security risks and provides recommendations for improvement.

Service Enumaration
>N.A.

### 3. Nikito

High Level Summary
>Nikto is an open-source web server scanner which performs comprehensive tests against web servers for multiple items.Nikto can check for server configuration items such as the presence of multiple index files, HTTP server options, and will attempt to identify installed web servers and software.

Recommendations
>This Tool is majorly used in port scanning and security audititng

Methodologies
>Its free utility tool available in kali linux

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/9882804c-e156-49ae-adf2-51c79e467731)

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/473c8f14-4c4b-4130-b91f-3324260cced0)

Discovers Hosts, Scanning order and port specification, The detection of service or version and operating system, Scanning Ports.

Service Enumeration
>Nikto performs service enumeration by scanning web servers to identify open ports, extract banners for service identification, and assess configurations, aiding in the discovery of potential vulnerabilities and security risks.

Penetration
>We can get the information of open ports in that particular domain

## Web Application Analysis Tools

### 1. Burp Suite

High-Level Summary
>Burp Suite is a cybersecurity tool designed for web application security testing. It is help in finds bugs in the websites and is gui based tool.

Recommendations
>It is used to perform security testing in web application and also finding exploits in that surface.

Methodologies

* Proxy: Burp Suite acts as a proxy server between the user's browser and the target web application. It allows the user to intercept and modify the communication between the two, enabling the analysis and manipulation of HTTP requests and responses.
* Intruder: Burp Intruder is a powerful tool for performing automated attacks against web applications. It can be used to test the susceptibility of an application to different types of attacks, such as brute force and parameter tampering.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/33924c03-2742-4497-addf-f5b4b4c00693)

Using the proxy option with intercept turned on, we can intercept the http get request from the user and modify the request according to our need.

Service Enumeration
>N.A.

### 2. WPScan-(WordPress Scan)

High-Level Summary
>WordPress is known to have many flaws and vulnerabilities. WPScan will scan the WordPress website for its version, plugins, users and also has an in-built password cracker

Recommendations
>This is used specifically for Websites hosted on WordPress.

Methodologies
>Checking the version of WordPress used and associated vulnerabilities for that version.Checks for database dumps that may be openly accessible.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/d921567c-52d8-4db3-ade8-b53752a61e99)

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/fbf41c67-b54b-4670-b219-10dfd2669354)


Service Enumeration
>N.A.

### 3. WhatWeb

High-Level Summary
>WhatWeb identifies websites. It recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices.

Recommendations
>It scans website with aggression level set to 1 -v is for more readablility

Methodologies
>This tool can identify and recognize all the web technologies available on the target website. This tool can identify technologies used by websites such as blogging, content management system, all JavaScript libraries.

![image](https://github.com/RahulMMenon011/Cyber_Security/assets/140642506/5db3e388-4c4b-4133-a98d-d91a880c0b31)

Service Enumeration
>N.A.

Penetration
>WhatWeb is responsible for grabbing particular information from the target website. Whatweb works as an information-gathering tool and can identify all the email addresses, SQL errors, technology used in the website.


