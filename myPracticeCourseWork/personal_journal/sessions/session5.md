[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 5

## Topics covered
- Introduction to containerisation and Docker.
- Differences between virtual machines and containers.
- Advantages of containers, including speed, efficiency and consistency.
- Docker images and containers.
- Docker Hub and downloading images.
- Docker commands for creating, running, stopping, restarting and removing containers.
- Dockerfiles and building custom images.
- Port mapping to access services running inside containers.
- Docker Desktop on Windows.
- Installing and using Docker inside an Ubuntu VirtualBox VM.
- Introduction to Docker Compose and Kubernetes for container orchestration.

## Personal Notes and research following this session
Technologies covered in this session that relate to the Sirius Cybernetics proposal:
- Docker: Provides containerisation, allowing applications and their dependencies to run in isolated environments.
- Docker images: Reusable templates used to create containers. This helps maintain consistent software installations.
- Dockerfiles: Allow images to be built automatically using instructions such as installing packages and exposing ports.
- Docker Desktop: Provides a graphical interface for managing Docker containers and images on Windows.
- Docker Compose: Can manage applications made up of multiple containers.
- Kubernetes: Can orchestrate containers across multiple machines, particularly for larger deployments.

Relevance to Sirius Cybernetics:
- Docker could help deploy consistent applications across central servers and regional offices.
- Reusable images could reduce repeated manual software installation.
- Containers could improve resource efficiency compared with running a separate virtual machine for every application.
- Dockerfiles could automate application setup and help ensure consistent configurations.
- Docker Compose could help manage applications that require multiple containers.
Docker could help Sirius Cybernetics deploy applications consistently across its data centre and regional offices. Using reusable images and Dockerfiles would reduce manual configuration, save deployment time and make it easier to manage software as the company expands.


## Exercises and results
#### Exercise 5.1 – Docker Desktop on Windows
<img width="522" height="57" alt="image" src="https://github.com/user-attachments/assets/c10d6b03-1a2b-464d-ab9a-ccb879adf7c8" />
- Checked Docker installation using docker --version.
- Downloaded and ran an Ubuntu 22.04 Docker image.

<img width="920" height="887" alt="Screenshot 2026-12-14 193509" src="https://github.com/user-attachments/assets/51361420-3578-4968-b6da-512c782542a5" />
- Updated packages and installed networking tools (net-tools and iputils-ping).

<img width="881" height="437" alt="Screenshot 2026-12-14 193650" src="https://github.com/user-attachments/assets/ed678694-35f1-446d-b800-f70428699817" />
- Used ifconfig to view the container's IP address.

<img width="978" height="162" alt="Screenshot 2026-12-14 193750" src="https://github.com/user-attachments/assets/be474de1-5cd4-4b28-ac38-c93241e1b2b5" />
- Used route -n to view the container's routing table.

<img width="782" height="241" alt="Screenshot 2026-12-14 194004" src="https://github.com/user-attachments/assets/30fbc7ac-92f6-4b00-8fa3-0546546dc587" />
- Tested connectivity to the Docker gateway using ping.

<img width="1210" height="112" alt="Screenshot 2026-12-14 194318" src="https://github.com/user-attachments/assets/6ec9f4f1-7e3c-4eca-bfb1-93c9dd3244f0" />
- Started a detached container and managed it using docker ps, docker exec, docker stop and docker start.
  
  <img width="947" height="755" alt="Screenshot 2026-12-14 195112" src="https://github.com/user-attachments/assets/57d66aae-a47b-4fc7-ba2e-475c284da1ed" />
- Created an Apache container and accessed its webpage through http://localhost:8081/.

<img width="836" height="968" alt="Screenshot 2026-12-14 194911" src="https://github.com/user-attachments/assets/fd6c7084-ab55-4d6e-8904-d9e8220b0bd4" />
- Created a Dockerfile and built a custom image called my-apache.

<img width="1747" height="127" alt="Screenshot 2026-12-14 195947" src="https://github.com/user-attachments/assets/5868542d-0be4-4f79-b3d6-0b67b376abd1" />
- Started two Apache containers from the same image using ports 8081 and 8082.

  <img width="557" height="103" alt="image" src="https://github.com/user-attachments/assets/04ce0ad3-a70b-4812-8643-5c47e1930267" />
- Practised stopping, restarting and removing containers.

#### Exercise 5.2 – Docker on Linux using Vagrant
- Started the Ubuntu Docker host using Vagrant.

<img width="985" height="557" alt="Screenshot 2026-12-14 203034" src="https://github.com/user-attachments/assets/f6903608-7afa-406d-87f6-65337a2b7a29" />
- Connected to the VM using vagrant ssh.

<img width="790" height="105" alt="Screenshot 2026-12-14 203126" src="https://github.com/user-attachments/assets/f55ef663-a19a-4692-8ce3-215216cb47e7" />
- Navigated to the Docker Apache example directory.

<img width="1043" height="493" alt="Screenshot 2026-12-14 203840" src="https://github.com/user-attachments/assets/25a842e2-ea64-471b-a7ce-c27c0fb31c9b" />
- Built the my-apache image inside Ubuntu using docker build.
  
- Started an Apache container using docker run.

<img width="1758" height="87" alt="Screenshot 2026-12-14 204135" src="https://github.com/user-attachments/assets/06b54aed-0233-4d1e-80ca-c7697a7cba78" />
- Checked the running container using docker ps.

<img width="930" height="747" alt="Screenshot 2026-12-14 204423" src="https://github.com/user-attachments/assets/6855a4ee-5fb6-4c18-80ad-c4b2bb8cb9f8" />
- Accessed the Apache default webpage from the Windows browser using http://192.168.56.10:8081/.

- Stopped and removed the Apache container using docker kill and docker rm.

  <img width="922" height="115" alt="Screenshot 2026-12-14 204652" src="https://github.com/user-attachments/assets/215c11d1-f714-4d6f-833b-21910b460300" />
- Checked that the Docker image remained available using docker images.

  
## Summary of learning
- Learned the difference between virtual machines and containers.
- Understood that containers share the host operating system kernel and use fewer resources than full virtual machines.
- Learned how Docker images are used to create containers.
- Practised managing containers using Docker commands.
- Learned how Dockerfiles automate image creation.
- Successfully deployed Apache inside Docker containers.
- Understood how port mapping allows services inside containers to be accessed externally.
- Learned that Docker can be used on Windows through Docker Desktop and inside Linux virtual machines.
