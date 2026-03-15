# tool
- whois, smartwhois, www.archive.org, waybackmachine
- nmap, zenmap
- fping, backtrack, hping

#
- footprinting, reconnaissance
- domain names, telephone numbers, authentication, access control lists, IP 
addresses, service, and presence of IDS
1. Acquire initial information (domain name).
2. Locate the network range (Nslookup, WHOIS).
3. Confirm active machines (ping).
4. Discover open ports or access points (port 
scanners).
5. Detect operating systems (telnet query).
6. Map the network
Google (www.google.com)
VitalRec.com (www.vitalrec.com)
Switchboard (www.switchboard.com )
Zabasearch.com (www.zabasearch.com)
USA.gov (www.usa.gov

# Network Scan
checking for live systems, checking 
for open ports, fingerprinting the operating system, scanning for 
vulnerabilities, and probing the network.

ACK scan:  A filtering device looks for
the SYN packet. If the attacked port returns an RST
packet, the port is unfiltered.

NULL scan: This technique only works on systems that follow the RFC 793 rules perfectly (like Linux, BSD, and macOS). Windows does not follow this specific rule and will send an RST for any NULL packet, whether the port is open or closed. Therefore, a NULL scan will tell you every single port on a Windows machine is "closed," even if they aren't.

OS Identification: Because Windows (and some printers or older Cisco gear) ignores the RFC 793 rule and sends an RST regardless of whether the port is open or closed, an attacker can use an XMAS scan to guess the Operating System.
If you get an RST for every port: It's likely a Windows machine.If some ports are silent: It's likely Linux/Unix.

UDP Scan (Closed Port): Instead of an RST, the target returns an ICMP "Port Unreachable" error (Type 3, Code 3).