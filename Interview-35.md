# **Hatch – Azure Administrator Interview Preparation**

## **Section 1: Azure PaaS and App Service Deployment**

### **1. Can you walk me through your current roles and responsibilities in your organization?**

**Answer to speak:**

"In my current organization, I work as a DevOps Engineer, primarily responsible for Azure infrastructure management, automation, CI/CD implementation, and application deployment support.

My responsibilities are divided into a few major areas.

First, I work on Azure infrastructure provisioning and management using Terraform. This includes managing resources such as Virtual Machines, Virtual Networks, NSGs, Storage Accounts, Key Vaults, and App Services.

Second, I work on CI/CD pipelines using Azure DevOps. I help development teams automate application builds, deployments, environment-specific configurations, and release processes.

Third, I support containerized applications running on AKS. My responsibilities include managing Kubernetes deployments, namespaces, node pools, scaling, troubleshooting pod failures, and coordinating with application teams.

I also work on monitoring and operational activities using Azure Monitor, Log Analytics, Prometheus, and Grafana.

Apart from implementation, I handle production issues, infrastructure troubleshooting, deployment failures, access management, and continuous improvement activities.

My overall focus is to make infrastructure reliable, deployments automated, and application environments stable across Dev, QA, and Production."

### **2. Which Azure PaaS services have you worked on?**

**Answer to speak:**

"I have worked with several Azure PaaS services, mainly to support application hosting, integration, monitoring, and secure application delivery.

Some of the key services include:

1. **Azure App Service:** For hosting web applications and APIs without managing the underlying virtual machines.
2. **Azure Storage Account:** For storing application files, logs, backups, and other unstructured data.
3. **Azure Key Vault:** For securely managing secrets, certificates, and application credentials.
4. **Azure SQL Database:** For managed relational database services.
5. **Azure Application Insights:** For application performance monitoring, exception tracking, and request analysis.
6. **Azure API Management:** For managing and securing APIs, including authentication, rate limiting, and policies.
7. **Azure Monitor and Log Analytics:** For centralized monitoring, log collection, and troubleshooting.

My responsibility is not limited to creating these resources. I also work on their configuration, access management, monitoring, security integration, and automation through Infrastructure as Code."

### **3. What is your specific experience with Azure App Services—did you set up the infrastructure or also assist developers with code deployments?**

**Answer to speak:**

"My involvement with Azure App Services covers both infrastructure provisioning and application deployment support.

From the infrastructure side, I work on creating App Service Plans and Web Apps, configuring runtime stacks, deployment settings, managed identities, networking, environment variables, and Key Vault integrations.

From the application deployment side, I coordinate with developers to understand the application build requirements and configure the CI/CD pipeline accordingly.

For example, if a team develops a Python FastAPI backend or a React application, I help configure the appropriate build process and deployment method.

I also configure deployment slots where required, application settings, health checks, and monitoring.

So, my role is to provide the deployment infrastructure and automation, while developers remain responsible for application code and application-level functionality."

### **4. How do you deploy application code to Azure App Services?**

**Answer to speak:**

"I generally use Azure DevOps CI/CD pipelines to deploy application code to Azure App Services.

The process starts with the developer committing code into the repository.

In the build stage, the pipeline checks out the source code, installs dependencies, executes unit tests, and generates the application build artifact.

For example, for a .NET application, we generate a publish package, while for a React application, we generate the production build using npm.

Once the build is successful, the artifact is published.

In the deployment stage, the release pipeline downloads that artifact and deploys it to the target Azure App Service.

Depending on the application and deployment strategy, I use methods such as:

- Azure App Service deployment task.
- Azure CLI.
- ZIP deployment.
- Run From Package.

I also configure environment-specific application settings, connection strings, and Key Vault references.

After deployment, I perform basic validation using the application URL, health endpoint, deployment logs, and Application Insights.

For production deployments, I prefer using deployment slots to minimize downtime and reduce deployment risk."

### **5. When deploying a new version or bug fix to an existing App Service, what approach do you follow across your environments (Dev, Quality, Production)?**

**Answer to speak:**

"I follow a controlled promotion strategy across Dev, QA, and Production environments.

First, the developer commits the code changes into the source repository.

The CI pipeline builds the application, executes unit tests, and generates a versioned artifact.

That same artifact is promoted across environments rather than rebuilding different packages for each environment.

In the Dev environment, we deploy the artifact and perform initial functional validation.

After successful validation, the same artifact is promoted to QA, where the testing team performs integration, regression, and acceptance testing.

Once QA approval is received, we promote the artifact to Production through a controlled release pipeline.

