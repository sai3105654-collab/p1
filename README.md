Nmap Network Scanning
Network scanning is the process of discovering devices on a network and identifying the open ports and services running on them. It provides a basic understanding of the network structure and helps in mapping devices as well as identifying potential vulnerabilities in running services.

In this project, I used Nmap, an open-source tool, to scan my network.
COMMAND USED:nmap -sS 10.69.24.0/24
Explanation of Flags
-sS: Performs a SYN scan (also called a half-open or stealth scan). Instead of completing the full TCP three-way handshake, Nmap sends a SYN packet first. If a SYN-ACK is received in response, it does not send the final ACK, avoiding a full connection.<img width="769" height="498" alt="image" src="https://github.com/user-attachments/assets/49cdf3ed-0755-4d0a-826c-6d70b9b04a9a" />

opened ports and common services running 
53→ DNS server
135 → Windows RPC
139 → NetBIOS file/printer sharing
445 → SMB/CIFS file sharing
