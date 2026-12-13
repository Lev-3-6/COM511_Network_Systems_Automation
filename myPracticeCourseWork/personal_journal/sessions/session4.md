[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 4

## Topics covered
- PXE (Preboot Execution Environment) and network-based operating system installation.
- DHCP configuration to assign IP addresses to PXE clients.
- TFTP server configuration to provide boot files.
- NFS for sharing Ubuntu installation files across the network.
- Installing Ubuntu Server 24.04 through PXE booting.
- Ansible installation and configuration.
- SSH key-based authentication between the Ansible server and client.
- Automating Apache installation using an Ansible playbook.



## Personal Notes and research following this session
- Researched how PXE allows computers to boot from a network instead of relying on a locally connected installation USB.
- Looked at the roles of DHCP, TFTP and NFS during network booting.
- Learned that DHCP provides the client with network configuration, TFTP provides the boot files, and NFS shares the operating system installation files.
- Explored how Ansible can manage newly installed machines remotely.
- Investigated SSH public-key authentication and how it avoids entering a password for every connection.
- Considered how Ansible's authorized_key module could automate adding public keys to client machines.



## Exercises and results
#### Exercise 4.1 – PXE Boot and Ubuntu Installation
<img width="1387" height="685" alt="Screenshot 2026-12-12 102609" src="https://github.com/user-attachments/assets/6ee87c42-816d-403b-a1dd-037cfe0791d2" />
- Started the PXE server using Vagrant, Server provisioning

<img width="962" height="187" alt="Screenshot 2026-12-12 102525" src="https://github.com/user-attachments/assets/d8e8b443-6bd9-4b99-9aba-f86692a27ebb" />
DHCP

<img width="852" height="186" alt="Screenshot 2026-12-13 181940" src="https://github.com/user-attachments/assets/d3fd659f-6799-4a87-a6b0-c1855aee1fb3" />
Tftp

<img width="752" height="170" alt="Screenshot 2026-12-12 102726" src="https://github.com/user-attachments/assets/f6b82c4f-1c08-4bf3-8c15-d31e967fad42" />
Nfs

<img width="977" height="226" alt="Screenshot 2026-12-12 102754" src="https://github.com/user-attachments/assets/5bec51a4-0d47-46f2-9cc9-98e8f9d2bda8" />
Nginx
- Configured and checked DHCP, TFTP, NFS and Nginx services.

<img width="687" height="356" alt="Screenshot 2026-12-12 113657" src="https://github.com/user-attachments/assets/7cb4cf8e-8071-4a6d-bd7b-199a512fbf4a" />
- Checked the TFTP boot files

  <img width="648" height="265" alt="Screenshot 2026-12-12 113750" src="https://github.com/user-attachments/assets/80f8880f-8526-4216-9e4f-079f662a9be0" />
- Checked Ubuntu installation files shared through NFS.

  <img width="930" height="397" alt="Screenshot 2026-12-12 113926" src="https://github.com/user-attachments/assets/edd32282-4aeb-40a3-ba11-9e6bae2a0589" />
- Verified that the NFS directory could be mounted successfully.

  <img width="802" height="707" alt="Screenshot 2026-12-12 111908" src="https://github.com/user-attachments/assets/ee93b94b-7fec-43b1-9249-f56ae80fb8d5" />
- Started the client machine and accessed the PXE boot menu.
- Selected the NFS installation option.
- Successfully installed Ubuntu Server 24.04 on the client.

  <img width="375" height="121" alt="Screenshot 2026-12-13 131031" src="https://github.com/user-attachments/assets/52ddb493-124a-4198-80bc-0434a3937f33" />
- Booted into the installed Ubuntu system and checked its version.

#### Exercise 4.2 – Ansible and Apache Installation

What you completed:

<img width="956" height="168" alt="Screenshot 2026-12-13 133126" src="https://github.com/user-attachments/assets/ccbf59c1-71fb-41a8-af71-89efd0a29ad1" />
- Modified the PXE server's config/setup.sh script to install Ansible and create an Ansible user.

<img width="727" height="52" alt="Screenshot 2026-12-13 140206" src="https://github.com/user-attachments/assets/e60cc120-10a5-4512-af79-8007c3ea384a" />
- Generated an SSH key pair for the Ansible user with id ansible and SSH key file permissions.
  
- Transferred the public key to the Ubuntu client using ssh-copy-id.

<img width="956" height="410" alt="Screenshot 2026-12-13 143439" src="https://github.com/user-attachments/assets/2ec111d8-2de2-4b85-ab5f-254d3926572d" />
- Tested SSH access without entering the account password.
  
  <img width="1078" height="117" alt="Screenshot 2026-12-13 143942" src="https://github.com/user-attachments/assets/ea7b038a-2c3a-4927-bb95-a898f3d2687d" />
- Tested Ansible connectivity using the ping and was shown with pong.

<img width="1272" height="322" alt="Screenshot 2026-12-13 150826" src="https://github.com/user-attachments/assets/4a5a6411-14a1-4971-a8b0-0d7daab0580b" />
- Created an Ansible playbook called install-apache.yml.
- Ran the playbook against the Ubuntu client to update its package cache and install Apache.

<img width="836" height="217" alt="Screenshot 2026-12-13 150935" src="https://github.com/user-attachments/assets/b1bfe070-b72c-489b-ad07-3e9cd2ed5d3b" />
- Checked the Apache service and confirmed that it was active and running.

  
Relevance to the Sirius Cybernetics proposal
- PXE provisioning: PXE could allow Sirius Cybernetics to install operating systems automatically on new servers and machines when opening regional offices, reducing manual installation work.
- DHCP, TFTP and NFS: These services could support network-based provisioning by assigning IP addresses, providing boot files and sharing operating system installation files.
- Ansible automation: Ansible could configure newly installed servers consistently across the main data centre and regional offices.
- SSH key-based authentication: Secure SSH access would allow the central Ansible controller to manage remote servers without requiring administrators to enter passwords for every connection.
- Automated software installation: Ansible playbooks could install standard software, such as Apache, on new servers automatically, helping ensure consistent configurations.
- Scalability: These technologies could help Sirius Cybernetics deploy additional servers and regional office infrastructure more quickly as the company expands every week.
- Reduced administration: Automating operating system installation and software configuration could reduce repetitive manual tasks and the amount of time IT staff spend setting up new machines.

  
## Summary of learning
- Understood how PXE allows computers to boot and install an operating system over a network without needing a USB installation drive.
- Learned how DHCP, TFTP and NFS work together to support network-based operating system installation.
- Gained practical experience configuring and checking PXE server services.
- Learned how Ubuntu Server 24.04 can be installed on a client machine through PXE using NFS.
- Improved understanding of how Ansible can automate software installation and configuration on remote Linux machines.
- Learned how SSH public-key authentication allows an Ansible controller to connect securely to remote machines without repeatedly entering a password.
- Gained experience creating and running Ansible playbooks to install and manage software.
- Successfully automated Apache installation on the Ubuntu client and verified that the service was running.
- Understood the importance of network connectivity and DNS resolution when installing packages from online repositories.
- Identified how automated provisioning and configuration management could help Sirius Cybernetics deploy new regional office machines more efficiently and consistently.
