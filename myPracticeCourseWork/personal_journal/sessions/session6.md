[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 6

## Topics covered
- Introduction to Docker Compose and multi-container applications.
- Using YAML files (compose.yaml / docker-compose.yml) to define and manage multiple containers.
- Building Docker images and running services using Docker Compose.
- Configuring container ports, environment variables, networks and volumes.
- Using pre-built Docker images from Docker Hub.
- Connecting applications to databases using Docker Compose.
- Using NGINX as a reverse proxy and load balancer.
- Introduction to TLS certificates and HTTPS.
- Introduction to the Awesome Compose GitHub repository and reusable application examples.

## Personal Notes and research following this session
Docker Compose is a tool used to define and manage applications made up of multiple Docker containers. Instead of manually creating and starting each container, services can be defined in a YAML configuration file and started together using docker compose up.

Each service can have its own image, ports, environment variables, volumes and network settings.

I learned that:
- Volumes allow data to persist beyond the lifetime of a container.
- Networks allow containers to communicate with each other.
- Environment variables allow configuration values to be supplied without changing the Compose file.
- NGINX can act as a reverse proxy and distribute incoming requests between multiple application containers.
- TLS provides encrypted HTTPS connections.
I also explored the official Docker Awesome Compose GitHub repository, which contains examples of multi-container applications.

Relevance to the Sirius Cybernetics proposal:
Docker Compose could be used to deploy and manage related services consistently across the company's infrastructure. For example, an application could use separate containers for its web server, database and reverse proxy. This would make deployment more repeatable and easier to maintain.

Useful references:
- Docker Compose documentation
- Docker Awesome Compose GitHub repository


## Exercises and results

#### Example 6-1 – Building an Apache image using Docker Compose
<img width="910" height="600" alt="Screenshot 2026-12-14 220521" src="https://github.com/user-attachments/assets/6a78f95b-9b2a-4e73-82dd-9e85c1162577" />
- Used Docker Compose to build a custom Apache Docker image.

<img width="913" height="232" alt="Screenshot 2026-12-14 220928" src="https://github.com/user-attachments/assets/46f81220-2e65-4d0c-828f-15ff99a1e77b" />
- Created and ran two Apache containers.
- Configured port mappings so that the containers could be accessed separately.

<img width="957" height="823" alt="Screenshot 2026-12-14 221054" src="https://github.com/user-attachments/assets/11f78bd6-cc5b-415c-a232-513b68b4105e" />
localhost:8081


<img width="945" height="825" alt="Screenshot 2026-12-14 221127" src="https://github.com/user-attachments/assets/a763920c-51fb-41ae-80a5-5b014daabdd6" />
localhost:8082

- Tested both containers through the browser using localhost:8081 and localhost:8082.
Result: Both Apache containers started successfully and displayed the Apache web page.

#### Example 6-2 – Using an existing Apache image

<img width="901" height="187" alt="Screenshot 2026-12-15 124739" src="https://github.com/user-attachments/assets/8e569362-ed6d-479b-b55e-94bf8593586d" />
- Used pre-built Apache images instead of building an image from scratch.
- Used an .env file to define the Apache image version.
- Mounted a local HTML directory into the containers using a volume.

<img width="787" height="747" alt="Screenshot 2026-12-15 124507" src="https://github.com/user-attachments/assets/d024f8d2-aefa-48d8-ad5b-bfaeee434e59" />
localhost:8081

<img width="832" height="747" alt="Screenshot 2026-12-15 124547" src="https://github.com/user-attachments/assets/31b8ce0a-7499-433e-a026-6d8349ab4b99" />
localhost:8082

- Accessed the example webpage through both containers.
Result: Both containers successfully displayed the shared HTML webpage.

#### Example 6-3 – WordPress and MariaDB
<img width="1771" height="98" alt="Screenshot 2026-12-15 131104" src="https://github.com/user-attachments/assets/b93042b4-d716-471e-9a7a-ebc7f7b0fe6c" />
- Deployed WordPress and MariaDB using Docker Compose.
- Configured a Docker network and persistent volumes.
<img width="955" height="540" alt="Screenshot 2026-12-15 130831" src="https://github.com/user-attachments/assets/b18a2048-01ca-49b2-ba72-6b82a334bdaa" />
- Accessed localhost:8011/wordpress webpage 
- Used WordPress CLI to automate the initial WordPress installation.
  
  <img width="1481" height="817" alt="Screenshot 2026-12-15 131007" src="https://github.com/user-attachments/assets/0dc08497-0191-446d-837b-ad5b37c11757" />
- Checked the WordPress homepage and administration login page.
Result: WordPress installed successfully, connected to MariaDB and displayed correctly in the browser.

#### Example 6-4 – NGINX load balancing and TLS
- Deployed three WordPress application containers.
- Configured MariaDB as the database service.
  
<img width="1907" height="203" alt="Screenshot 2026-12-15 134533" src="https://github.com/user-attachments/assets/bf9ac6ac-b27b-42f9-a306-78b46f8148c2" />
- Used NGINX as a reverse proxy and load balancer.
- Configured TLS using a self-signed certificate.

<img width="937" height="542" alt="Screenshot 2026-12-15 132836" src="https://github.com/user-attachments/assets/eb3f9994-ff56-4242-adfd-e7e2008416a3" />
- Tested the WordPress website over HTTPS.
Result: All three WordPress containers started successfully, and the website was accessible through NGINX using HTTPS. The browser displayed a certificate warning because the certificate was self-signed.

#### Exercise 6.2 – Docker Awesome Compose
- Cloned the official Docker Awesome Compose GitHub repository.
- Selected the nginx-flask-mysql example.
- Deployed the application using docker compose up -d.
- Checked the status of the containers.
- Confirmed that the MariaDB database was healthy and the Flask backend and NGINX proxy were running.

<img width="1792" height="71" alt="Screenshot 2026-12-15 134643" src="https://github.com/user-attachments/assets/4d4c0626-9be8-4653-8402-33b4262b83e3" />
- Tested the application using curl.exe http://localhost.
Result: The application deployed successfully and returned four blog post entries through the NGINX proxy.


## Summary of learning
Through this session, I learned how Docker Compose can manage multiple containers as part of one application. I gained practical experience building images, using existing images, configuring networks and volumes, connecting applications to databases and deploying services through YAML configuration files.

I also learned how NGINX can be used as a reverse proxy and load balancer, and how TLS can secure web traffic.

These exercises demonstrated how containerised applications can be deployed consistently and efficiently. This could benefit Sirius Cybernetics by allowing standardised application environments to be deployed across its data centre and regional offices, reducing manual configuration and making applications easier to manage.
