# **Incedo – Senior Software Engineer Interview Preparation**

## **Section 1: Introduction, Azure Experience and CI/CD**

### **1. Can you please brief us about yourself, your technical experience, and your day-to-day responsibilities?**

**Answer to speak:**

"Sure. I have around [X years] of experience in IT, primarily focused on DevOps engineering, cloud infrastructure, automation, and application deployment.

Currently, I am working with Ericsson as a DevOps Engineer, where my responsibilities include managing Azure infrastructure, implementing CI/CD pipelines, automating deployments, and supporting containerized applications.

On the cloud side, I primarily work with Microsoft Azure services such as Virtual Machines, Virtual Networks, Storage Accounts, Azure App Services, Key Vault, and Azure Kubernetes Service.

For infrastructure provisioning, I use Terraform to automate resource creation and maintain infrastructure consistency across different environments.

On the CI/CD side, I work with Azure DevOps to automate application builds, unit testing, code quality analysis, artifact management, Docker image creation, and application deployments.

I also work with Docker and Kubernetes, particularly AKS, for containerization and microservices deployment.

Apart from implementation, my day-to-day responsibilities include monitoring application health, troubleshooting deployment failures, managing access permissions, handling infrastructure-related issues, and coordinating with development and QA teams.

My primary focus is to ensure reliable infrastructure, secure deployments, and a consistent application delivery process across Dev, QA, and Production environments."

### **2. Do you primarily work on Azure cloud?**

**Answer to speak:**

"Yes, Microsoft Azure is my primary cloud platform.

Most of my cloud infrastructure and application deployment responsibilities are based on Azure.

I work with Azure infrastructure services such as Virtual Machines, VNets, NSGs, Storage Accounts, Load Balancers, and Azure Firewall.

For application hosting, I work with Azure App Services and Azure Kubernetes Service.

I also use Azure Container Registry for storing container images and Azure Key Vault for managing secrets and certificates.

For infrastructure automation, I use Terraform, while Azure DevOps is my primary platform for CI/CD automation.

For monitoring and troubleshooting, I use Azure Monitor, Log Analytics, Application Insights, and Prometheus with Grafana for containerized workloads.

So, my primary hands-on experience is with Azure, particularly infrastructure automation, application delivery, and Kubernetes-based deployments."

### **3. What major application stacks have you integrated using CI/CD pipelines?**

**Answer to speak:**

"I have worked with CI/CD automation for different application technology stacks, mainly from the DevOps and deployment perspective.

Some of the major stacks include:

1. **Java applications:** Using Maven or Gradle for dependency management, compilation, unit testing, and JAR packaging.
2. **ReactJS applications:** Using Node.js and npm for dependency installation, frontend compilation, and production builds.
3. **Python applications:** Using pip for dependency installation, testing, and packaging.
4. **Containerized microservices:** Using Docker to create application images and Kubernetes or Helm to deploy them into AKS.

The pipeline structure generally includes source code checkout, dependency installation, build, unit testing, code quality analysis, security scanning, artifact generation, and deployment.

Depending on the application architecture, we either publish traditional build artifacts or create Docker images and push them into Azure Container Registry.

My main responsibility is to automate the complete delivery process and ensure consistent deployments across different environments."

### **4. For a ReactJS application, how do you design the CI/CD pipeline, and what specific stages are involved?**

**Answer to speak:**

"For a ReactJS application, I generally design the CI/CD pipeline using Azure DevOps with Node.js and npm.

The pipeline consists of several stages.

**Stage 1 – Source Code Checkout**

The pipeline gets triggered when developers push changes into the Git repository or raise a Pull Request.

**Stage 2 – Node.js Setup**

I configure the required Node.js version using the NodeTool task or UseNode task.

**Stage 3 – Dependency Installation**

I install application dependencies using:

`npm ci`

I prefer npm ci because it installs dependencies based on the package-lock.json file and provides more consistent builds.

**Stage 4 – Code Quality and Testing**

I execute linting and unit tests using tools such as ESLint and Jest.

I also integrate SonarQube for static code analysis and quality gate validation.

