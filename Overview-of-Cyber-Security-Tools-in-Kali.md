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