For Production, I prefer using a deployment slot-based strategy. We deploy the new version to the staging slot, validate it, and then perform a slot swap with the production slot.

I also ensure that production-specific configurations, secrets, and connection strings are properly maintained.

This approach provides consistency, traceability, and controlled releases across environments."

### **6. Does your pipeline directly push code and overwrite the existing running application?**

**Answer to speak:**

"That depends on the deployment strategy configured in the pipeline.

In a traditional ZIP deployment directly to the production App Service, the deployment updates the existing application content. Depending on the deployment method and application configuration, the application may experience a restart or temporary disruption.

However, I don't prefer deploying directly to the live production environment when availability is critical.

Instead, I prefer using deployment slots.

The pipeline first deploys the new application package to the staging slot. We validate the application, and once everything is working correctly, we swap the staging slot with production.

This way, we minimize downtime and reduce the risk of exposing an untested version to production users."

### **7. If a newly deployed version fails or has issues in production after overwriting, how do you execute a rollback to the previous working version?**

**Answer to speak:**

"My rollback approach depends on the deployment strategy.

If we are using deployment slots, rollback is relatively straightforward.

For example, suppose we deployed version 2.0 to the staging slot and swapped it with production, but after the swap, we started observing application errors.

In that situation, we can perform another swap to restore the previous production version, provided the previous version is still available in the other slot.

If we are using direct deployment without slots, I maintain versioned build artifacts in Azure DevOps.

I identify the last known stable artifact and redeploy that artifact to the production App Service using the release pipeline.

After rollback, I validate the application health, check Application Insights for exceptions, review application logs, and confirm that the service is functioning normally.

I also investigate the root cause before attempting another deployment.

My preference is to use deployment slots and maintain immutable, versioned artifacts so that rollback is predictable and quick."

### **8. Have you heard of or used Deployment Slots in Azure App Services to perform zero-downtime deployments and slot swaps?**

**Answer to speak:**

"Yes, I am familiar with Azure App Service Deployment Slots, and I consider them a very useful feature for controlled production deployments.

For example, suppose we have a production App Service and a staging slot.

Instead of deploying the new application version directly to production, we deploy it to the staging slot.

We then validate the application, execute smoke tests, check application health, and verify that the required configurations are correct.

Once validation is successful, we perform a slot swap.

During the swap, Azure routes production traffic to the application running in the staging slot, while the previous production application moves to the staging slot.

This significantly reduces deployment downtime.

Another important point is that certain application settings can be configured as deployment-slot settings. These remain associated with their respective slots during a swap.

For example, environment-specific database connection strings should be configured carefully as slot-specific settings.

One important clarification is that slot swaps help achieve near-zero-downtime deployments, but they do not guarantee zero downtime in every application scenario. Database schema compatibility, application initialization, health checks, and external dependencies must also be considered."

Interview tip

For questions 4–8, remember this sequence:

**Source Code Repository**

**Azure DevOps – Build & Test**

**Versioned Build Artifact**

**Dev → QA → Production Staging Slot**

**Smoke Testing & Validation**

**Production Slot Swap**

If issues occur: swap back or redeploy the last known stable artifact.

## **Section 2: Terraform – Configuration Drift and State Management**

### **9. What causes Terraform configuration drift?**

**Answer to speak:**

"Terraform configuration drift happens when the actual infrastructure deployed in Azure becomes different from what is defined in our Terraform configuration or recorded in the Terraform state file.

There are several reasons why this can happen.

For example:

- Someone manually modifies a resource through the Azure Portal.
- An administrator changes an NSG rule or VM configuration using Azure CLI or PowerShell.
- Another automation process modifies an existing resource.
- A resource is deleted or changed outside Terraform.
- Configuration changes are made without updating the corresponding Terraform code.

For example, suppose my Terraform configuration defines an NSG rule allowing traffic on a particular port, but someone manually changes that rule through the Azure Portal.

Now the actual Azure configuration differs from my Terraform configuration.

This is configuration drift.

To manage it, I regularly execute Terraform plan, review the differences, understand whether the changes are intentional, and then either update the Terraform code or reconcile the infrastructure with the desired configuration."

### **10. How does Terraform react during terraform plan when manual portal modifications or resource overlaps exist?**

**Answer to speak:**

"When I execute terraform plan, Terraform refreshes its knowledge of the managed resources by querying the actual infrastructure, unless refresh is disabled.

It then compares the refreshed state with the desired configuration defined in the .tf files.

If someone has manually modified an existing Azure resource through the Portal, Terraform can identify that difference.

Based on the configuration, it may propose an update to bring the resource back to the desired state.