**Stage 5 – Production Build**

I execute:

`npm run build`

This generates optimized static frontend assets, usually inside the dist directory for Vite-based applications or build for Create React App.

**Stage 6 – Artifact or Docker Image Creation**

Depending on the deployment architecture, I either publish the generated static files as a build artifact or package them into a Docker image using Nginx as the web server.

**Stage 7 – Security Scanning**

I perform dependency scanning and container image scanning where applicable.

**Stage 8 – Push to Container Registry**

If we are using containerized deployment, I tag the Docker image with a unique build ID and push it to Azure Container Registry.

**Stage 9 – Deployment**

The deployment pipeline deploys the application to Azure App Service or AKS, depending on the architecture.

For AKS, I generally use Helm charts or Kubernetes deployment manifests.

**Stage 10 – Post-Deployment Validation**

Finally, I validate the application endpoint, pod health, service availability, and application logs.

For production deployments, I also configure approval gates and controlled releases."

**Example ReactJS Azure DevOps pipeline:**

```

trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

steps:
- task: UseNode@1
  inputs:
    version: '20.x'

- script: npm ci
  displayName: Install Dependencies

- script: npm run lint
  displayName: Run Linting
  continueOnError: false

- script: npm test -- --watchAll=false
  displayName: Run Unit Tests

- script: npm run build
  displayName: Build React Application

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: 'dist'
    ArtifactName: 'react-build'
    publishLocation: 'Container'

```

*This example assumes a Vite-based React application. Adjust the output directory and test command according to the actual project.*

### **5. How do you organize your Git repositories?**

**Answer to speak:**

"I generally organize Git repositories based on application architecture, ownership, and deployment requirements.

For example, if we have a microservices-based application, we can maintain separate repositories for individual microservices, particularly when they have independent development and release cycles.

For a frontend application, I maintain a separate repository for the ReactJS code.

Infrastructure code, such as Terraform modules and environment configurations, can be maintained in a dedicated infrastructure repository.

I generally follow a structured repository layout.

For example:

```
application-repo/
│
├── src/
├── public/
├── tests/
├── Dockerfile
├── package.json
├── package-lock.json
├── azure-pipelines.yml
├── helm/
└── README.md
```

I also maintain branch protection policies, Pull Request reviews, and appropriate repository permissions.

For infrastructure repositories, I maintain reusable modules separately from environment-specific configurations.

This structure improves maintainability, team collaboration, code ownership, and deployment traceability."

## **Section 2: Azure DevOps – Libraries, Task Groups and PR Policies**

### **6. What is a Variable Library / Library in Azure DevOps?**

**Answer to speak:**

"In Azure DevOps, the Library section is used to centrally manage reusable pipeline configurations, particularly Variable Groups and Secure Files.

A Variable Group allows us to define a collection of variables that can be shared across multiple pipelines.

For example, suppose we have Dev, QA, and Production environments.

Instead of hardcoding resource group names, subscription-related configuration, environment URLs, and other values in every pipeline, I can maintain separate variable groups for each environment.

For example:

- vg-dev
- vg-qa
- vg-prod

We can link these variable groups to the respective pipelines.

For sensitive values, I prefer using Azure Key Vault integration rather than storing secrets as ordinary pipeline variables.

We can also configure permissions to control which pipelines are allowed to access a variable group.

Secure Files can be used to manage files such as certificates or signing files that pipelines need.

The main benefit is centralized configuration management, reusability, and reduced duplication across pipelines."

**Example YAML:**

```
variables:
- group: vg-dev

steps:
- script: echo "Deploying to $(ENVIRONMENT)"
```

### **7. What is a Task Group in Azure DevOps pipelines?**

**Answer to speak:**

"A Task Group is a reusable collection of pipeline tasks in Azure DevOps.

Suppose we have multiple application pipelines that all require the same sequence of operations, such as downloading an artifact, extracting a package, configuring application settings, and deploying to an App Service.

Instead of defining these tasks repeatedly in every pipeline, we can group them into a Task Group.

