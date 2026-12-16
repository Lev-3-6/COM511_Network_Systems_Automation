[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 8

## Topics covered
- Introduction to Kubernetes and container orchestration.
- Understanding the role of Kubernetes in managing containerised applications.
- Deploying applications using Kubernetes Deployments.
- Understanding Pods, ReplicaSets, Services and Namespaces.
- Using kubectl to manage and monitor Kubernetes resources.
- Exposing applications using Kubernetes Services.
- Understanding LoadBalancer services and port forwarding.
- Scaling applications by increasing the number of replicas.
- Configuring applications using ConfigMaps.
- Understanding self-healing and automatic replacement of failed Pods.


## Personal Notes and research following this session
Kubernetes is a container orchestration platform used to deploy, manage and scale containerised applications. It automates tasks such as starting containers, maintaining the required number of application replicas and replacing failed Pods.

I learned about the following components:
- Pods: The smallest deployable units in Kubernetes. They contain one or more containers.
- Deployments: Manage application Pods and ensure the desired number of replicas are running.
- ReplicaSets: Maintain the required number of Pod replicas.
- Services: Provide a stable way to access applications running inside a Kubernetes cluster.
- Namespaces: Organise and separate Kubernetes resources within a cluster.
- ConfigMaps: Store configuration data separately from application container images.
- kubectl: The command-line tool used to communicate with and manage a Kubernetes cluster.
I also learned about self-healing. If a Pod is deleted or fails, Kubernetes can automatically create a replacement to maintain the desired number of replicas.

Relevance to the Sirius Cybernetics proposal:

Kubernetes could be used to manage containerised applications across the company's infrastructure. Deployments and replicas would help maintain application availability, while Services would provide consistent access to applications.

ConfigMaps could also help maintain consistent application configuration across environments.

However, Kubernetes would introduce additional management complexity, so it would need to be justified against the scale and requirements of the company's self-hosted infrastructure.

Useful references:
- Kubernetes concepts and overview
- Kubernetes Deployments
- Kubernetes Services
- Kubectl documentation

## Exercises and results
#### Exercise 8.1 – Deploying an NGINX application
- Enabled Kubernetes through Docker Desktop.

<img width="1300" height="137" alt="Screenshot 2026-12-15 194043" src="https://github.com/user-attachments/assets/9e6dc3b4-9b6f-48ff-a924-fc47bf4f9ca1" />
- Used kubectl cluster-info to confirm that the Kubernetes control plane was running.

<img width="1136" height="266" alt="Screenshot 2026-12-15 194305" src="https://github.com/user-attachments/assets/4bdc69a1-68aa-4db8-9536-66047b910627" />
- Created an NGINX Deployment using the command:
  kubectl create deployment nginx --image=nginx
- Used kubectl get all to view the Kubernetes resources.
- Used kubectl describe pod to inspect the Pod details.

<img width="715" height="866" alt="Screenshot 2026-12-15 194423" src="https://github.com/user-attachments/assets/55f5fefb-8ee1-4c5a-95c0-bfd972ac6240" />
- Checked the application logs.
- Exposed the NGINX Deployment using a LoadBalancer Service.

<img width="877" height="466" alt="Screenshot 2026-12-15 194629" src="https://github.com/user-attachments/assets/afaa1c2e-0349-4d29-8e0c-532c5312a3c0" />
- Accessed the NGINX welcome page through the browser.
- Deleted the running Pod to test Kubernetes self-healing.
Result:

The NGINX Pod started successfully and displayed the default NGINX welcome page in the browser.

When the Pod was deleted, Kubernetes automatically created a replacement through its ReplicaSet. The replacement Pod reached the Running state, demonstrating Kubernetes self-healing.

#### Exercise 8.2 – Deploying a Kubernetes application
- Used the lecturer's Kubernetes example project.
- Examined the Dockerfile and application configuration.

<img width="916" height="485" alt="Screenshot 2026-12-15 195549" src="https://github.com/user-attachments/assets/e93eaa69-eaa2-452a-9f11-4a69e7b64cda" />
- Built a local Docker image named k8s-demo-app:latest.
- Tested the application locally before deploying it to Kubernetes.
- Created a Kubernetes namespace called k8s-demo.
- Applied the ConfigMap containing application configuration.
- Created a local deployment configuration and set the image pull policy to IfNotPresent.
- Deployed the application using Kubernetes.
- Checked that all three application Pods reached the Running state.
- Created a LoadBalancer Service to expose the application.
- Used port forwarding with the command:
  kubectl port-forward service/k8s-demo-service 8080:80 -n k8s-demo

  <img width="910" height="947" alt="Screenshot 2026-12-15 205025" src="https://github.com/user-attachments/assets/ee92819f-07d8-4a05-81cb-ea55210ecc01" />
- Accessed the application through http://localhost:8080.

<img width="811" height="218" alt="Screenshot 2026-12-15 205127" src="https://github.com/user-attachments/assets/23ff8802-6f59-4a9d-908e-c638028f645e" />
- Scaled the Deployment from three to five replicas.
- Checked that all five Pods were running successfully.
Result:
The application was successfully built and deployed to Kubernetes. All three initial Pods reached the Running state, and the application was accessible through the browser using port forwarding.

I then scaled the Deployment to five replicas and confirmed that all five Pods were running successfully.

After completing the exercise, I deleted the k8s-demo namespace to clean up the resources.


## Summary of learning
Through this session, I learned how Kubernetes manages and orchestrates containerised applications. I gained practical experience creating Deployments, managing Pods, exposing applications through Services and inspecting resources using kubectl.

The exercises also helped me understand Kubernetes self-healing and scaling. I demonstrated how Kubernetes automatically replaced a deleted Pod and how an application Deployment could be scaled from three to five replicas.

These technologies could benefit Sirius Cybernetics by helping manage containerised applications consistently and improving application availability. Kubernetes could also support future expansion as the company introduces additional regional offices and services.
