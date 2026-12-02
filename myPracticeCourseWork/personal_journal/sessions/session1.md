[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 1

## Topics covered
- Infrastructure as Code (IaC).
- Version control using Git and GitHub.
- Virtualisation using VirtualBox.
- Creating and managing virtual machines with Vagrant.
- Automated software installation using shell provisioning.
- Installing and running Apache on Ubuntu.


## Personal Notes and research following this session
- is it useful to automate server setup instead of installing everything manually
- It saves time because the same software and settings do not need to be installed manually on every server.
- It reduces the chance of making mistakes during installation.
- It makes it easier to repeat the same setup when new servers are needed.
  
- Vagrant help create consistent virtual machines
- Vagrant uses a Vagrantfile to store the virtual machine configuration.
- This means the same settings and installation steps can be used again to create another virtual machine.
- It helps make sure that virtual machines are set up in the same way.

reference to case study Sirius Cybernetics Corporation:
How could automated installation help Sirius Cybernetics Corporation when setting up new servers every week?
- Sirius needs to open a new regional office every week, so automation would help save time when preparing new servers.
- Software such as Apache can be installed automatically instead of requiring someone to install it manually each time.
- It would reduce the amount of manual work needed by the IT team and help keep server setups consistent across different offices.

## Exercises and results
#### Exercise 1.1 – GitHub setup

<img width="756" height="242" alt="image" src="https://github.com/user-attachments/assets/1ef95f24-15be-4504-b902-7742b4c84a43" />
Figure 1. logged into my GitHub account and forked the practical repository.

- Used my personal repository to keep track of my practical work.

#### Exercise 1.2 – Virtualisation and Vagrant

<img width="887" height="397" alt="Screenshot 2026-12-02 215415" src="https://github.com/user-attachments/assets/ba2a9512-6f43-441a-b09b-3f2343f3eb24" />
Figure 2. Used the Vagrantfile to configure the virtual machine.

<img width="406" height="118" alt="Screenshot 2026-12-02 215529" src="https://github.com/user-attachments/assets/03065548-e83b-4637-9ecf-55e515d5107c" />

Figure 3. Created an Ubuntu virtual machine using Vagrant and VirtualBox.


#### Exercise 1.3 – Vagrant networking and port forwarding
- Learned how to configure port forwarding in the Vagrantfile.

  <img width="910" height="723" alt="Screenshot 2026-12-02 214900" src="https://github.com/user-attachments/assets/642c49f8-fe73-4b26-8878-7165e309d616" />
Figure 4. Forwarded port 80 from the Ubuntu VM to port 8080 on my windows laptop.

- Tested the connection by opening http://127.0.0.1:8080 in my browser.

<img width="960" height="766" alt="Screenshot 2026-12-02 214834" src="https://github.com/user-attachments/assets/df86fa0d-6723-4192-adab-839b6b0146d4" />
Figure 5. The Apache default page loaded successfully.


#### Exercise 1.4 – Shell provisioning and Apache

<img width="915" height="436" alt="Screenshot 2026-12-02 131207" src="https://github.com/user-attachments/assets/ef9a1b47-35d6-48d8-9a41-351e1db4c3b9" /> 

Figure 6. Added shell provisioning commands to install Apache2 automatically.


<img width="662" height="81" alt="Screenshot 2026-12-02 131418" src="https://github.com/user-attachments/assets/8521cbce-2056-458b-8a13-66acb75bdfe0" /> 

Figure 7. Checked that Apache was running and enabled.


<img width="593" height="240" alt="Screenshot 2026-12-02 131409" src="https://github.com/user-attachments/assets/a5ebc88a-d249-4919-9713-0b2bf1dc0675" /> 

Figure 8. Tested the web server using curl.


## Summary of learning

Vagrant:
- vagrant can be used to create and manage virtual machines.
- it makes set up easier to set up virtual machines without having to configure everything manually.
- Uses vagrant file to define virtual machine settings.

Shell Provisioning :
- allows commands to run automatically when setting up a virtual machine.
- it was used to update Ubuntu and install Apache2.
- This means that I did not have to login into the VM and Install Apache manually everytime.

Apache :
- saves time as it does not need to be installed manually on every server,
- helps make sure that servers have the same software and configuration.
- reference to case study Sirius Cybernetics Corporation: useful for the company as it may need to set up new servers regularly.