For example, if someone manually changes the VM size from Standard_D2s_v5 to Standard_D4s_v5, but my Terraform code still specifies Standard_D2s_v5, Terraform may propose changing it back.

However, when there are resource overlaps, such as the same Azure resource being managed through multiple Terraform resource addresses or conflicting configurations, the situation is more complicated.

Terraform may report conflicts, inconsistent state, or unexpected changes.

I investigate the ownership of the resource, verify the Terraform state, and ensure that each infrastructure resource has a clear owner.

I never blindly execute terraform apply without reviewing the plan, especially in production."

### **11. What is the difference between terraform plan and terraform refresh?**

**Answer to speak:**

"Both commands are related to comparing Terraform's state with the actual infrastructure, but they serve different purposes.

Terraform plan is used to preview the changes Terraform intends to make before applying them.

It refreshes the state information by querying the actual infrastructure and compares three things: the Terraform configuration, the existing state, and the real infrastructure.

It then displays whether resources need to be created, updated, or destroyed.

Terraform refresh, on the other hand, was traditionally used to update the Terraform state file based on the actual infrastructure without modifying the infrastructure itself.

However, in modern Terraform versions, the standalone terraform refresh command is deprecated because it can update the state in ways that may be risky.

The recommended approach is:

`terraform plan -refresh-only`

This allows us to review changes to the state before applying them using:

`terraform apply -refresh-only`

So, in my regular workflow, I primarily use terraform plan for reviewing infrastructure changes and refresh-only mode when I specifically need to reconcile the state with the real infrastructure."

### **12. If no code changes have been made in your .tf files, what information does running terraform refresh provide?**

**Answer to speak:**

"Even if there are no changes in my Terraform configuration files, running a refresh operation can still provide useful information about the actual infrastructure.

Terraform connects to the configured Azure resources and reads their current properties.

For example, suppose I have an Azure VM managed through Terraform.

My Terraform code defines the VM size, but someone manually changes the VM size through the Azure Portal.

When I run a refresh operation, Terraform reads the current VM configuration and updates the corresponding state information.

It does not modify the actual Azure resource.

One important distinction is that the traditional terraform refresh command updates the state directly, whereas I prefer using terraform plan -refresh-only first so that I can review the proposed state changes.

After refreshing, a normal terraform plan can identify whether the actual infrastructure still differs from the desired configuration."

**Remember these three commands**

| Command                         | Purpose                                      |
| ------------------------------- | -------------------------------------------- |
| `terraform plan`                | Preview infrastructure changes               |
| `terraform plan -refresh-only`  | Preview state reconciliation                 |
| `terraform apply -refresh-only` | Update state without changing infrastructure |

The legacy `terraform refresh` command directly updates state and is deprecated in modern Terraform workflows.

## **Section 3: AKS – Cluster Management, Node Pools and Kubernetes**

### **13. What is your role in provisioning AKS clusters for microservices teams?**

**Answer to speak:**

"My role in AKS provisioning is mainly focused on infrastructure setup, cluster configuration, security, and operational readiness.

We generally provision AKS clusters using Terraform to maintain consistency and repeatability.

During cluster provisioning, I take care of the following components:

- Creating the AKS cluster with the required Kubernetes version.
- Configuring the system and user node pools.
- Integrating the cluster with the required Azure Virtual Network.
- Configuring network policies and NSGs where applicable.
- Integrating Azure Container Registry for pulling application images.
- Configuring Azure RBAC and managed identities.
- Setting up monitoring through Azure Monitor and Container Insights.
- Configuring autoscaling and availability requirements.

Once the cluster is ready, I coordinate with microservices teams to create namespaces, configure deployments, services, ingress, secrets, and resource limits.

I also support teams during application deployment failures, pod scheduling issues, image pull errors, and node-related problems.

My main responsibility is to provide a secure, scalable, and production-ready Kubernetes platform for application teams."

### **14. How do you manage node pools and segregate different application workloads using Affinity rules across node pools?**

**Answer to speak:**

"In AKS, I use multiple node pools when different applications have different compute, performance, or operational requirements.

For example, I may have a system node pool for Kubernetes system components and separate user node pools for application workloads.

Suppose one microservice requires higher CPU and memory, while another application runs on standard compute resources.

In that situation, I can create separate node pools with different VM sizes.

To control workload placement, I use Kubernetes scheduling mechanisms such as Node Affinity, Node Selector, and Taints and Tolerations.

For example, I can assign a label to a particular node pool:

`workload=backend`

Then, in the application Deployment YAML, I configure Node Affinity to ensure that backend pods are scheduled on nodes matching that label.

If I want to reserve a node pool for a specific workload, I can also apply a taint to those nodes and configure matching tolerations in the application pods.