Once created, the Task Group can be reused in multiple Classic Build or Release pipelines.

If we need to update the common deployment logic, we can update the Task Group rather than manually modifying every pipeline.

One important distinction is that Task Groups are primarily associated with Classic pipelines. For YAML-based pipelines, I generally prefer templates because they provide version-controlled and reusable pipeline definitions."

### **8. What branching policies and Pull Request (PR) quality gates do you enforce before code merges into the main branch?**

**Answer to speak:**

"I enforce branch protection policies to make sure that only reviewed and validated code gets merged into the main branch.

In Azure DevOps, I configure the policies under Repos, Branches, and Branch Policies.

The important policies include:

1. Minimum number of required reviewers, generally two depending on project requirements.
2. Build validation to automatically trigger CI pipelines whenever a PR is created or updated.
3. Required linked work items for traceability.
4. Comment resolution requirements so that reviewer feedback is addressed.
5. Restrictions on direct pushes to the main branch.
6. Restrictions on bypassing branch policies.

From the pipeline side, I configure quality gates such as successful compilation, unit tests, SonarQube Quality Gate, and dependency security scanning.

For production-critical repositories, I also ensure that only authorized users can complete PRs or approve sensitive changes.

My objective is to prevent untested or unreviewed code from entering the main branch."

## **Section 3: Azure RBAC and Identity Management**

### **9. What role-based access control (RBAC) permissions do you grant to users in Azure Active Directory / Entra ID?**

**Answer to speak:**

"I follow the principle of least privilege when granting access to Azure resources.

First, I identify what the user needs to perform and at which scope the access is required.

Azure RBAC can be assigned at different scopes, such as Management Group, Subscription, Resource Group, or individual Resource.

Some commonly used built-in roles are:

**Reader:** Provides read-only access to Azure resources.

**Contributor:** Allows users to create and manage resources but does not allow them to grant access to others.

**Owner:** Provides full resource management permissions, including the ability to assign RBAC roles.

**User Access Administrator:** Allows users to manage access assignments within the permitted scope.

**Key Vault Secrets User:** Allows reading secret values, subject to the applicable Key Vault authorization model.

For example, if a developer only needs to view resources in a development environment, I would assign the Reader role at the appropriate resource group scope.

If a DevOps pipeline needs to deploy infrastructure, I would use a dedicated service principal or managed identity with the minimum required permissions.

I also prefer using Microsoft Entra ID security groups rather than assigning permissions individually to every user.

This makes access management easier and more consistent.

I avoid assigning Owner or broad Contributor permissions unless there is a clear operational requirement."

**Important distinction:** Microsoft Entra ID is the identity platform, while Azure RBAC is the authorization mechanism used to control access to Azure resources. Entra directory roles and Azure resource roles are different.

## **Section 4: Docker – Image Creation and ReactJS Multi-Stage Dockerfile**

### **10. Do you generate Docker images or traditional build artifacts?**

**Answer to speak:**

"I work with both approaches, depending on the application architecture and deployment target.

For traditional application deployments, such as deploying a ReactJS production build to an App Service or static hosting environment, I generate and publish build artifacts.

For containerized applications, I use Docker to package the application and its runtime dependencies into an image.

For example, for a ReactJS application deployed on AKS, the pipeline first generates the production build using npm.

Then the Dockerfile packages those static files into an Nginx-based container image.

The image is tagged with a unique build ID and pushed to Azure Container Registry.

AKS then pulls the image from ACR and deploys it using Kubernetes manifests or Helm.

I prefer immutable image tags rather than relying on the latest tag because it makes deployment tracking and rollback much easier."

### **11. Can you share your screen and write a multi-stage Dockerfile for a ReactJS application?**

**Answer to speak:**

"Yes. For a ReactJS application, I would use a multi-stage Dockerfile to separate the frontend build process from the web server runtime.

In the first stage, I use a Node.js image to install dependencies and generate the production build.

In the second stage, I use a lightweight Nginx image to serve the generated static files.

This ensures that the final production image does not contain Node.js, npm, or unnecessary build dependencies.

Here is how I would implement it."

