# ElevateLabs
Scan Your Local Network for Open Ports

Objective: Learn to discover open ports on devices in your local network to understand 
network exposure.

Tools:  Nmap (free), Wireshark (optional)
  nmap -sS 172.26.3.121/24
Starting Nmap 7.95 ( https://nmap.org ) at 2025-11-16 23:28 IST
Nmap scan report for 172.26.3.121
Host is up (0.0000070s latency).
All 1000 scanned ports on 172.26.3.121 are in ignored states.
Not shown: 1000 closed tcp ports (reset)

Nmap done: 256 IP addresses (1 host up) scanned in 11.04 seconds

┌──(kali㉿AsusTUFA15)-[/mnt/c/Users/K HRISHIKESH]
└─$ nmap -sS 172.26.15.255/24
Starting Nmap 7.95 ( https://nmap.org ) at 2025-11-16 23:29 IST
Nmap done: 256 IP addresses (0 hosts up) scanned in 10.72 seconds


 Interview Questions:
1. **What is an open port?**
   An open port is like an unlocked door on a computer. A program behind that port is actively listening for connections. If nothing is listening, it's closed. If something is blocking it, it’s filtered.

2. **How does Nmap perform a TCP SYN scan?**
   Nmap sends a SYN packet—the “hello” of the TCP handshake.
   If the target replies with **SYN-ACK**, the port is open. Nmap immediately sends an **RST** to avoid fully connecting.
   If the target replies with **RST**, the port is closed.
   No response or ICMP errors usually means filtered.
   It’s fast, quiet, and doesn’t complete the handshake.

3. **What risks are associated with open ports?**
   Every open port is a running service, and every service is potential attack surface. Vulnerable software, weak configurations, outdated versions, default creds, or misconfigurations can all be exploited. The more doors open, the more chances someone slips through.

4. **Explain the difference between TCP and UDP scanning.**
   TCP scans rely on predictable handshakes—responses make sense.
   UDP is chaos. No handshake, often no response at all.
   A closed UDP port usually sends an ICMP “port unreachable.”
   An open UDP port often stays silent, so scanning is slower and less reliable.

5. **How can open ports be secured?**
   Close what you don’t use.
   Lock down what you must keep open with firewalls, authentication, strong configs, patches, rate-limiting, network segmentation—basically shrink the attack surface and harden the rest.

6. **What is a firewall’s role regarding ports?**
   A firewall is the bouncer. It decides which ports get traffic, which don’t, and under what rules. It can allow, block, or log access, shaping the exposure of a system.

7. **What is a port scan and why do attackers perform it?**
   A port scan is a systematic check of which ports on a system are open, closed, or filtered. Attackers use it to map your doors—figure out what services you run, what versions, what weaknesses they can exploit. It's recon, the first step before an attack.

8. **How does Wireshark complement port scanning?**
   Nmap tells you *what* ports look open or closed.
   Wireshark shows you *how* the packets actually move.
   It captures and displays the SYNs, SYN-ACKs, resets, filters, drops—everything. It helps you verify scans, debug odd results, and understand the network conversation instead of just reading the summary.

 Outcome: :  Basic network reconnaissance ski ls; understanding network service exposure.
