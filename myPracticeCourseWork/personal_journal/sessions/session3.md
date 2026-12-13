[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 3

## Topics covered
- DHCP (Dynamic Host Configuration Protocol).
- DNS (Domain Name System).
- Automating DHCP and DNS configuration using Ansible.
- Configuring dnsmasq to provide DHCP and DNS services.
- DHCP reservations using MAC addresses.
- Configuring DNS forwarding and local DNS records.
- Introduction to BIND (Berkeley Internet Name Domain) as an authoritative DNS server.



## Personal Notes and research following this session
- Ansible can automate the installation and configuration of network services across multiple Linux machines.
- dnsmasq can provide DHCP and DNS services from one server, making it suitable for smaller networks.
- DHCP reservations allow specific devices to receive consistent IP addresses based on their MAC addresses.
- DNS allows devices to access services using domain names instead of remembering IP addresses.
- BIND provides authoritative DNS services and supports forward and reverse DNS zones.

Relevance to the Sirius Cybernetics proposal:
- DHCP automation could help configure new regional offices when they are opened.
- DNS automation could provide consistent name resolution between regional offices and the main data centre.
- Ansible could deploy and maintain DHCP and DNS configurations across the company's infrastructure.
- BIND could be considered for centralised DNS management.

## Exercises and results
#### Exercise 3.1 – The example/project containing the Vagrant setup and practical notes.

#### Exercise 3.2 - Configure dnsmasq DHCP and DNS using Ansible, following example3-1.
- Used the Ansible playbook setup-dnsmasq-server.yml to install and configure dnsmasq.
<img width="1452" height="558" alt="Screenshot 2026-12-10 200053" src="https://github.com/user-attachments/assets/11c37480-be42-4476-ac37-ad330b348e6b" />

- Configured DHCP reservations for the Ubuntu virtual machines using their MAC addresses.
- Checked the dnsmasq service to confirm it was running.
<img width="1470" height="316" alt="Screenshot 2026-12-10 200221" src="https://github.com/user-attachments/assets/be514fb2-9485-4d63-bfec-d8a4bd78af20" />

- Checked the DHCP lease file to verify the assigned IP addresses.
<img width="923" height="146" alt="Screenshot 2026-12-10 201526" src="https://github.com/user-attachments/assets/654c5e9a-520a-4d2a-b902-164cfdbd3bfc" />

- Used setup-guest-dns.yml to configure DNS on the Ubuntu guest machines.
<img width="1915" height="572" alt="Screenshot 2026-12-10 204054" src="https://github.com/user-attachments/assets/9ffb340f-72ac-4999-be39-6c3d7ab7ae49" />
  
- Tested external and local DNS resolution.
  <img width="1697" height="351" alt="Screenshot 2026-12-10 201849" src="https://github.com/user-attachments/assets/d522cfac-2410-4f78-9327-c56f54b49750" />

#### Exercise 3.3 Configure a BIND DNS server using Ansible, following project-ansible3-2
What I attempted:
- Started the BIND DNS practical using project-ansible3-2.
- Identified the BIND server at 192.168.100.250.
- Investigated SSH connectivity between the Ansible controller and the BIND server.
- Checked the SSH service, network adapters and VirtualBox port forwarding.
Result:

The BIND practical remains incomplete because of an unresolved SSH connection/authentication issue. The BIND Ansible playbook was not successfully completed.

Further work: Investigate SSH key authentication and complete the BIND configuration and DNS testing.



## Summary of learning
- Learned how DHCP automatically allocates IP addresses to devices.
- Understood how MAC-based reservations provide consistent IP addressing.
- Learned how dnsmasq can provide both DHCP and DNS services.
- Improved understanding of how DNS resolves external domain names and local hostnames.
- Gained practical experience using Ansible playbooks to automate network service configuration.
- Learned how to verify network services using commands such as systemctl status, nslookup and by checking DHCP lease files.
- Identified the importance of SSH connectivity and authentication when managing remote servers through Ansible.
