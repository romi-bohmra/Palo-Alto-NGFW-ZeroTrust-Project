# Next-Generation Firewall (NGFW) Configuration & Zero-Trust Implementation

## Project Overview
This project demonstrates the implementation of a Zero-Trust security architecture using a Palo Alto Next-Generation Firewall (NGFW). The objective was to design a segmented network topology and configure advanced security modules to protect enterprise assets from sophisticated exploits like MS17-010 (EternalBlue).

1. Network Topology
The environment was built using VMware Workstation Pro, featuring a multi-zone architecture to enforce strict traffic isolation:

2. Inside Zone: Windows 10 Host (Corporate Lan).

3. DMZ Zone: Windows 7 Host (Web/Telnet Services).

4. Kali Zone: Penetration testing environment for security validation.

## Key Security Implementations
1. Zero-Trust Policy Enforcement
Implemented a "Default Deny" stance where the Inside, Kali, and DMZ zones were prohibited from communicating until explicit, granular rules were defined.

2. Application-Aware Inspection (Layer 7)
    1. Feature-Specific Control: Configured rules to allow access to Facebook while specifically blocking Facebook Chat, demonstrating deep packet inspection beyond simple IP/Port filtering.
    2. URL Filtering: blocked access to known test-threat sites (testfire.net).

3. Threat Prevention Modules
    1. HTTPS Inspection: Applied SSL decryption rules to inspect encrypted traffic for hidden threats.
    2. Antivirus & Content Inspection: Configured the firewall to intercept and block the Eicar test virus during download attempts.
    3. Intrusion Prevention System (IPS): Leveraged the PANOS IPS module to detect and drop exploit signatures.

## Vulnerability Assessment & Mitigation

To validate the firewall's effectiveness, I conducted a live exploit simulation:
1. Exploitation: Used the Metasploit framework on Kali Linux to target the MS17-010 vulnerability on the DMZ host.
2. Validation: Demonstrated that a successful Meterpreter reverse TCP payload could be established when protections were disabled.
3. Remediation: Proved that by blocking the specific application signatures and enabling IPS, the attack was neutralized even if the underlying port (445) remained open.

## Tools & Technologies

Security: Palo Alto NGFW (PAN-OS), IPS, SSL Decryption, App-ID, Content-ID.

Testing: Kali Linux, Metasploit, Nmap, Wireshark.

Virtualization: VMware Workstation Pro, Windows 7/10 VMs.





Outside Zone: Bridged interface for secure internet egress.

