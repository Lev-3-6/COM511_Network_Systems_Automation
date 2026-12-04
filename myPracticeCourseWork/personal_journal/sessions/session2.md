[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 2

## Topics covered
- Automated server provisioning using Vagrant.
- Shell provisioning to install and configure software automatically.
- Differences between Ubuntu and Rocky Linux.
- Linux package managers (`apt-get` and `yum`).
- Installing and configuring Apache web servers.
- Shared folders between the host computer and virtual machines.
- Introduction to Ansible for server automation.
- SSH connections and key-based authentication.



## Personal Notes and research following this session
- Vagrant can automatically configure a virtual machine using provisioning scripts.
- Ubuntu uses `apt-get` to install packages, whereas Rocky Linux uses `yum`.
- Apache is called `apache2` on Ubuntu and `httpd` on Rocky Linux.
- Vagrant uses shared folders to make files on the host computer accessible inside the virtual machine through `/vagrant`.
- Ansible can be used to manage and configure multiple servers remotely.
- SSH keys allow secure connections between machines without entering a password each time.


## Exercises and results
#### Exercise 2.1 – Vagrant provisioning
- Inspected the Ubuntu 24.04 and Rocky Linux 9.6 Vagrantfiles.
- Compared the provisioning commands used by both operating systems.
- Started the Ubuntu virtual machine using `vagrant up`.
- Checked the Apache service using `systemctl status apache2`.
- Confirmed that Apache was active and running.
  <img width="902" height="413" alt="Screenshot 2026-12-02 233359" src="https://github.com/user-attachments/assets/6a506e0b-215f-46e6-acae-c470b9087a9d" />

- Initially received a 404 error because the shared folder was not mounted correctly.
- Used `vagrant reload` to restart the VM and restore access to the shared folder.
- Ran `vagrant provision` again to copy `examplewebpage.html` into `/var/www/html/`.
- Tested the webpage using curl and received `HTTP/1.1 200 OK`.
- Opened the webpage successfully through the browser using port 8081.
  <img width="882" height="746" alt="Screenshot 2026-12-03 164512" src="https://github.com/user-attachments/assets/70d4cb9c-9956-4253-950e-8443f9c53c22" />


  
- Started the Rocky Linux 9.6 virtual machine using Vagrant.
- Checked the Apache `httpd` service and confirmed it was running.
- Checked that `examplewebpage.html` was copied into `/var/www/html/`.
- Tested the webpage using curl and received `HTTP/1.1 200 OK`.
- Successfully accessed the webpage through the browser using port 8082.

#### Exercise 2.2 – Checking IP addresses and SSH connections
- Used ip addr to check the network interfaces on all three virtual machines.
- Confirmed that each VM had a NAT interface and a private network interface.
- Verified the private IP addresses:
  Ansible Controller: 192.168.56.10
  <img width="925" height="616" alt="Screenshot 2026-12-03 175326" src="https://github.com/user-attachments/assets/6f71b0b1-14ab-471e-91fd-77d289a8dca0" />

  Ubuntu 1: 192.168.56.20
  <img width="947" height="625" alt="Screenshot 2026-12-03 175350" src="https://github.com/user-attachments/assets/1a18367e-dfde-42be-af5e-333e8c1e859e" />

  Rocky 1: 192.168.56.30
  <img width="933" height="645" alt="Screenshot 2026-12-03 175420" src="https://github.com/user-attachments/assets/9af580f6-f939-499b-b79b-c5e83c20983f" />

- Tested password-based SSH authentication from Rocky Linux to Ubuntu 1.
  <img width="935" height="867" alt="Screenshot 2026-12-03 180045" src="https://github.com/user-attachments/assets/7971bc00-b85b-43b5-bf39-1755a939c296" />

- Tested SSH key authentication from the Ansible Controller and Rocky Linux to Ubuntu
  <img width="925" height="605" alt="Screenshot 2026-12-03 192633" src="https://github.com/user-attachments/assets/3efc4e3c-9a51-43bb-a0c5-db2495fe7494" />

  <img width="945" height="632" alt="Screenshot 2026-12-03 193146 png 2" src="https://github.com/user-attachments/assets/0a6e5637-5596-495a-8f78-ffb6ed2ca95d" />


- Initially encountered an error in libcrypto when trying to use the SSH private key.
- Investigated the issue and found that the SSH key-generation script had Windows line endings.
- Corrected the script's line endings, generated a new SSH key pair and updated the keys on the virtual machines.
- Successfully connected using SSH key authentication.

####  Exercise 2.3 – Using Ansible commands
- Inspected the Ansible project files, including the inventory files and Ansible configuration.
- Used the Ansible ping module to test connectivity between the Ansible Controller and the other virtual machines.
- Tested SSH key authentication using inventory.ini.
- Tested password authentication using inventory2.ini.
- Initially encountered SSH host-key verification errors.
- Accepted the host keys and used StrictHostKeyChecking=no as a workaround for the password-authentication test.
- Successfully received SUCCESS and pong responses from all three virtual machines.
  <img width="931" height="1001" alt="Screenshot 2026-12-03 194110" src="https://github.com/user-attachments/assets/86fb1432-9165-46c8-a858-9219d3fea730" />


#### Exercise 2.4 – Running Ansible playbooks
- Inspected the different Ansible playbooks and the role-based folder structure.
- Ran playbook-facts-anddebug.yml to check the operating system family of each virtual machine.
  <img width="1521" height="902" alt="Screenshot 2026-12-03 200256" src="https://github.com/user-attachments/assets/39368a74-6ecb-4233-bd6d-61ae264c97d3" />

- Confirmed that the Ansible Controller and Ubuntu 1 use Debian, while Rocky 1 uses RedHat.
  <img width="841" height="637" alt="Screenshot 2026-12-03 200238" src="https://github.com/user-attachments/assets/cb16d3a7-1945-44fa-851c-9ef7e0d3e6b8" />

- Ran playbook-ubuntu-apache.yml to install and start Apache on Ubuntu 1.
- Confirmed that the default Apache webpage loaded successfully.
- Found that examplewebpage.html was not copied by the Ubuntu playbook, resulting in a 404 error.
- Checked /var/www/html/ and found that only index.html was present.
- Inspected and ran playbook-rocky-apache.yml to install Apache on Rocky Linux.
- Confirmed that the playbook started the Apache service, enabled HTTP and HTTPS in the firewall and copied the example webpage.
- Inspected the installApache role and its main.yml, Debian.yml and Rhel.yml files.
- Learned how Ansible uses operating system facts and conditional statements to select the correct tasks.
- Ran playbook-all-apache.yml to install and configure Apache on all three virtual machines.
- Confirmed that Ansible selected the Debian tasks for the Controller and Ubuntu, and the RedHat tasks for Rocky Linux.
- The combined playbook successfully copied examplewebpage.html to all three machines.
- The final playbook recap showed failed=0 and unreachable=0 for all three machines.
  <img width="1430" height="890" alt="Screenshot 2026-12-03 203357" src="https://github.com/user-attachments/assets/e5bc131b-674e-4342-8047-ede9b7c01b98" />



## Summary of learning
- Learned how Vagrant can automatically install and configure software when creating virtual machines.
- Understood the differences between Ubuntu and Rocky Linux when installing and managing Apache.
- Learned how shared folders allow files to be transferred between the host computer and virtual machines.
- Gained experience checking IP addresses and testing SSH connections using passwords and SSH keys.
- Learned how Ansible inventories identify remote machines and how the ping module checks connectivity.
- Gained experience running Ansible playbooks to install and configure software on multiple machines.
- Understood how Ansible facts and conditional tasks allow one role to work with different Linux distributions.
- Learned how to troubleshoot issues such as incorrect shared-folder mounts, SSH key errors and host-key verification problems.
- Overall, I learned how server provisioning and configuration can be automated instead of setting up each machine manually.
