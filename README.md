# Network-Incident-Capture-Report 
A SOC of a small university lab network (192.168.10.0/24) captured one hour of traffic through a network TAP placed on the core switch. The following is an incident analysis and report of the findings.
<br>
<br>
**Tool:** Wireshark <br> 
**Default gateway:** 192.168.10.1 <br>
**Internal DNS server:** 192.168.10.5 <br>
**Intranet web server:** 192.168.10.20 <br>
<br>
**PCAP File Hash:** 513c954b1f3b5090805f9f4eb38bc9213ab9bc044d791895045f0396127d4191
<br>
<br>
<br>
Three Incidents were found in the capture:
<br>
<br>
## Incident 1. ARP Spoofing 
* Frame 343-418
* Filter: arp.src.hw_mac == 08:00:27:66:66:66
<br>
<img width="1919" height="1030" alt="Screenshot 2026-12-20 202626" src="https://github.com/user-attachments/assets/98cc480c-42fe-45bb-991e-ab0e3682b89c" />
<br>
<br>
## Incident 2. TCP-SYN scan 
* Frame 773–971
* Filter: ip.addr == 192.168.10.66 && tcp
<br>
<img width="1919" height="1034" alt="Screenshot 2026-12-20 202707" src="https://github.com/user-attachments/assets/e1de0fd2-57da-4a45-89f9-ca6e85982c0b" />
<br>
<br>
## Incident 3. DNS Tunneling
* Frame 1170–1190
* Filter: dns.qry.name contains "telemetry-cdn.net"
<br>
<img width="1919" height="1025" alt="Screenshot 2026-12-20 202755" src="https://github.com/user-attachments/assets/167badc2-b8ac-4491-971a-82573ecadfd5" />
<br>
<br>