This provides better workload isolation, resource utilization, and operational control.

In production, I also configure autoscaling separately for node pools based on workload requirements."

**Practical example:**

Node pool node label:

```
kubectl label nodes <node-name> workload=backend
```

Deployment configuration:

```
spec:
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: workload
                    operator: In
                    values:
                      - backend
```

For AKS, node-pool labels and taints can also be configured directly through AKS node-pool settings, which is generally preferable to manually labeling nodes.

### **15. What is the purpose of a Kubernetes Namespace?**

**Answer to speak:**

"A Kubernetes Namespace provides logical isolation within a Kubernetes cluster.

It allows us to organize and manage different applications, teams, or environments within the same cluster.

For example, we can create separate namespaces for Dev, QA, Production, and different microservices teams.

Each namespace can have its own Deployments, Services, ConfigMaps, Secrets, and other Kubernetes objects.

We can also apply Resource Quotas and LimitRanges to control CPU and memory consumption.

From a security perspective, we can configure Role-Based Access Control using Roles and RoleBindings so that a team can access only the resources within its authorized namespace.

One important point is that namespaces provide logical separation, not complete infrastructure or security isolation by themselves. For stronger isolation, we also use Network Policies, RBAC, and sometimes separate clusters."

### **16. If Kubernetes Namespaces provide logical boundaries between applications, why do you still need separate Node Pools for different workloads?**

**Answer to speak:**

"Namespaces and Node Pools solve two different problems.

Namespaces provide logical separation of Kubernetes resources, whereas Node Pools provide separation at the compute infrastructure level.

For example, suppose two applications are deployed in separate namespaces.

Both applications can still run on the same underlying worker nodes unless we configure scheduling restrictions.

Now consider a situation where one application requires high CPU and memory, while another application handles business-critical workloads.

In this case, I would use separate node pools with different VM sizes and configure Node Affinity or Taints and Tolerations to control workload placement.

This helps with resource isolation, workload scheduling, performance optimization, and independent scaling.

Another example is when we need separate Linux and Windows workloads or different CPU and memory configurations.

So, namespaces organize applications logically, while node pools help us manage the underlying compute resources."

### **17. What is the difference between a Deployment and a ReplicaSet in Kubernetes?**

**Answer to speak:**

"A ReplicaSet is a Kubernetes controller responsible for maintaining the desired number of identical pods.

For example, if I configure three replicas, the ReplicaSet ensures that three pods are running. If one pod crashes or gets deleted, it creates another pod to maintain the desired count.

A Deployment is a higher-level Kubernetes controller that manages ReplicaSets.

It provides additional capabilities such as rolling updates, rollbacks, declarative application updates, and revision history.

For example, when I update the container image in a Deployment, Kubernetes creates a new ReplicaSet and gradually replaces the old pods with new ones according to the rolling update strategy.

So, a ReplicaSet mainly maintains pod availability, while a Deployment manages the complete application rollout and lifecycle.

In real-world application deployments, I generally prefer Deployments rather than creating ReplicaSets directly."

### **18. If an application is deployed using a ReplicaSet instead of a Deployment, what key features are missing?**

**Answer to speak:**

"If I deploy an application directly using a ReplicaSet, I can maintain the required number of pods, but I lose several important application rollout management capabilities provided by a Deployment.

The main missing capabilities are:

1. Automated rolling updates.
2. Declarative rollout management.
3. Deployment revision history.
4. Easy rollback to a previous application version.
5. Deployment strategies such as RollingUpdate and Recreate.

For example, if I need to update an application image from version 1.0 to 2.0, a Deployment automatically manages the rollout by creating a new ReplicaSet and gradually replacing the old pods.

With a standalone ReplicaSet, changing its pod template does not automatically replace the existing pods.

I would need to manage that replacement process manually.

That's why Deployments are the preferred approach for managing stateless microservices in Kubernetes."

### **19. If you update the image tag to latest in a ReplicaSet configuration, will it automatically create new pods with the updated image?**

**Answer to speak:**

"No, updating the image tag in an existing ReplicaSet does not automatically recreate its existing pods.

A ReplicaSet continuously maintains the desired number of pods, but it does not provide rolling update functionality.

If I change the pod template image from version 1.0 to latest, the existing pods continue running with their existing containers.

The updated image configuration is used when the ReplicaSet needs to create new pods in the future.

For example, if one existing pod gets deleted, the ReplicaSet creates a replacement pod using the updated pod template.

If I want an automatic rolling update whenever I change the image, I should use a Kubernetes Deployment.