**Dockerfile – ReactJS with Vite:**

```

# Stage 1: Build React Application
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Stage 2: Nginx Runtime
FROM nginx:alpine AS runtime

# Remove default Nginx website
RUN rm -rf /usr/share/nginx/html/*

# Copy production build from previous stage
COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

```

**How to explain the Dockerfile:**

1. First stage uses Node.js to build the React application.
2. `WORKDIR` defines the application working directory.
3. `npm ci` installs dependencies from the lock file.
4. `npm run build` generates optimized production files.
5. Second stage uses Nginx to serve the static frontend files.
6. `COPY --from=build` copies only the production build from the first stage.
7. Nginx serves the application on port 80.

**Build and test commands:**

```
docker build -t react-app:v1 .
docker run -d -p 8080:80 --name react-app react-app:v1
```

Open `http://localhost:8080` to validate the application.

**Important senior-level point:** For a production deployment, I would also configure Nginx SPA routing, non-root execution where supported, security headers, and a suitable container health check. If the application is Create React App-based, the build directory is generally `build`, not `dist`.

## **Section 5: Azure Container Registry (ACR) and AKS Deployment**

### **12. Once the Docker image is built and pushed to Azure Container Registry (ACR), what are the step-by-step methods to deploy it onto an AKS cluster?**

**Answer to speak:**

"Once the Docker image is successfully built and pushed to Azure Container Registry, I follow a structured deployment process to deploy it into AKS.

**Step 1 – Verify the Docker Image**

First, I verify that the image is available in ACR with the correct repository name and version tag.

For example:

`myregistry.azurecr.io/react-app:v1.0`

**Step 2 – Configure AKS and ACR Integration**

I ensure that AKS has permission to pull images from ACR.

The preferred approach is to enable AKS-to-ACR integration using managed identity.

For example:

`az aks update --name myAKS --resource-group myRG --attach-acr myregistry`

This grants the appropriate image-pull permission, generally AcrPull, to the AKS kubelet identity.

**Step 3 – Connect to the AKS Cluster**

I authenticate to Azure and retrieve the Kubernetes credentials.

```
az login

az aks get-credentials \
  --resource-group myRG \
  --name myAKS
```

Then I verify the cluster connection:

`kubectl get nodes`

**Step 4 – Create a Kubernetes Namespace**

If the application requires a dedicated namespace, I create it.

`kubectl create namespace frontend`

**Step 5 – Create Deployment YAML**

I define the container image, replica count, ports, resource requests and limits, and health probes.

For example:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: react-app
  namespace: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: react-app
  template:
    metadata:
      labels:
        app: react-app
    spec:
      containers:
        - name: react-app
          image: myregistry.azurecr.io/react-app:v1.0
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
```

**Step 6 – Deploy the Application**

I apply the Kubernetes configuration:

`kubectl apply -f deployment.yaml`

**Step 7 – Expose the Application**

I create a Kubernetes Service, generally ClusterIP for internal communication.

If external access is required, I configure an Ingress Controller or an appropriate LoadBalancer service.

**Step 8 – Validate the Deployment**

I verify the pods, services, and deployment status.

```
kubectl get pods -n frontend

kubectl get svc -n frontend

