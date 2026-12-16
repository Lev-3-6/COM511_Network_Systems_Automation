[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 9

## Topics covered
- Introduction to network firewalls and network security.
- Understanding OPNsense as an open-source firewall and routing platform.
- Configuring WAN and LAN network interfaces.
- Understanding Certificate Authorities (CAs) and digital certificates.
- Creating server and client certificates for VPN connections.
- Introduction to OpenVPN and remote-access VPNs.
- Configuring VPN users and authentication.
- Understanding VPN tunnels and encrypted communication.
- Exporting VPN client configuration files.
- Testing and monitoring VPN connections.

## Personal Notes and research following this session
OPNsense is an open-source firewall and routing platform that can be used to protect networks and manage network traffic. It provides a web-based interface for configuring firewall rules, network interfaces and VPN services.

I learned about the following technologies:
- Firewall: Controls incoming and outgoing network traffic based on security rules.
- WAN: The external network interface connecting to an outside network.
- LAN: The internal network interface connecting devices within a local network.
- Certificate Authority (CA): Issues and manages digital certificates used to establish trust.
- Digital certificates: Help verify the identity of VPN servers and clients.
- OpenVPN: A VPN technology that creates encrypted connections between remote users and private networks.
- VPN tunnel: An encrypted connection that allows remote devices to communicate securely with another network.
Relevance to the Sirius Cybernetics proposal:

OPNsense and OpenVPN could help secure connections between regional offices and the central data centre.

Employees and administrators could use VPN connections to access internal services securely when working remotely. Digital certificates would help authenticate VPN connections and establish trust between clients and the VPN server.

For Sirius Cybernetics, a VPN would be important because each new regional office needs secure connectivity to the main office without exposing internal services directly to the internet.

Useful references:
- OPNsense official website
- OPNsense documentation
- OpenVPN community resources
- OpenVPN Connect documentation


## Exercises and results
Exercise 9.1 – Configuring OPNsense and OpenVPN
- Started the OPNsense virtual machine using Vagrant.

<img width="1887" height="972" alt="Screenshot 2026-12-15 210818" src="https://github.com/user-attachments/assets/de6f5c43-1440-4efe-92e9-1b42f4dc4902" />
- Accessed the OPNsense web interface through https://192.168.56.56/.
- Logged into the firewall administration interface.
- Checked the WAN and LAN network interfaces.
- Confirmed that the WAN interface received an address through DHCP and the LAN interface used 192.168.56.56/24.
- Created a Certificate Authority called SSL VPN CA.

<img width="1083" height="401" alt="Screenshot 2026-12-15 213017" src="https://github.com/user-attachments/assets/b3a797d5-75d9-405b-86e6-f02a87e8a046" />
- Generated a server certificate called SSLVPN Server Certificate.

<img width="932" height="498" alt="Screenshot 2026-12-15 221404" src="https://github.com/user-attachments/assets/882c6540-7c58-4093-9dac-327bcb66920c" />
- Created a VPN user called vpnuser.
- Generated a client certificate for the VPN user.

<img width="897" height="502" alt="Screenshot 2026-12-15 220814" src="https://github.com/user-attachments/assets/554280b1-57b2-44c6-8c11-debe4e935f55" />
- Configured an OpenVPN server instance with the description Sirius Road Warrior VPN.
- Configured the VPN to use UDP and port 1194.
- Configured the VPN tunnel network as 10.8.0.0/24.
- Set the local network to 192.168.56.0/24.
- Exported the client configuration files.

<img width="490" height="842" alt="Screenshot 2026-12-15 225810" src="https://github.com/user-attachments/assets/3c0c5dc7-6b75-4f61-95ab-1d57c2790e58" />
- Imported the client configuration into OpenVPN Connect.

<img width="490" height="842" alt="Screenshot 2026-12-15 225810" src="https://github.com/user-attachments/assets/4b429c22-2f21-4c7d-bb13-67300c1f833c" />
- Connected to the VPN and checked the connection status.
Result:

The OPNsense firewall and OpenVPN server were configured successfully.

<img width="781" height="357" alt="Screenshot 2026-12-15 225921" src="https://github.com/user-attachments/assets/dd6f7591-071a-4dc3-8d9d-4d8db1609b47" />
The VPN client connected successfully, and OpenVPN Connect displayed the status Securely Connected. The traffic graph showed activity, and a ping test to the OPNsense LAN address 192.168.56.56 was successful.

This demonstrated that a remote client could establish an authenticated VPN connection to the internal network.

The exercise focused on a road-warrior remote-access VPN. A site-to-site VPN between two separate office networks was not configured.

## Summary of learning
Through this session, I learned how firewalls and VPNs can be used to protect network infrastructure and provide secure remote access. I gained practical experience configuring OPNsense interfaces, creating certificate authorities and certificates, setting up an OpenVPN server and connecting a client using OpenVPN Connect.

I also learned why certificates and authentication are important for establishing trusted VPN connections.

These technologies could benefit Sirius Cybernetics by providing secure communication between remote employees, regional offices and the central data centre. A VPN would help protect sensitive company information while allowing authorised users to access internal resources securely.
