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