One more important point: using the latest tag is generally not recommended for production because it makes version tracking and rollback difficult. I prefer immutable image tags, such as application version numbers or build IDs."

### **20. Where are container images stored before deployment?**

**Answer to speak:**

"Container images are stored in a container registry before they are deployed to Kubernetes.

In our Azure environment, we generally use Azure Container Registry, also known as ACR.

The process starts with the Docker build command, which creates the container image from the Dockerfile.

Then we tag the image with the appropriate repository name and version.

After that, we push the image to Azure Container Registry.

For example:

`myregistry.azurecr.io/backend:v1.0`

When Kubernetes deploys the application, the AKS worker nodes pull the required image from ACR.

For secure integration, I prefer using managed identity or the AKS-to-ACR integration rather than storing registry credentials directly in Kubernetes YAML files."

### **21. Do you write Dockerfiles, and what is the main purpose of a Dockerfile?**

**Answer to speak:**

"Yes, I work with Dockerfiles as part of containerization and application deployment activities.

A Dockerfile is a set of instructions used to build a Docker image.

It defines the base image, working directory, application dependencies, files to copy, environment variables, exposed ports, and the application startup command.

For example, if we have a Python FastAPI application, the Dockerfile specifies the Python base image, installs the required packages, copies the application code, and defines the Uvicorn startup command.

A basic Dockerfile looks like this:

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

I also focus on optimizing Docker images by using lightweight base images, multi-stage builds where appropriate, and .dockerignore files.

The objective is to create secure, lightweight, and consistent application images that can run across different environments."

Important distinction

If the interviewer asks about `CMD` versus `ENTRYPOINT`:

- `ENTRYPOINT` defines the main executable of the container.
- `CMD` provides default arguments or a default command.
- They can be used together, and a command supplied at runtime can override CMD arguments.

## **Section 4: Monitoring – Prometheus, Grafana and Azure Log Analytics**

### **22. Which monitoring tools do you use for deployed applications?**

**Answer to speak:**

"I use a combination of Azure-native monitoring services and open-source monitoring tools, depending on the application architecture.

For Azure-hosted applications, I use Azure Monitor and Application Insights to monitor application availability, response times, failed requests, exceptions, and dependencies.

For AKS and containerized applications, I use Prometheus for collecting metrics and Grafana for visualization and dashboard creation.

I also use Azure Log Analytics for centralized log collection and troubleshooting using Kusto Query Language, or KQL.

For example, if an application starts experiencing high response times, I first check the application performance metrics and resource utilization.

Then I investigate application exceptions, container logs, pod status, and dependency failures.

By correlating metrics and logs, I can identify whether the issue is related to application code, infrastructure, or an external dependency."

### **23. If you use Prometheus alone without Grafana, can it collect detailed application traces and logs?**

**Answer to speak:**

"No. Prometheus is primarily a metrics monitoring and time-series database system.

It collects metrics such as CPU utilization, memory consumption, request counts, error rates, and application response-time measurements, depending on the configured exporters and instrumentation.

However, Prometheus is not designed to collect and store detailed application logs or distributed traces.

For logs, we generally use tools such as Azure Log Analytics, Loki, or Elasticsearch.

For distributed tracing, we can use OpenTelemetry along with an observability backend such as Application Insights or Jaeger.

Grafana is mainly used for visualizing metrics, logs, and traces from supported data sources.

So, Prometheus can work independently for metrics collection and querying, but for complete observability, I prefer combining metrics, logs, and traces."

**Observability architecture**

**Metrics**

Prometheus

**Logs**

Log Analytics

**Traces**

App Insights

**Grafana / Azure Dashboards**

Visualization and correlation

### **24. What is Azure Log Analytics used for?**

**Answer to speak:**

"Azure Log Analytics is a service used to collect, store, analyze, and query log data from Azure resources, virtual machines, applications, and other connected sources.

It works with a Log Analytics Workspace, which acts as a centralized repository for the collected logs.

For example, we can collect Windows Event Logs, Linux Syslog, VM performance data, Azure resource diagnostic logs, and application logs.

We use Kusto Query Language, or KQL, to analyze this information.

Suppose a virtual machine is experiencing unexpected application failures.

I can open the Log Analytics Workspace and query the relevant event logs to identify errors and investigate when they occurred.

We can also create alerts based on log queries and integrate the data with Azure Monitor Workbooks and dashboards.

So, it is particularly useful for centralized monitoring, troubleshooting, auditing, and operational visibility."

### **25. What is the difference between Performance Metrics and Event Logs stored in Log Analytics?**

**Answer to speak:**

"Performance Metrics and Event Logs provide two different types of monitoring information.

Performance Metrics provide numerical information about resource utilization and system performance over time.