kubectl rollout status deployment/react-app -n frontend
```

If everything is healthy, I validate the application through its configured endpoint.

In a production environment, I generally prefer Helm charts to manage Kubernetes manifests and environment-specific configurations.

I also integrate this entire process into Azure DevOps so that deployment is automated after successful CI validation and required approvals."

**Remember the deployment architecture:**

**Azure DevOps CI Pipeline**

Build React → Docker Image → Scan

**Azure Container Registry**

Stores versioned container images

**AKS Cluster**

Kubernetes Deployment + Pods

**Kubernetes Service**

Internal application access

**Ingress / Application Gateway**

External application access

### **13. What files and directory structures are contained within a Helm chart?**

**Answer to speak:**

"A Helm chart is a package used to define, configure, and deploy Kubernetes applications.

It contains Kubernetes manifest templates and configuration values, which allow us to deploy the same application across different environments without maintaining completely separate YAML files.

A typical Helm chart structure looks like this:

```
react-app/
│
├── Chart.yaml
│
├── values.yaml
│
├── charts/
│
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── serviceaccount.yaml
│   ├── hpa.yaml
│   └── _helpers.tpl
│
└── .helmignore
```

Let me explain the important files.

**Chart.yaml:** Contains chart metadata, such as chart name, version, and application version.

**values.yaml:** Contains default configuration values, such as replica count, container image, service port, and resource limits.

**templates/:** Contains Kubernetes YAML templates that Helm renders using the configured values.

**charts/:** Stores dependent Helm charts.

**\_helpers.tpl:** Contains reusable template definitions and helper functions.

**.helmignore:** Specifies files that should be excluded when packaging the chart.

For different environments, I can maintain separate values files such as:

- values-dev.yaml
- values-qa.yaml
- values-prod.yaml

During deployment, I pass the required values file.

For example:

`helm upgrade --install react-app ./react-app -n frontend -f values-prod.yaml`

This makes application deployment reusable, consistent, and easier to maintain across environments."

### **14. After deploying an application to the cluster, what post-deployment checks do you perform to validate application health?**

**Answer to speak:**

"After deploying an application to AKS, I perform several checks to confirm that the deployment is healthy and the application is accessible.

First, I check the Deployment status:

`kubectl get deployments -n frontend`

I verify that the desired and available replica counts match.

Second, I check the pod status:

`kubectl get pods -n frontend`

I ensure that the pods are in Running and Ready status.

Third, I check the application logs:

`kubectl logs <pod-name> -n frontend`

This helps identify application startup errors or runtime exceptions.

Fourth, I check the Service configuration and endpoints:

`kubectl get svc -n frontend`

`kubectl get endpointslice -n frontend`

I verify that the Service has healthy backend endpoints.

Fifth, I validate the Ingress configuration and external endpoint if the application is exposed externally.

I also check readiness and liveness probe status, CPU and memory utilization, and recent Kubernetes events.

From the Azure monitoring side, I review Container Insights, Azure Monitor, and application-level monitoring.

Finally, I perform an actual HTTP request against the application endpoint and validate that it returns the expected response.

I consider the deployment successful only when both Kubernetes health checks and application-level validation are successful."

**Useful commands to remember:**

```
kubectl get all -n frontend

kubectl describe pod <pod-name> -n frontend

kubectl logs <pod-name> -n frontend

kubectl get endpointslice -n frontend

kubectl get ingress -n frontend

kubectl get events -n frontend --sort-by=.lastTimestamp

kubectl top pods -n frontend
```

### **15. If all Kubernetes pods are running properly without errors, but the application endpoint is still inaccessible from the browser, how would you troubleshoot this step-by-step?**

**Answer to speak:**

"This is a common Kubernetes troubleshooting scenario. Even if all pods are running, the application may still be inaccessible because the issue could be at the Service, Ingress, DNS, or networking layer.

I would troubleshoot it layer by layer rather than immediately restarting the pods.

**Step 1 – Verify Application Availability Inside the Pod**

First, I check whether the application is actually listening on the expected port.

I inspect the pod logs and test the application locally from inside the container.

For example, I can use:

`kubectl exec -it <pod-name> -n frontend -- sh`

Then test the application using curl, if curl is available.

**Step 2 – Verify the Kubernetes Service**

Next, I check the Service configuration.

`kubectl get svc -n frontend`

I verify the Service type, port, targetPort, and selector.

A common issue is that the Service selector does not match the pod labels.

**Step 3 – Verify Endpoints**

I check whether the Service has healthy backend endpoints.

`kubectl get endpointslice -n frontend`

If there are no endpoints, I investigate the Service selector and pod readiness status.

**Step 4 – Verify Ingress Configuration**

If the application is exposed through Ingress, I check:

- Whether the Ingress resource exists.
- Whether the correct hostname is configured.
- Whether the backend Service name and port are correct.
- Whether the Ingress Controller is running.
- Whether the TLS certificate is valid.

I also check Ingress Controller logs for routing or backend errors.

**Step 5 – Check DNS Resolution**

I verify whether the application domain resolves to the correct public or private IP address.

For example:

`nslookup app.example.com`

If DNS is pointing to an incorrect IP, I investigate the DNS record.

**Step 6 – Check Network Connectivity and Security**

I check NSGs, Azure Firewall, User Defined Routes, Network Policies, and any relevant private networking configuration.

I verify that the required traffic is allowed between the client, ingress endpoint, and backend application.

**Step 7 – Validate the External Endpoint**

Finally, I test the application using curl or a browser.

For example:

`curl -v https://app.example.com`

