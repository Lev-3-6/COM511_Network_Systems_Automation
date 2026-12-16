[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 10

## Topics covered
- Introduction to GNS3 network simulation software.
- Using GNS3 to create and test virtual network topologies.
- Understanding the role of the GNS3 VM.
- Adding and configuring Cisco routers and Ethernet switches.
- Connecting network devices to an Ansible Network Automation appliance.
- Configuring Cisco router interfaces and IP addressing.
- Enabling SSH access on Cisco routers.
- Using Ansible to automate Cisco router configuration.
- Creating Ansible inventory files and configuration files.
- Writing and executing Ansible playbooks.
- Using the ios_config module to manage Cisco IOS configuration.
- Testing network connectivity and verifying configuration changes.



## Personal Notes and research following this session
GNS3 is network simulation software that allows users to build and test virtual network topologies. It can run virtual routers, switches and other network devices, allowing network configurations to be tested without requiring physical hardware.

I learned about the following technologies:
- GNS3: Used to create and simulate network topologies.
- Cisco IOS: The operating system used on Cisco networking devices.
- SSH: Provides secure remote access to network devices.
- Ansible: An automation tool used to configure and manage network infrastructure.
- Ansible inventory: Defines the network devices that Ansible manages and their connection details.
- Ansible configuration (ansible.cfg): Defines settings such as the inventory location and connection behaviour.
- Ansible playbooks: YAML files containing instructions that automate configuration tasks.
- ios_config module: Allows Ansible to manage configuration commands on Cisco IOS devices.
- network_cli: Allows Ansible to connect to network devices using their command-line interface over SSH.
Relevance to the Sirius Cybernetics proposal:

Ansible could be used to automate the configuration of Cisco routers and other network infrastructure across the company's central data centre and regional offices.

Instead of manually configuring every router, administrators could use Ansible playbooks to apply consistent configurations to multiple devices.

This would help Sirius Cybernetics reduce manual administration, improve configuration consistency and support the weekly opening of new regional offices.

Useful references:
- GNS3 official website
- GNS3 documentation
- Ansible network automation documentation
- Ansible Cisco IOS configuration module

## Exercises and results
#### Task 7 – Cisco Router Automation using GNS3 and Ansible
Setting up the GNS3 topology
- Installed and configured GNS3 and the GNS3 VM.
- Created a new project called COM511_Week10_Ansible_Cisco.
- Added a Cisco C7200 router, an Ethernet switch and a Network Automation appliance.
- Connected the router and Network Automation appliance to the Ethernet switch.

<img width="1045" height="537" alt="Screenshot 2026-12-16 124742" src="https://github.com/user-attachments/assets/c688148c-80fa-49d3-a2b0-ceb791730e4f" />
- Started all three devices and checked that they were running.

#### Configuring network connectivity

<img width="1313" height="263" alt="Screenshot 2026-12-16 130000" src="https://github.com/user-attachments/assets/fc8e9580-22c6-457e-b0cd-38bb5bc740d6" />
- Configured the Network Automation appliance interface with IP address 192.168.10.2/24.

<img width="1052" height="261" alt="Screenshot 2026-12-16 130319" src="https://github.com/user-attachments/assets/7f6f9184-709a-48f8-9fda-2ee30bd56800" />
- Configured the Cisco router FastEthernet0/0 interface with IP address 192.168.10.1/24.
- Enabled the router interface using no shutdown.

<img width="968" height="228" alt="Screenshot 2026-12-16 131102" src="https://github.com/user-attachments/assets/c8836a91-2e53-49b3-a559-01674648e1d0" />
- Tested connectivity by pinging the router from the Network Automation appliance.
Result: The router interface reached the up/up state, and the ping test completed successfully.

#### Configuring SSH access

<img width="892" height="420" alt="Screenshot 2026-12-16 130629" src="https://github.com/user-attachments/assets/1bb11587-71b2-4b21-b8c5-77f72ff1ffed" />
- Configured the router domain name as alpha.co.
- Created a local user account called ansible01.
- Configured the enable password.
- Enabled SSH version 2.
- Generated the RSA keys required for SSH.

<img width="890" height="307" alt="Screenshot 2026-12-16 130850" src="https://github.com/user-attachments/assets/59ce0a72-49c3-4f52-bf44-48719ca98cd3" />
- Configured the VTY lines to accept SSH connections and use local authentication.
- Tested SSH access from the Network Automation appliance.
Result: SSH access to the Cisco router was successful, allowing remote administration.

#### Configuring Ansible
<img width="950" height="135" alt="Screenshot 2026-12-16 131205" src="https://github.com/user-attachments/assets/9b130fa2-7025-46b6-965f-d606e0db8f24" />
Created an Ansible working directory:
/root/cisco

Created the following files:
1. hosts – contained the Cisco router IP address and connection settings.

<img width="902" height="330" alt="Screenshot 2026-12-16 132356" src="https://github.com/user-attachments/assets/b96bc4e0-97a3-4fdf-a975-ca3815dae3fe" />
2. ansible.cfg – configured the inventory location and Ansible connection settings.

<img width="717" height="497" alt="Screenshot 2026-12-16 132913" src="https://github.com/user-attachments/assets/0e036f69-14c9-49d0-9cd1-599087d55500" />
3. cisco.yml – contained the Ansible playbook for managing the router configuration.
Used the ios_config module to create a playbook that disabled the router's HTTP server.

#### Testing Ansible automation
<img width="978" height="576" alt="Screenshot 2026-12-16 133717" src="https://github.com/user-attachments/assets/3d0132e9-07e2-47b1-862f-c48ee01a7d84" />
- Ran the playbook using ansible-playbook.
- Confirmed that Ansible successfully connected to the router.
- Enabled the HTTP server manually on the Cisco router.
- Reran the Ansible playbook to disable HTTP automatically.

<img width="581" height="78" alt="Screenshot 2026-12-16 135025" src="https://github.com/user-attachments/assets/04291b3b-8042-4ae0-ad9b-f34576961e3b" />
- Modified the playbook to enable HTTP instead.
- Executed the updated playbook and checked the router's running configuration.
Result:

Both playbook executions completed successfully.

The Ansible output showed:
router1 : ok=1 changed=1 unreachable=0 failed=0

The router's running configuration was also checked to confirm that the HTTP server was enabled again after the second playbook execution.

This demonstrated that Ansible could remotely connect to a Cisco router and automatically apply configuration changes.*


## Summary of learning
Through this session, I learned how GNS3 can be used to simulate network infrastructure and how Ansible can automate the configuration of Cisco network devices.

I gained practical experience building a virtual network topology, configuring router interfaces, enabling SSH access and creating Ansible inventory and configuration files.

I also learned how to write and execute YAML playbooks using the ios_config module to change router configurations automatically.

The exercise demonstrated how network automation can reduce repetitive manual configuration and improve consistency across multiple devices.

These technologies could benefit Sirius Cybernetics by allowing administrators to automate router configuration across the central data centre and regional offices. Ansible could help standardise network configurations and make it easier to deploy new offices as the company expands.
