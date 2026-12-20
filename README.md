# Network-Incident-Capture-Report 
A SOC of a small university lab network (192.168.10.0/24) captured one hour of traffic through a network TAP placed on the core switch. The following is an incident analysis and report of the findings.
**Tool:** Wireshark
**Default gateway:** 192.168.10.1
**Internal DNS server:** 192.168.10.5
**Intranet web server:** 192.168.10.20

**PCAP File Hash:** 513c954b1f3b5090805f9f4eb38bc9213ab9bc044d791895045f0396127d4191

Three Incidents were found in the capture.

Incident 1. ARP Spoofing 
* Frame 343-418
* Filter: arp.src.hw_mac == 08:00:27:66:66:66

<img width="1050" height="746" alt="Screenshot 2026-12-05 181355" src="https://github.com/user-attachments/assets/7ca911a6-5921-4810-b2bb-a64316099434" />


Incident 2. TCP-SYN scan 
* Frame 773–971
* Filter: ip.addr == 192.168.10.66 && tcp

<img width="1894" height="1010" alt="Screenshot 2026-12-05 233951" src="https://github.com/user-attachments/assets/dc458c14-0ea5-4c85-8a7d-35ee3b64ba86" />


Incident 3. DNS Tunneling
* Frame 1170–1190
* Filter: DNS queries for `telemetry-cdn.net`

<img width="1453" height="508" alt="Screenshot 2026-12-06 191832" src="https://github.com/user-attachments/assets/bb2e0ad8-2052-4f53-b384-e1d8ac5864ed" />