I check the HTTP response code and identify whether the issue is related to DNS, TLS, routing, or the backend application.

I also correlate the issue with Azure Monitor and application logs.

My approach is to isolate the issue layer by layer: application, pod, service, ingress, DNS, and network."

**Senior-level troubleshooting flow:**

**Browser – Application Unreachable**

**1. Application / Pod**

Logs, listening port, health endpoint

**2. Service / Endpoints**

Selectors, port, targetPort, readiness

**3. Ingress / Controller**

Backend mapping, hostname, TLS

**4. DNS / Load Balancer**

DNS resolution, frontend IP, routing

**5. Azure Networking**

NSG, Firewall, UDR, Network Policy

Identify and resolve root cause

## **Section 6: Terraform – Code Structure, State Management and Infrastructure Provisioning**

### **16. How do you structure and maintain your Terraform code at the directory level?**

**Answer to speak:**

"I prefer maintaining Terraform code using a modular and environment-based directory structure.

The objective is to keep reusable infrastructure components separate from environment-specific configurations.

For example, I generally organize the code into two major sections: modules and environments.

The modules directory contains reusable infrastructure components such as networking, virtual machines, AKS, Storage Accounts, and Key Vault.

The environments directory contains separate configurations for Dev, QA, and Production.

A typical structure looks like this:

```
terraform/
│
├── modules/
│   ├── networking/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── aks/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   ├── storage/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── keyvault/
│
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   ├── qa/
│   │   └── ...
│   │
│   └── prod/
│       └── ...
│
└── README.md
```

Within each environment, main.tf calls the required reusable modules and passes environment-specific values.

I also maintain remote Terraform state in an Azure Storage Account with separate state keys for different environments.

For example, Dev and Production should not accidentally share the same state file.

I use version control, code reviews, Terraform formatting, validation, and plan reviews as part of the infrastructure CI/CD process.

For production, I ensure that state access is restricted and that changes are applied through controlled pipelines."

### **17. What is the difference between count and for_each in Terraform, and why is for_each preferred when modifying resources?**

**Answer to speak:**

"Both count and for_each are Terraform meta-arguments used to create multiple instances of the same resource or module.

However, they identify resource instances differently.

**Count** uses numeric indexes, starting from zero.

For example:

```
resource "azurerm_resource_group" "rg" {
  count = 3

  name     = "rg-${count.index}"
  location = "Central India"
}
```

This creates three resource instances:

- rg[0]
- rg[1]
- rg[2]

**For_each** uses unique keys from a map or set.

For example:

```
resource "azurerm_resource_group" "rg" {
  for_each = toset([
    "dev",
    "qa",
    "prod"
  ])

  name     = "rg-${each.key}"
  location = "Central India"
}
```

This creates:

- rg["dev"]
- rg["qa"]
- rg["prod"]

I generally prefer for_each when managing resources with meaningful identities.

The main reason is that each resource is identified by its key rather than a numeric index.

For example, if I remove the QA environment from the set, Terraform can identify that specific key and destroy only that instance, without shifting the identities of the remaining resources.

With count, removing an element from the middle of a list can shift indexes and potentially cause unnecessary resource replacements or changes.

So, for resources with distinct names or identities, I generally prefer for_each. For identical resources where numeric indexing is appropriate, count is also useful."

**Important nuance:** Terraform does not automatically replace every resource when an index shifts. It compares the resulting instance addresses and attributes. The key advantage of `for_each` is stable, meaningful instance identity.