For example:

- CPU utilization.
- Available memory.
- Disk read and write activity.
- Network traffic.
- Disk queue length.

These metrics help us understand the health and performance of a system.

Event Logs, on the other hand, capture specific events generated by the operating system or applications.

For example:

- Application errors.
- Windows security events.
- PowerShell execution events.
- Service failures.
- System warnings.

Suppose a VM suddenly experiences high CPU utilization.

Performance metrics help me identify when the CPU usage increased.

Then I can investigate the Event Logs to identify whether a particular application or process generated errors around the same time.

So, metrics tell me how the system is performing, while event logs help me understand what happened."

### **26. How would you configure an Azure Virtual Machine (VM1) with the Azure Monitor Agent (AMA) to capture PowerShell execution logs and forward them to a Log Analytics workspace?**

**Answer to speak:**

"I would configure this using Azure Monitor Agent, a Data Collection Rule, and a Log Analytics Workspace.

First, I ensure that the Log Analytics Workspace is available.

Second, I install the Azure Monitor Agent extension on VM1.

Third, I configure PowerShell logging on the Windows VM.

For example, I enable PowerShell Script Block Logging through Group Policy so that PowerShell script execution events are recorded in the Windows PowerShell Operational event channel.

The relevant event ID for Script Block Logging is 4104.

I can also enable Module Logging, which captures module pipeline execution events, commonly associated with event ID 4103.

Next, I create a Data Collection Rule.

Inside the DCR, I configure the Windows Event Logs data source and specify the required PowerShell Operational event channel and event IDs.

For example, I can configure an XPath query to collect the required events.

Then I select the Log Analytics Workspace as the destination and associate the DCR with VM1.

The Azure Monitor Agent running on the VM reads the DCR configuration, collects the matching events, and forwards them to the configured workspace.

Finally, I validate the collected events by querying the Event table in Log Analytics.

For production environments, I also ensure that the logging configuration is applied consistently through Group Policy or automation."

**Practical implementation flow:**

**1**

**Create Log Analytics Workspace**

Central destination for collected logs.

**2**

**Install Azure Monitor Agent**

Install AMA extension on VM1.

**3**

**Enable PowerShell Logging**

Enable Script Block Logging and required event channels.

**4**

**Create Data Collection Rule**

Select Windows Event Logs and required XPath filters.

**5**

**Configure Destination**

Send collected events to the Log Analytics Workspace.

**6**

**Associate DCR with VM1**

Apply the collection configuration to the VM.

**7**

**Validate Logs**

Query the Event table using KQL.

Example XPath for Script Block Logging:

```
<QueryList>
  <Query Id="0" Path="Microsoft-Windows-PowerShell/Operational">
    <Select Path="Microsoft-Windows-PowerShell/Operational">
      *[System[(EventID=4104)]]
    </Select>
  </Query>
</QueryList>
```

Example KQL query:

```
Event
| where EventLog == "Microsoft-Windows-PowerShell/Operational"
| where EventID == 4104
| project TimeGenerated, Computer, EventID, RenderedDescription
| order by TimeGenerated desc
```

**Important technical point:** AMA collects events that Windows has already generated. It does not itself enable PowerShell Script Block Logging. That must be configured separately. Also, 4104 captures script block content, not necessarily a complete record of every command in every possible execution context.

### **27. Where are Data Collection Rules (DCR) defined so the Azure Monitor Agent on a VM knows which log types to capture?**

**Answer to speak:**

"Data Collection Rules are Azure resources defined at the Azure Resource Manager level.

We generally create and manage DCRs through the Azure Portal, Azure CLI, PowerShell, ARM templates, Bicep, or Terraform.

A DCR defines three important things.

First, the data source, which specifies what type of information needs to be collected, such as Windows Event Logs, Linux Syslog, or performance counters.

Second, the destination, which specifies where the collected data should be sent, such as a Log Analytics Workspace.

Third, the data flow, which connects the configured data sources to their destinations.

Once the DCR is created, we associate it with the target VM or another supported resource.

The Azure Monitor Agent then receives the applicable collection configuration and collects the specified data.

So, the DCR is not manually defined inside the VM. It is an Azure resource that is associated with the VM."

## **Section 5: Azure Landing Zone and Cloud Adoption Framework (CAF)**

### **28. What is an Azure Landing Zone, and what core architectural areas does it address?**

**Answer to speak:**

"An Azure Landing Zone is a predefined and well-architected Azure environment that provides a foundation for deploying and managing enterprise workloads securely and consistently.

Before deploying applications into Azure, we need to establish the required infrastructure, networking, identity, security, governance, and monitoring components.

