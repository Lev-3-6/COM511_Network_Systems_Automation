[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 7

## Topics covered
- Introduction to network and infrastructure monitoring.
- Using OpenNMS to monitor network devices, servers and services.
- Understanding the role of OpenNMS Horizon and Minion.
- Discovering network devices using ICMP and SNMP.
- Monitoring device availability and collecting network information.
- Introduction to Ansible Semaphore as a web-based interface for managing Ansible automation.
- Managing Ansible projects, repositories and playbook templates through a web interface.
- Running and monitoring Ansible playbook executions.


## Personal Notes and research following this session
OpenNMS is a network monitoring platform that helps administrators monitor infrastructure, identify network devices and check whether services are available.

I learned about the following technologies:
- OpenNMS Horizon: The central monitoring platform used to manage and display monitoring information.
- OpenNMS Minion: Collects monitoring information from remote locations and communicates with the central OpenNMS system.
- ICMP: Used to check whether devices are reachable across a network.
- SNMP: Allows monitoring systems to collect information about network devices, including their status and performance.
- Ansible Semaphore: A web-based interface for managing and executing Ansible playbooks. It makes automation easier to manage without relying entirely on the command line.
Relevance to the Sirius Cybernetics proposal:

OpenNMS could be used to monitor the central data centre and regional offices from a central location. Minions could help collect monitoring information from remote offices.

ICMP and SNMP monitoring would help administrators identify unavailable devices and potential network problems.

Ansible Semaphore could provide a central interface for managing automation tasks, allowing administrators to execute and monitor configuration playbooks across the infrastructure.

Useful references:
- OpenNMS official website
- OpenNMS documentation
- Ansible Semaphore official website
- Ansible documentation


## Exercises and results
#### Exercise 7.1 – OpenNMS monitoring
<img width="1901" height="377" alt="Screenshot 2026-12-15 142011" src="https://github.com/user-attachments/assets/56f8c355-4df4-4f99-b630-ba691433cd3a" />
- Used Docker Compose to deploy the OpenNMS monitoring environment.
- Started the OpenNMS Horizon and Minion containers, along with the supporting database and SNMP test containers.
  
  <img width="1917" height="782" alt="Screenshot 2026-12-15 174130" src="https://github.com/user-attachments/assets/ef885b1e-f7bb-4446-85bb-c6e2e16d05f4" />
- Accessed the OpenNMS web interface through http://localhost:8980/opennms/.

<img width="1816" height="857" alt="Screenshot 2026-12-15 180004" src="https://github.com/user-attachments/assets/92818e04-d8d8-4b9b-b2ef-27b3bd635c3d" />
- Opened the Nodes section to view discovered network devices.
- Identified two SNMP test nodes: netsnmp_1_1 and netsnmp_1_2.

<img width="957" height="870" alt="Screenshot 2026-12-15 180155" src="https://github.com/user-attachments/assets/b2069d04-659f-425a-acf1-00c6a6140eae" />
- Opened the node details to examine their monitoring information.
- Checked the ICMP and SNMP monitoring results.

Result: 
OpenNMS deployed successfully, and the two SNMP test nodes were discovered. Their node details showed 100% ICMP and 100% SNMP availability.

The additional N001 discovery range was not successfully demonstrated during the exercise, so the practical work focused on the two discovered nodes on N000.

#### Exercise 7.2 – Ansible Semaphore
- Used Docker Compose to start the Ansible Semaphore environment.

<img width="842" height="927" alt="Screenshot 2026-12-15 181957" src="https://github.com/user-attachments/assets/fd5a325f-cc36-4e83-9173-3313f0ddabbe" />
- Accessed the Semaphore web interface through http://localhost:3001.
- Logged into the interface.

<img width="877" height="732" alt="Screenshot 2026-12-15 190414" src="https://github.com/user-attachments/assets/41d509a3-9c26-4acc-8d83-25e78c71db5a" />
- Successfully imported the COM511_Network_Systems_Automation project.


<img width="838" height="667" alt="Screenshot 2026-12-15 190428" src="https://github.com/user-attachments/assets/69c67188-7589-4f98-b2b8-41dae81d0f60" />
- Viewed the available playbook templates, including:
  - Install Apache
  - Install Apache with password
  - Load SSH password
  - Uninstall Apache
  - Uninstall Apache with password
- Attempted to execute the install-apache-with-pass template.
- Semaphore cloned the project repository and installed the required community.general Ansible collection.

Result:
The project and playbook templates were imported successfully. However, the playbook execution did not complete because Semaphore could not establish SSH connections to the target containers.

The execution output reported SSH connection timeouts for the target addresses 172.20.0.26 and 172.20.0.28.

This demonstrated the Semaphore interface and playbook management process, although successful remote execution was not achieved.



## Summary of learning
Through this session, I learned how infrastructure monitoring can help administrators maintain visibility of network devices and services. I gained practical experience deploying OpenNMS using Docker Compose and discovering network devices through ICMP and SNMP.

I also learned how Ansible Semaphore provides a graphical interface for managing automation projects and playbooks. I successfully imported an Ansible project and its templates, although I encountered SSH connectivity problems when attempting to execute a playbook.

These technologies could benefit Sirius Cybernetics by providing centralised monitoring of its data centre and regional offices. OpenNMS could help administrators identify network availability problems, while Ansible Semaphore could make automation tasks easier to manage and monitor.