### **18. How do you identify manual changes created directly in the Azure portal, and when would you use terraform import versus updating the configuration?**

**Answer to speak:**

"I use Terraform plan and refresh-only operations to identify manual changes made directly through the Azure Portal.

For example, suppose a VM is managed through Terraform, but someone manually changes its size or modifies an NSG rule through the Portal.

When I execute:

`terraform plan`

Terraform refreshes the managed resource information and compares the actual infrastructure against the desired configuration.

If there is drift, Terraform displays the proposed changes.

If the manual change is intentional and should become the new standard, I update the corresponding Terraform configuration to match the desired infrastructure.

If the manual change is unauthorized or unnecessary, I retain the existing Terraform configuration and plan to bring the infrastructure back to the expected state after reviewing the impact.

Regarding Terraform import, I use it when an existing Azure resource was created outside Terraform and I want to bring it under Terraform management.

For example, if someone created an Azure Storage Account manually and we now want Terraform to manage it, I can use:

`terraform import`

or the modern import block approach.

After importing, I must ensure that the corresponding resource configuration exists in the Terraform code and matches the actual resource. Import alone does not generate a complete desired configuration.

So, my distinction is:

- Manual change to an already managed resource: Investigate drift and update the configuration or restore the desired state.
- Existing unmanaged resource that should become Terraform-managed: Use Terraform import and reconcile the configuration.

I always review the Terraform plan before applying any changes, particularly in Production."

**Useful commands:**

```
terraform plan

terraform plan -refresh-only

terraform apply -refresh-only

terraform import azurerm_resource_group.example \
  /subscriptions/<subscription-id>/resourceGroups/<resource-group-name>
```

Modern declarative import example:

```
import {
  to = azurerm_resource_group.example
  id = "/subscriptions/<subscription-id>/resourceGroups/rg-existing"
}
```

### **19. Which specific Azure services and resources have you provisioned using Terraform?**

**Answer to speak:**

"I have worked with Terraform for provisioning and managing several Azure infrastructure resources.

On the networking side, I have worked with:

- Resource Groups.
- Virtual Networks and Subnets.
- Network Security Groups and Security Rules.
- Public IP Addresses.
- Network Interfaces.
- Route Tables.
- Load Balancers.

On the compute side:

- Virtual Machines.
- Managed Disks.
- Availability-related configurations.
- Azure Kubernetes Service clusters and node pools.

For storage and security:

- Storage Accounts and containers.
- Azure Key Vault.
- Key Vault access configurations.
- Managed Identities.
- Role Assignments.

For application hosting and monitoring:

- Azure App Services and App Service Plans.
- Log Analytics Workspaces.
- Azure Monitor diagnostic settings.
- Application Insights.
- Container Registries.

I generally organize these resources into reusable Terraform modules.

For example, when provisioning an AKS environment, I can create the required Resource Group, networking components, AKS cluster, node pools, managed identity integration, and monitoring configuration through Terraform.

I also maintain remote state in Azure Storage and execute Terraform plan and apply through controlled Azure DevOps pipelines.

My objective is to ensure that infrastructure is repeatable, version-controlled, and consistent across environments."


| Priority | Topic                      | Must know                                    |
| -------- | -------------------------- | -------------------------------------------- |
| 1        | ReactJS CI/CD              | npm ci, npm run build, artifact              |
| 2        | Azure DevOps Library       | Variable Groups, Secure Files                |
| 3        | Task Groups                | Reusable Classic pipeline tasks              |
| 4        | RBAC                       | Reader, Contributor, Owner, managed identity |
| 5        | Docker                     | Multi-stage Dockerfile, COPY --from          |
| 6        | ACR + AKS                  | Image push, pull, deployment                 |
| 7        | Helm                       | Chart.yaml, values.yaml, templates           |
| 8        | Kubernetes troubleshooting | Pod → Service → Ingress → DNS                |
| 9        | Terraform                  | Modules, count, for_each, import             |
| 10       | Terraform drift            | Plan, refresh-only, state reconciliation     |