An Azure Landing Zone addresses these requirements.

I generally understand it through the following core architectural areas:

**1. Identity and Access Management**

We configure Microsoft Entra ID, RBAC, managed identities, privileged access, and authentication policies.

**2. Network Topology and Connectivity**

We design the Hub-and-Spoke network architecture, VNets, subnets, NSGs, Azure Firewall, VPN Gateway, ExpressRoute, and DNS.

**3. Management and Monitoring**

We configure Azure Monitor, Log Analytics, alerting, diagnostic settings, and centralized operational visibility.

**4. Security**

We implement security policies, Defender for Cloud, Key Vault, network security, and access controls.

**5. Governance**

We establish management groups, Azure Policy, naming conventions, tagging standards, and resource organization.

**6. Platform Automation and DevOps**

We use Terraform, Bicep, or ARM templates to automate infrastructure provisioning and maintain consistency.

For example, in an enterprise environment, we may establish a central connectivity subscription, management subscription, and separate application landing-zone subscriptions.

This provides a standardized and secure foundation for deploying application workloads across multiple environments."

### **29. How can an architect or engineer inspect an existing Azure environment to verify whether an official Azure Landing Zone architecture has been implemented?**

**Answer to speak:**

"I would inspect the existing Azure environment against the Microsoft Cloud Adoption Framework and Azure Landing Zone design principles.

I would not simply check whether a few Azure resources exist. I would validate the overall architecture.

First, I would check the Management Group hierarchy to understand how subscriptions are organized.

Then I would inspect whether there are separate platform and application landing-zone subscriptions.

Next, I would review the networking architecture to understand whether a Hub-and-Spoke topology or another approved connectivity design has been implemented.

I would also inspect Azure Firewall, DNS, VPN Gateway or ExpressRoute, and network security configurations.

After that, I would validate identity and governance configurations, including Microsoft Entra ID integration, RBAC assignments, Azure Policy initiatives, and resource compliance.

I would also check centralized monitoring, Log Analytics, diagnostic settings, Defender for Cloud, and security policies.

Finally, I would review the Infrastructure as Code implementation to understand whether the environment is provisioned using the Azure Landing Zone Accelerator, Terraform, or Bicep.

Microsoft provides Azure Landing Zone Accelerator implementations, which can be used as a reference when evaluating an existing architecture.

My objective would be to identify architectural gaps and compare the current environment against the recommended Landing Zone architecture.

One important point is that there is no single switch or resource that confirms an environment is an official Azure Landing Zone. It requires an architectural assessment against the relevant design principles."

### **30. Is it mandatory to use multiple Azure subscriptions across environments (Dev, Test, Prod) to implement a Landing Zone, or can it be set up on a single subscription?**

**Answer to speak:**

"Multiple subscriptions are not technically mandatory just to create an Azure Landing Zone, but subscription separation is a recommended practice for enterprise environments.

For a small environment or a proof of concept, we can start with a single subscription and implement the required governance, networking, identity, and security configurations.

However, in a production enterprise environment, I prefer separating subscriptions based on management boundaries and workload requirements.

For example, we can have:

- Connectivity subscription for shared networking services.
- Management subscription for centralized monitoring and management.
- Identity subscription, where applicable, for shared identity infrastructure.
- Separate application subscriptions for Dev, QA, and Production workloads.

The main benefits are better isolation, independent access control, resource quota management, billing visibility, and governance.

It also reduces the risk of accidental changes affecting production resources.

So, although a single subscription is technically possible, multiple subscriptions are generally recommended for enterprise-scale Landing Zone implementations."

**Example architecture:**

**Azure Tenant – Microsoft Entra ID**

**Management Group Hierarchy**

Platform and Landing Zone groups

**Platform**

Connectivity

Firewall, Hub VNet, DNS

Management

Monitor, Log Analytics

**Application Landing Zones**

Dev Subscription

QA Subscription

Prod Subscription

Illustrative enterprise subscription structure, not a mandatory subscription layout.

### **31. What is the Cloud Adoption Framework (CAF) standard for landing zone scaffolding?**

**Answer to speak:**

"Microsoft Cloud Adoption Framework, or CAF, is Microsoft's guidance for adopting, managing, and governing cloud environments.

It provides a structured approach to cloud adoption, including strategy, planning, readiness, adoption, governance, and ongoing management.

When we talk about Landing Zone scaffolding, CAF provides the recommended foundation for organizing and deploying Azure environments.

For example, the Azure Landing Zone architecture generally starts with a management group hierarchy.

Under that hierarchy, we organize platform and application landing zones.

The platform landing zone contains shared services such as connectivity, identity, and management.

