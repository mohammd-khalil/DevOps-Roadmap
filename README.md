<h1 align="center"> DevOps Roadmap</h1>

<p align="center">
A complete roadmap to become a DevOps Engineer from beginner to advanced.
</p>
<p align="center">
  <img src="assets/devops-banner.jpeg" alt="DevOps Roadmap Banner" width="900"/>
</p>

<p align="center">


</p>

---
## DevOps Roadmap 2026

> This roadmap is maintained by [Mohamed Ahmed Khalil](https://github.com/mohammd-khalil).

## 1. Introduction

DevOps is not a set of tools. It is a way of working: developers and operations people collaborating, automating repetitive work, and getting fast feedback from every change. This roadmap takes a beginner with little or no prior Linux or DevOps knowledge and teaches them to explain and build a basic automated delivery workflow:

**source control → container image → CI pipeline → cloud infrastructure → Kubernetes deployment → GitOps → monitoring.**

- **Audience:** Beginners (assume little or no prior Linux/DevOps knowledge)
- **Duration:** 35 weeks
- **Focus:** This is a **DevOps-first** curriculum, not an AWS administration course. Cloud is introduced as an environment on which to practise delivery and operations. The focus stays on collaboration, automation, repeatability, deployment, reliability, security and feedback.

## 2. Levels

The roadmap is divided into 4 main levels, each level is divided into weeks and each week has a set of tasks to be completed.

1. [**Entry**](#entry): Good introduction to the field.
2. [**Beginner**](#beginner): Linux, networking, Git and scripting foundations.
3. [**Intermediate**](#intermediate): Containers, CI/CD, cloud and Infrastructure as Code.
4. [**Advanced**](#advanced): Kubernetes, packaging, GitOps, observability and end-to-end project


<a id="entry"></a>
## 2.1. Entry Level ( Week 1 )
It includes the following topics:

- What is DevOps?
In this stage, you understand what DevOps is, why automation, collaboration and feedback matter, and the high-level flow from code commit to production and monitoring.

<a id="beginner"></a>
## 2.2. Beginner Level

It includes the following topics:

- Linux Foundations
- Networking Foundations
- Git, GitHub and Scripting

| 📅 Phase | 📚 Topics | 📖 Resources | ✅ Tasks |
| --- | --- | --- | --- |
| Week 2 |  Linux, terminal and filesystem |  [Learn Linux in 3 hours — Dolfined](https://www.youtube.com/watch?v=nmAVyCWp_dg)<br> [Linux Server Course — freeCodeCamp](https://www.youtube.com/watch?v=WMy3OzvBWc0) | ➙ Install Ubuntu (WSL2, a virtual machine or an existing Linux environment). Create a directory structure for a fictional web application with at least 8 files across multiple folders. Copy, move, rename and inspect files using terminal commands only.<br>➙ Save the commands used in `commands.txt` and explain 10 of them. |
| Week 3 |  Users, permissions and processes |  Continue the Linux videos; focus on users, permissions and process sections. | ➙ Create two local users and a shared group (where permissions allow). Set permissions so group members can collaborate but other users cannot read the files. Run a long-lived process, identify it and stop it safely.<br>➙ Explain why using `sudo` for every command is a bad habit. |
| Week 4 |  Packages, services and logs |  Continue the Linux videos; focus on packages, services and logs. | ➙ Install Nginx on Ubuntu. Check its service status. Start, stop and restart it. Replace the default page with a simple custom HTML page. Inspect the service logs.<br>➙ Write a short troubleshooting note: how would you investigate if the page did not load? |
| Week 5 |  Linux administration checkpoint |  Continue the Linux videos. | ➙ Mini Linux server runbook: a script that checks disk usage and memory (`df -h`, `free -h`), a script or documented commands that check whether Nginx is active, a log-search example using `grep`, and a backup archive of the custom website directory.<br>➙ Write a `RUNBOOK.md` explaining how to start, stop, inspect and troubleshoot the service.<br>➙ Checkpoint 1: filesystem, permissions, processes, services and logs. |
| Week 6 |  Networking basics and IP addressing |  [Network Fundamentals — Eng. Mohamed Tanany (playlist)](https://www.youtube.com/playlist?list=PLLlr6jKKdyK1gZVw0uSObEHCrIWRHr9Z6) | ➙ Run `ip addr` and `ip route` (or platform equivalents). Identify the local IP, interface and default gateway. Classify the IP as private or public.<br>➙ Draw a simple diagram of the device, router and internet, and explain what a subnet mask tells you. |
| Week 7 |  DNS, ports and common protocols |  Continue the Networking playlist. | ➙ Use `nslookup` or `dig` to resolve 3 domains. Use `curl -I` to inspect response headers for a website. Identify the destination port for HTTP and HTTPS. Use `ss -tuln` to inspect listening ports on your machine.<br>➙ Draw the DNS → IP → TCP connection → HTTP request flow. |
| Week 8 |  Routing, firewalls and troubleshooting |  Continue the Networking playlist. | ➙ Create a local Nginx service. Test it locally with `curl`. Inspect its listening port. Stop the service and observe the difference.<br>➙ Create a decision tree for "website is unreachable". Do not expose a test service to the public internet for this task.<br>➙ Checkpoint 2: DNS, IP, ports, HTTP/HTTPS and a basic troubleshooting sequence. |
| Week 9 |  Git fundamentals |  [Git & GitHub — Code with Ramy](https://www.youtube.com/watch?v=BOjHTIQTt80) | ➙ Create a GitHub repository. Add the Week 5 runbook and scripts. Make at least 5 meaningful commits. Add a `.gitignore`. Edit the README to include setup and usage instructions.<br>➙ Confirm that no secrets or private keys are committed. |
| Week 10 |  Branches and team collaboration |  Continue the Git & GitHub video. | ➙ Create a feature branch. Make a change to the README or runbook. Open a Pull Request. Ask another member to review it. Resolve one intentionally created merge conflict. Merge the PR after review.<br>➙ PR link, reviewer feedback and a short conflict-resolution note. |
| Week 11 |  Bash scripting and task automation |  Linux videos for shell basics; Git & GitHub video for repository workflow. | ➙ Write a Bash script that prints date/time and hostname, reports disk and memory usage, checks whether Nginx is active, prints a clear PASS/FAIL status, and exits with a non-zero code if a required check fails. Include usage instructions in the README.<br>➙ Checkpoint 3: practical Git workflow and a working Bash script. |

In this stage, you can operate and troubleshoot a Linux machine, understand how applications and servers communicate, collaborate with Git, and automate basic operations with Bash.

<a id="intermediate"></a>
## 2.3. Intermediate Level

It includes the following topics:

- Containers with Docker
- CI/CD with GitHub Actions
- Cloud Foundations with AWS
- Infrastructure as Code and Configuration Management

| 📅 Phase | 📚 Topics | 📖 Resources | ✅ Tasks |
| --- | --- | --- | --- |
| Week 12 |  Why containers? Docker fundamentals |  [Docker for beginners — DolfinED (Arabic, 2:20:05)](https://youtu.be/3suEXkZI6Dc)<br> [Docker — Codographia (playlist)](https://www.youtube.com/watch?v=DFyPl2cZM2g&list=PLX1bW_GeBRhDkTf_jbdvBbkHs2LCWVeXZ&index=2) | ➙ Install Docker using the official installation path for your OS. Run an Nginx container. Map a host port to container port 80. Inspect logs and container status. Stop and remove the container.<br>➙ Document every command and explain image vs container. |
| Week 13 |  Dockerfiles and building images |  Docker resources. | ➙ Create a small HTML/CSS website. Write a Dockerfile based on Nginx. Copy the website into the correct web root. Build a versioned image. Run it with a port mapping.<br>➙ Add `.dockerignore` and document how to rebuild. |
| Week 14 |  Volumes, networks and environment variables |  Docker resources. | ➙ Run a database container using a named volume. Restart or recreate the container and verify that data persists. Create a user-defined Docker network. Connect a second container to the network.<br>➙ Document which data is persistent and where configuration is supplied. Use dummy credentials only; do not commit real secrets. |
| Week 15 |  Docker Compose and multi-container applications |  Docker resources. | ➙ Create a Compose project with a web service and a database. Configure a dedicated network and persistent database volume. Use an `.env.example` file for sample configuration.<br>➙ Add a README with startup, shutdown and troubleshooting commands. Ensure `.env` containing local credentials is ignored by Git.<br>➙ Checkpoint 4: a working multi-container application and an explanation of its network and volume design. |
| Week 16 |  CI/CD concepts and first GitHub Actions workflow |  [GitHub Actions Tutorial — TechWorld with Nana](https://youtu.be/R8_veQiYBjI) | ➙ Add a workflow under `.github/workflows/`. Trigger it on push and Pull Request. Include a simple validation step (for example, check that required files exist). Make a change and capture a successful run.<br>➙ Add a README section explaining when the workflow runs. |
| Week 17 |  Build and test automation |  Continue the GitHub Actions video. | ➙ Extend the Week 16 workflow. Add one automated check appropriate to the chosen app (unit test, lint, or static validation). Make the workflow fail intentionally, inspect the logs, then fix it. Upload a build artifact if the project produces one.<br>➙ Explain what blocks a Pull Request from passing. |
| Week 18 |  Build and publish Docker images |  GitHub Actions video and Docker resources. | ➙ Extend the project from Weeks 13–15. On a push to the main branch, build a Docker image. Tag it with the commit SHA. Publish it to a registry such as GitHub Container Registry (GHCR). Store credentials only in GitHub Secrets or use an appropriate short-lived identity mechanism.<br>➙ Add instructions for pulling and running the published image.<br>➙ Checkpoint 5: a Pull Request triggers checks; a merge triggers a successful image build and publication. |
| Week 19 |  Cloud concepts and AWS global infrastructure |  [AWS Cloud Practitioner CLF-C02 — Arabic (playlist)](https://www.youtube.com/playlist?list=PLZmPGUyBFvUqo76bXGnXq9EofsaV2d8K5) |  Create a one-page map grouping AWS services into compute, storage, networking, database, identity, monitoring and deployment.<br>➙ Explain regions vs Availability Zones. Write 5 cloud cost and security precautions. Do not create paid resources for this task. |
| Week 20 |  AWS IAM, EC2 and basic networking |  AWS Cloud Practitioner playlist. Linux and networking resources for revision. | ➙ Safe EC2 lab (only if an approved account is available): launch a small eligible instance only after checking current pricing and account limits. Apply a restrictive security group; do not open SSH to the whole internet if avoidable. Connect using SSH and inspect the server. Install Nginx and verify the service. Terminate the instance and remove associated resources when finished.<br>➙ If no safe AWS account is available, complete the same server setup locally in a VM and submit an AWS architecture diagram instead. |
| Week 21 |  AWS storage, monitoring and operational basics |  AWS Cloud Practitioner playlist. | ➙ Draw a basic architecture for a static website or small web app. Identify where compute, storage, network security and monitoring would fit.<br>➙ Explain what should be public and what should remain private. Add a rough cost-risk checklist; do not invent exact pricing. Optional: a small S3 lab only in the approved account, cleaned up afterwards.<br>➙ Checkpoint 6: explain a basic AWS architecture and identify security and cost risks. |
| Week 22 |  Terraform fundamentals |  [Terraform — Arabic](https://www.youtube.com/watch?v=Op5jZTQaUgo) | ➙ Install Terraform. Use a local provider or a safe practice provider approved by the instructor. Define at least one resource. Add variables and outputs. Run `fmt`, `validate` and `plan`. Apply only if the resource is safe and local/approved; then destroy it.<br>➙ Explain the role of state. Do not commit state files containing sensitive data; use `.gitignore`. |
| Week 23 |  Terraform on AWS |  Terraform video and AWS playlist. | ➙ Use only the instructor-approved AWS sandbox/account. Configure credentials using an approved profile or role; never place keys in `.tf` files. Create one small, low-cost resource selected by the instructor. Run `terraform plan` and explain the proposed changes before applying. Destroy the resource after evidence is collected.<br>➙ If no account is available, write the configuration and submit a plan using a safe mock/local workflow. |
| Week 24 |  Terraform structure, modules and collaboration |  Terraform video. | ➙ Split the previous Terraform project into logical files. Create one small reusable module. Add a README explaining inputs and outputs. Add `.gitignore` for state, local overrides and sensitive files.<br>➙ Open a Pull Request for review. Do not set up a production remote backend as a beginner exercise. |
| Week 25 |  Ansible fundamentals |  [Ansible — Arabic](https://www.youtube.com/watch?v=OTV31UiSmy4) | ➙ Create an inventory for a local VM or approved lab server. Write a playbook that installs Nginx and ensures the service is running. Run it twice and compare the results. Add a task that copies a custom HTML page.<br>➙ Document how to run the playbook. |
| Week 26 |  Ansible roles and end-to-end server setup |  Ansible and Terraform videos. | ➙ Refactor the Week 25 playbook into an Ansible role. Use a variable for the website title or package choice. Use a handler to restart/reload Nginx only when configuration changes. Add a verification step.<br>➙ Document how the role could be used after a Terraform-created server becomes available.<br>➙ Checkpoint 7: explain the difference between Terraform and Ansible and demonstrate a repeatable server configuration. |

In this stage, you can package and run a multi-container application, build and test automatically on every change, safely use basic AWS infrastructure, provision infrastructure and configure machines reproducibly.

<a id="advanced"></a>
## 2.4. Advanced Level

It includes the following topics:

- Kubernetes Foundations
- Kubernetes Packaging and GitOps
- Observability and Graduation

| 📅 Phase | 📚 Topics | 📖 Resources | ✅ Tasks |
| --- | --- | --- | --- |
| Week 27 |  Kubernetes architecture and first deployment |  [Kubernetes fundamentals — Codographia (playlist)](https://www.youtube.com/watch?v=jTggu1HiKyY&list=PLX1bW_GeBRhDCHijCrMO5F-oHg52rRBpl) | ➙ Set up Minikube or Kind. Deploy a simple container image using a YAML manifest. Inspect Pods and Deployments. View logs and describe the Pod. Delete and recreate the deployment.<br>➙ Document the difference between a Pod and a Deployment. |
| Week 28 |  Services, configuration and storage |  Continue the Kubernetes fundamentals playlist. | ➙ Deploy an app and expose it using a Service. Move non-sensitive configuration into a ConfigMap. Create a Secret using dummy values only. Verify that the application receives the expected configuration.<br>➙ Document how to inspect endpoints and logs. Do not commit real secrets or cluster credentials. |
| Week 29 |  Application operations and troubleshooting |  Continue the Kubernetes fundamentals playlist. | ➙ Add resource requests/limits and health probes to an app. Perform an image update. Roll back to the previous version. Intentionally create one safe failure (for example, an incorrect image tag). Diagnose it using events and logs, then fix it.<br>➙ Write a short incident report: symptom, evidence, root cause and resolution. |
| Week 30 |  Kubernetes configuration and practical review |  Continue the Kubernetes fundamentals playlist. | ➙ Deploy an application with at least two components if feasible (for example, frontend and API). Use separate Deployments and Services. Organize resources in a namespace. Add configuration using ConfigMaps. Scale one Deployment and observe the change.<br>➙ Document the architecture and commands used.<br>➙ Checkpoint 8: a working local Kubernetes application and troubleshooting of one intentional failure. |
| Week 31 |  Helm |  [Helm Mini Course (playlist)](https://www.youtube.com/watch?v=x77NzZxj670&list=PLSwo-wAGP1b8svO5fbAr7ko2Buz6GuH1g&index=2) | ➙ Create or start from a simple Helm chart. Move image, replica count and service configuration into `values.yaml`. Render templates locally and inspect the output. Install the chart in the local cluster. Change a value and upgrade the release. Roll back or uninstall cleanly. |
| Week 32 |  Kustomize and Kubernetes development workflows |  [Kustomize, Tilt and Kluctl — DevOps Directive (chapters 4:14–5:25)](https://www.youtube.com/watch?v=2T86xAtR6Fo&t=17184s) | ➙ Take the Week 30 manifests. Create a Kustomize base. Create a `dev` overlay with a smaller replica count and development settings. Create a second overlay with different non-secret configuration. Render both overlays and compare the output.<br>➙ Write a short comparison: when would you choose Helm and when Kustomize? Optional exploration: follow the assigned Tilt or Kluctl section and document one useful feature. Do not require all three tools to be mastered. |
| Week 33 |  GitOps and Argo CD |  [Argo CD — TechWorld with Nana](https://www.youtube.com/watch?v=MeU5_k9ssrs) | ➙ Install Argo CD in a local cluster by following the instructor's approved guide. Create a Git repository containing the Kubernetes manifests or Helm chart. Configure an Argo CD Application pointing to that repository. Sync the application. Change a replica count in Git and observe reconciliation.<br>➙ Document what happens when the live cluster differs from Git. Keep credentials and admin passwords out of the repository.<br>➙ Checkpoint 9: explain GitOps and demonstrate an application reconciled from Git. |
| Week 34 |  Prometheus, Grafana and observability |  [Prometheus & Grafana — Prometheus FULL Course](https://www.youtube.com/watch?v=zZcxdWJ_tRc) | ➙ Deploy a sample application and a suitable metrics endpoint/exporter in a local environment. Configure Prometheus to scrape metrics. Connect Grafana to Prometheus. Create a dashboard with at least 3 useful panels. Create one simple alert or document an alert rule.<br>➙ Include a short note explaining what action an operator should take when the alert fires. |
| Week 35 |  Graduation project demo and review |  All project-related resources. | ➙ Graduation project: a small web application deployed through an automated pipeline to a local Kubernetes cluster. Required: source code in GitHub, branch and Pull Request workflow, Dockerfile and container image, GitHub Actions pipeline that runs checks and builds the image, Kubernetes manifests, Helm chart or Kustomize configuration, Argo CD GitOps deployment, Prometheus and Grafana monitoring, README and architecture diagram, and security basics (no committed secrets, sensible permissions, documented configuration).<br>➙ Demo: 5–7 minutes per team during the session, followed by questions. If the number of teams is large, use a separate demo day or recorded demos. |

In this stage, you can deploy and operate a containerized application on Kubernetes, package releases and reconcile deployments from Git, monitor a service, and present an end-to-end workflow.

> More to be added and we will try to update this roadmap with the latest resources.

---

## 3. Definition of success for the season

By the end of Week 35, a successful member should be able to:

- Use Linux to inspect and operate a basic server.
- Explain basic networking and troubleshoot common connectivity issues.
- Collaborate through Git branches and Pull Requests.
- Write simple Bash automation.
- Build and run Docker images and multi-container applications.
- Create a basic CI pipeline with GitHub Actions.
- Explain core AWS concepts and perform a controlled introductory lab.
- Provision simple infrastructure with Terraform.
- Configure a Linux machine with Ansible.
- Deploy and troubleshoot an application on local Kubernetes.
- Package an application using Helm or Kustomize.
- Explain and demonstrate a basic Argo CD GitOps workflow.
- Build a basic Prometheus/Grafana monitoring setup.
- Present a documented end-to-end project and explain the decisions made.

**The graduation standard is not "watched all the videos". It is "can explain, reproduce, troubleshoot and document the workflow".**

---

If you need to ask any questions or clarifications for some topic, don't hesitate to ask us:

- [Mohamed Ahmed Khalil](https://github.com/mohammd-khalil): DevOps circle **Head**.

A special thanks goes out to all the contributors who supported the creation of this roadmap and the preparation of its tasks.