The application landing zones contain the actual application workloads.

Microsoft also provides the Azure Landing Zone Accelerator, which helps automate the deployment of this architecture.

We can implement it using supported Infrastructure as Code approaches, including Terraform and Bicep.

The scaffolding typically establishes:

1. Management Groups and subscription organization.
2. Azure Policy and governance controls.
3. Identity and access management.
4. Centralized networking and connectivity.
5. Monitoring and management services.
6. Security and compliance configurations.

The main objective is to create a standardized, scalable, secure, and governed Azure environment before deploying business applications.

So, CAF provides the adoption and governance guidance, while Azure Landing Zones provide the architectural foundation for implementing that guidance."

**Remember these terms:**

| Term               | Meaning                                               |
| ------------------ | ----------------------------------------------------- |
| CAF                | Cloud adoption and governance guidance                |
| Azure Landing Zone | Enterprise-ready Azure architecture                   |
| ALZ Accelerator    | Automated implementation of Landing Zone architecture |
| Terraform/Bicep    | Infrastructure as Code implementation                 |
| Management Groups  | Organize subscriptions and apply governance           |

### **32. What is the difference between an NSG and an ASG and where can each be applied (Subnet, NIC, VM levels)?**

**Answer to speak:**

"NSG and ASG are both used in Azure network security, but they serve different purposes.

An NSG, or Network Security Group, is used to control inbound and outbound network traffic based on rules such as source IP, destination IP, port number, and protocol.

An NSG can be associated with a subnet or a network interface card.

For example, I can create an NSG rule that allows HTTPS traffic on port 443 and denies unwanted inbound traffic.

An ASG, or Application Security Group, is used to logically group virtual machine network interfaces based on their application role.

For example, suppose I have multiple VMs hosting frontend and backend applications.

I can create two ASGs:

- Frontend-ASG
- Backend-ASG

Then, in the NSG rules, instead of specifying individual VM IP addresses, I can reference these ASGs.

For example, I can create a rule allowing traffic from Frontend-ASG to Backend-ASG on port 8080.

If another backend VM is added later, I can associate its network interface with Backend-ASG without needing to create separate rules for every VM.

The important distinction is that NSG is responsible for enforcing network traffic rules, whereas ASG provides logical grouping of VM network interfaces that can be referenced in NSG rules.

Regarding association:

- NSG can be associated with a subnet.
- NSG can also be associated with a NIC.
- ASG is associated with the VM's network interface IP configuration.
- ASG itself cannot be directly attached to a subnet or VM as a standalone resource.

Also, a VM is not directly assigned an NSG at the VM object level. We associate the NSG with its NIC or subnet."

**Practical example:**

**Example: Frontend-to-Backend communication**

**Frontend-ASG**

Frontend VM1 NIC · Frontend VM2 NIC

Allow TCP 8080

**Backend-ASG**

Backend VM1 NIC · Backend VM2 NIC

**NSG rule example**

| Setting     | Value        |
| ----------- | ------------ |
| Source      | Frontend-ASG |
| Destination | Backend-ASG  |
| Protocol    | TCP          |
| Port        | 8080         |
| Action      | Allow        |

# **Final Interview Revision – Most Important Technical Points**

Before attending the Hatch interview, revise these distinctions carefully. These are the areas where interviewers commonly ask follow-up questions.

| Topic                  | Key point to remember                                    |
| ---------------------- | -------------------------------------------------------- |
| App Service Deployment | CI/CD + versioned artifacts                              |
| Deployment Slots       | Staging deployment + slot swap                           |
| Rollback               | Swap back or redeploy previous artifact                  |
| Terraform Drift        | Actual infrastructure differs from desired configuration |
| Terraform Plan         | Refreshes state by default and previews changes          |
| Terraform Refresh      | Legacy command; use refresh-only workflow                |
| AKS Node Pools         | Separate compute resources and workload scheduling       |
| Namespace              | Logical resource isolation                               |
| Deployment             | Manages ReplicaSets and application rollouts             |
| ReplicaSet             | Maintains desired pod count                              |
| Latest Image           | Does not automatically restart existing pods             |
| ACR                    | Stores container images                                  |
| Prometheus             | Metrics collection and querying                          |
| Grafana                | Visualization                                            |
| Log Analytics          | Centralized log analysis using KQL                       |
| AMA                    | Collects configured monitoring data                      |
| DCR                    | Defines data sources, destinations, and data flows       |
| Landing Zone           | Secure and governed Azure foundation                     |
| CAF                    | Cloud adoption framework                                 |
| NSG                    | Network traffic filtering                                |
| ASG                    | Logical grouping of VM NICs                              |
