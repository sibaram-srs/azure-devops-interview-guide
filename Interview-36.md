# **LTM – Senior Software Engineer Interview Preparation**

## **Section 1: Introduction and Java Microservices CI/CD**

### **1. Please start with your introduction, total experience, and current role.**

**Answer to speak:**

"Sure. I have around [X years] of experience in IT, primarily focused on DevOps engineering, cloud infrastructure, CI/CD automation, and container orchestration.

Currently, I am working with Ericsson as a DevOps Engineer, where my responsibilities include managing and automating cloud infrastructure, implementing CI/CD pipelines, and supporting application deployment and operational activities.

On the cloud side, I primarily work with Microsoft Azure services such as Virtual Machines, Virtual Networks, Storage Accounts, Key Vault, Azure App Services, and AKS.

For Infrastructure as Code, I work with Terraform to provision and manage infrastructure in a consistent and automated manner.

On the CI/CD side, I work with Azure DevOps pipelines, where I handle source code integration, build automation, code quality checks, artifact management, and application deployments.

I also work with Docker and Kubernetes for containerizing applications and managing their deployments on AKS.

From the DevSecOps perspective, I understand the importance of integrating tools such as SonarQube, security scanning tools, and container image scanning into CI/CD pipelines.

Apart from implementation, I also handle deployment failures, infrastructure troubleshooting, monitoring, production support, and coordination with development and QA teams.

My overall focus is to improve deployment automation, maintain infrastructure reliability, and ensure secure and consistent application delivery."

### **2. Do you have experience on the application side of CI/CD, specifically creating pipelines for Java-based microservices?**

**Answer to speak:**

"Yes, I have worked on the application CI/CD side, primarily from the DevOps and automation perspective.

My responsibility is to build and maintain pipelines that allow development teams to build, test, package, scan, and deploy their applications consistently.

For Java-based microservices, I generally work with Maven or Gradle as the build tool.

The pipeline starts when developers commit code into the Git repository. Azure DevOps checks out the code, resolves dependencies, compiles the application, and executes unit tests.

After that, we integrate SonarQube for static code analysis and perform the required security and dependency checks.

Once all quality gates are passed, we package the application into a JAR file, build a Docker image, and push the image to Azure Container Registry.

Finally, the deployment pipeline deploys the image to the target Kubernetes environment, such as AKS.

My primary responsibility is pipeline automation, integration of DevSecOps tools, deployment configuration, and troubleshooting. Application developers remain responsible for the application code and business logic."

### **3. Can you provide an overview of what your Java microservices CI/CD pipeline looks like stage-by-stage?**

**Answer to speak:**

"Yes. For a Java-based microservices application, I generally design the CI/CD pipeline in multiple stages.

**Stage 1 – Source Code Checkout**

The pipeline gets triggered when developers push code or raise a pull request in Azure Repos.

We check out the source code from the Git repository.

**Stage 2 – Build and Dependency Management**

We use Maven or Gradle to resolve dependencies and compile the Java application.

For Maven, we generally execute:

`mvn clean package`

**Stage 3 – Unit Testing**

We execute unit tests using JUnit or TestNG.

The test results are published into Azure DevOps so that the team can review the results.

**Stage 4 – Code Quality Analysis**

We integrate SonarQube to perform static code analysis.

It identifies code smells, bugs, security vulnerabilities, and code coverage issues.

We configure a Quality Gate so that the pipeline can fail if the code does not meet the defined quality standards.

**Stage 5 – Security Scanning**

We perform dependency and source-code security scanning using tools such as Snyk, OWASP Dependency-Check, or other approved security scanners.

**Stage 6 – Artifact Publishing**

Once the build and quality checks are successful, we publish the generated JAR file as a pipeline artifact.

**Stage 7 – Docker Image Creation**

We use a Dockerfile to package the Java application into a container image.

We tag the image using a unique build number or application version.

**Stage 8 – Container Image Scanning and Push**

We scan the Docker image for vulnerabilities using tools such as Trivy and push the approved image to Azure Container Registry.

**Stage 9 – Deployment**

The CD pipeline deploys the container image to AKS using Kubernetes manifests, Helm charts, or an approved GitOps workflow.

**Stage 10 – Post-Deployment Validation**

Finally, we validate the deployment using Kubernetes rollout status, application health endpoints, monitoring dashboards, and application logs.

If everything is successful, the deployment is considered complete.

For Production, I also include approval gates and controlled deployment strategies."

**Architecture to remember:**

**Git Repository – Azure Repos**

Feature Branch / Pull Request

**Build – Maven / Gradle**

**JUnit**

Unit Testing

**SonarQube**

Code Quality / SAST

**JAR Artifact**

**Docker Build + Trivy Scan**

**Azure Container Registry**

**AKS Deployment – Helm / YAML**

**Health Checks + Monitoring**

### **4. What does your branching strategy look like normally, and how does code flow from a feature branch to main?**

**Answer to speak:**

"We generally follow a Git-based branching strategy with feature branches, a shared development or integration branch where applicable, and a protected main branch.

For example, when a developer starts working on a new feature, they create a feature branch from the agreed integration branch.

They make their code changes, commit regularly, and push the feature branch to the remote repository.

Once the feature is ready, they raise a Pull Request against the target integration branch.

The PR triggers automated validation such as compilation, unit testing, SonarQube analysis, and security checks.

After successful validation and the required code reviews, the PR is merged.

Once the integrated changes are tested and approved, we promote the release through the main branch according to our release strategy.

For production releases, we create a versioned release or tag and deploy the corresponding artifact.

We also ensure that the main branch is protected against direct unauthorized commits.

The objective is to maintain code quality, controlled integration, and traceability throughout the delivery process."

### **5. If two features are being developed simultaneously and one feature is ready while the other is not, how do you handle moving only the working feature into production in your current strategy?**

**Answer to speak:**

"In this situation, I would avoid merging incomplete feature code into the production release.

The approach depends on how the features are managed in the repository.

Ideally, each feature should be developed in an independent feature branch and integrated through separate Pull Requests.

Suppose Feature A is ready and Feature B is still under development.

I would validate Feature A independently and merge only its changes into the release branch.

Feature B would remain in its feature branch until it is ready.

If both features have already been merged into a common integration branch, I would avoid promoting that entire branch directly to production.

Instead, I would use a release branch containing only the approved changes, or selectively cherry-pick the required commits after verifying their dependencies.

We can also use feature flags to keep incomplete functionality disabled, but feature flags should not be used as a substitute for proper release isolation.

My preferred approach is independent feature branches, small PRs, and controlled release promotion."

### **6. What is the purpose of using a Pull Request (PR)?**

**Answer to speak:**

"A Pull Request is a mechanism used to review and validate code changes before merging them into a shared branch such as main or develop.

The main purpose is to maintain code quality, collaboration, security, and controlled code integration.

When a developer raises a PR, other developers or designated reviewers can review the changes, suggest modifications, and approve the implementation.

We can also configure automated validations such as unit tests, code quality analysis, security scanning, and build validation.

For example, if a developer introduces a code change that contains a potential security vulnerability or breaks an existing unit test, the PR validation can identify the issue before the code reaches the main branch.

PRs also provide traceability because we can track who created the change, who reviewed it, and when it was merged.

So, I consider Pull Requests an important quality and governance checkpoint in the CI/CD process."

### **7. How do you set up PR policies/rules in your pipeline, and what specific approvals or access checks are required before merging into main?**

**Answer to speak:**

"In Azure DevOps, I configure branch policies on the target branch, particularly main, to ensure that code cannot be merged without satisfying the required checks.

The first policy I configure is the minimum number of required reviewers.

For example, we can require at least two reviewers, depending on the project's governance requirements.

Second, I configure the requirement for linked work items so that code changes can be traced back to user stories or development tasks.

Third, I enable build validation so that every PR automatically triggers the CI pipeline.

That pipeline executes compilation, unit tests, SonarQube analysis, and the required security checks.

I can also configure comment resolution requirements so that reviewers' feedback must be addressed before merging.

For sensitive repositories, I configure restrictions on who can bypass policies or complete PRs.

I also ensure that developers do not have unrestricted direct push permissions to the main branch.

Finally, only authorized users or groups should have permission to approve and complete PRs.

The objective is to ensure that only reviewed, tested, and policy-compliant code reaches the protected branch."

**Important Azure DevOps distinction:** PR policies are configured under Repos → Branches → Branch policies. Build validation invokes the pipeline; approvals and checks on deployment environments are separate controls.

## **Section 2: SonarQube, Unit Testing and Code Quality**

### **8. If given a new SonarQube instance, how do you integrate it into Azure DevOps pipelines?**

**Answer to speak:**

"If I receive a new SonarQube instance, I would integrate it with Azure DevOps in a few steps.

First, I verify that the SonarQube server is accessible from the Azure DevOps agent and that the required project permissions are available.

Second, I create a project in SonarQube and generate a project token with the minimum required permissions.

Third, I go to Azure DevOps and configure a SonarQube service connection under Project Settings → Service connections.

I provide the SonarQube server URL and authentication token.

Next, I install or configure the SonarQube Azure DevOps extension and add the required tasks into the pipeline.

For a Java Maven application, the pipeline typically contains:

1. Prepare Analysis Configuration.
2. Maven build and unit tests with SonarQube analysis.
3. Publish Quality Gate Result.

I configure the project key, analysis settings, and required exclusions if necessary.

Once the analysis is completed, the results are sent to the SonarQube server.

Finally, I configure the Quality Gate so that the pipeline can be prevented from proceeding when the configured quality conditions are not met.

I also verify that the SonarQube dashboard displays the analysis results correctly."

**Example Azure DevOps YAML:**

```
steps:
- task: SonarQubePrepare@7
  inputs:
    SonarQube: 'SonarQube-Service'
    scannerMode: 'other'
    extraProperties: |
      sonar.projectKey=my-java-service
      sonar.sources=src/main/java
      sonar.tests=src/test/java

- task: Maven@4
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'clean verify sonar:sonar'
    options: '-DskipTests=false'

- task: SonarQubePublish@7
  inputs:
    pollingTimeoutSec: '300'
```

*Note: The example assumes a compatible SonarQube Maven scanner configuration and a supported Azure DevOps extension version.*

### **9. Have you used the SonarQube dashboard, and what is the main purpose of using SonarQube to find vulnerabilities inside the code?**

**Answer to speak:**

"Yes, I am familiar with the SonarQube dashboard and its role in maintaining application code quality.

The main purpose of SonarQube is to perform static code analysis and identify potential issues in the source code without executing the application.

It helps identify several categories of issues.

First, Bugs: These are coding issues that may cause unexpected application behavior.

Second, Vulnerabilities: These are security weaknesses in the application code that could potentially be exploited.

Third, Code Smells: These are maintainability issues that make the code difficult to understand or maintain.

It also provides information about code coverage, duplicated code, security hotspots, and technical debt.

For example, in a Java application, SonarQube may identify SQL injection risks, hardcoded credentials, weak cryptographic practices, or insecure coding patterns, depending on the language analyzer and configured rules.

On the dashboard, I mainly review the Quality Gate status, new code issues, vulnerability counts, code coverage, and maintainability metrics.

My objective is to catch potential issues early in the development lifecycle rather than discovering them after production deployment."

### **10. How do you execute unit testing as part of your pipeline for Java applications or custom applications?**

**Answer to speak:**

"For Java applications, we generally use JUnit or TestNG for unit testing.

In a Maven-based project, unit tests are usually located under the src/test/java directory.

During the CI pipeline, I execute the Maven build with the test lifecycle.

For example:

`mvn clean verify`

This command compiles the application, executes the applicable tests, and performs the verification phase.

If any unit test fails, Maven returns a non-zero exit code, and the pipeline fails.

We also publish the test results into Azure DevOps using the JUnit test result publishing task so that developers can review failed test cases.

For code coverage, we can integrate JaCoCo.

The generated coverage report can also be consumed by SonarQube.

For custom applications, the testing framework depends on the programming language. For example, Python applications may use pytest, while JavaScript applications may use Jest.

The overall objective is to make unit testing an automated quality gate before creating and deploying the release artifact."

**Useful Maven commands:**

| Command             | Purpose                                |
| ------------------- | -------------------------------------- |
| `mvn clean compile` | Clean and compile                      |
| `mvn test`          | Execute unit tests                     |
| `mvn package`       | Package the application                |
| `mvn clean verify`  | Execute lifecycle through verification |
| `mvn clean package` | Build and package the application      |

## **Section 3: Docker – Containerization and Optimization**

### **11. By default, under which user privileges does a Docker container run, and how do you disable root access or specify a non-root user inside a Dockerfile?**

**Answer to speak:**

"By default, a Docker container runs as the root user if the Dockerfile does not specify another user and the base image does not define a different default user.

Running containers as root can introduce security risks because a compromised application may gain unnecessary privileges inside the container.

To follow security best practices, I prefer running application containers using a dedicated non-root user.

We can achieve this by creating a user inside the Dockerfile and specifying it using the USER instruction.

For example, in a Python application:

```
FROM python:3.12-slim

RUN useradd -m appuser

WORKDIR /app

COPY . .

RUN chown -R appuser:appuser /app

USER appuser

CMD ["python", "app.py"]
```

Here, the container runs as appuser instead of root.

We can also verify the running user using:

`docker exec <container-name> whoami`

For Kubernetes, I additionally configure securityContext with runAsNonRoot and runAsUser to enforce non-root execution at the pod level.

This reduces the security attack surface and follows container security best practices."

### **12. Have you used a multi-stage Dockerfile, and what is the exact syntax to copy an artifact from a previous build stage into the current stage?**

**Answer to speak:**

"Yes, I am familiar with multi-stage Docker builds.

The main purpose of a multi-stage Dockerfile is to separate the build environment from the final runtime environment.

For example, while building a Java application, we need Maven and JDK tools to compile the source code.

However, we don't need Maven or all the build dependencies inside the final production container.

So, we create one stage for building the application and another stage for running it.

The important syntax is:

`COPY --from=build`

Here, build is the name of the previous stage.

For example:

```
# Build stage
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

In this example, the first stage compiles the Java application and generates the JAR file.

The second stage copies only the generated JAR from the build stage.

This keeps the final image smaller and avoids including unnecessary build tools in the production container."

Remember this syntax

```
COPY --from=build /source/path /destination/path
```

### **13. What is the purpose of ENTRYPOINT, and how does it differ from CMD in a Dockerfile?**

**Answer to speak:**

"Both ENTRYPOINT and CMD are used to define how a container starts, but they serve slightly different purposes.

ENTRYPOINT defines the main executable that should run when the container starts.

CMD provides the default command or default arguments for that executable.

For example:

```
ENTRYPOINT ["java", "-jar"]
CMD ["app.jar"]
```

When the container starts, Docker executes:

`java -jar app.jar`

If I run the container with a different command-line argument, the CMD arguments can be replaced while the ENTRYPOINT remains unchanged.

For example:

`docker run myapp another.jar`

This executes `java -jar another.jar`.

If I define only CMD, the default command itself can be replaced when starting the container.

In real-world application containers, I commonly use ENTRYPOINT for the main application executable and CMD for default arguments."

**Quick comparison:**

| ENTRYPOINT                 | CMD                                  |
| -------------------------- | ------------------------------------ |
| Defines main executable    | Defines default command or arguments |
| Normally remains fixed     | Can be overridden at runtime         |
| Commonly used with CMD     | Can work independently               |
| Can use exec or shell form | Can use exec or shell form           |

### **14. What is the difference between the ADD and COPY commands in a Dockerfile?**

**Answer to speak:**

"Both ADD and COPY are Dockerfile instructions used to copy files from the build context into the Docker image.

However, ADD provides some additional functionality.

COPY is used for straightforward file and directory copying.

ADD can also automatically extract supported local archive files, such as tar archives, into the destination directory. It also supports certain remote URL and Git repository sources.

For example:

`COPY app.jar /app/app.jar`

This simply copies the JAR file into the image.

Whereas:

`ADD application.tar.gz /app/`

can automatically extract the supported tar archive into the destination directory.

My preference is to use COPY whenever I only need to copy files because it is more explicit and predictable.

I use ADD only when I specifically need its additional functionality."

### **15. How do you reduce the size of a Docker image?**

**Answer to speak:**

"There are several techniques I use to optimize Docker image size.

First, I choose lightweight base images, such as slim variants, whenever they are compatible with the application.

Second, I use multi-stage Docker builds to separate the build environment from the final runtime environment.

Third, I avoid installing unnecessary packages and build dependencies in the final image.

Fourth, I use .dockerignore to exclude unnecessary files such as Git history, local dependencies, test reports, and temporary files from the build context.

Fifth, I combine related RUN commands where appropriate and clean package-manager caches.

I also avoid copying the entire source repository into the final production image when only the compiled artifact is required.

For example, in a Java application, I can build the JAR using Maven in the first stage and copy only that JAR into a lightweight JRE-based runtime image.

Apart from reducing image size, these practices improve image security, reduce registry storage, and speed up image pulls during Kubernetes deployments."

### **16. Are you aware of ARG and ENV in Docker?**

**Answer to speak:**

"Yes. ARG and ENV are both used to define variables in a Dockerfile, but their scope and purpose are different.

ARG defines build-time variables. These are primarily available during the Docker image build process.

ENV defines environment variables that are available in the resulting image and can be accessed by the application when the container runs.

For example:

```
ARG APP_VERSION=1.0

ENV APP_ENV=production

RUN echo "Building version $APP_VERSION"

CMD ["java", "-jar", "app.jar"]
```

Here, APP_VERSION is a build argument, whereas APP_ENV is an environment variable available in the running container.

We can override ARG during the build:

`docker build --build-arg APP_VERSION=2.0 -t myapp .`

We can override ENV when starting a container:

`docker run -e APP_ENV=development myapp`

One important security consideration is that we should never store passwords, access tokens, or sensitive credentials directly in ARG or ENV.

For sensitive build-time information, I prefer Docker BuildKit secret mounts. For runtime secrets, I use Azure Key Vault or Kubernetes secret integration."

**Interview comparison:**

| ARG                                    | ENV                                                               |
| -------------------------------------- | ----------------------------------------------------------------- |
| Build-time variable                    | Environment variable                                              |
| Available during build                 | Available during build and in the resulting container environment |
| Not automatically available at runtime | Available at runtime                                              |
| Override using `--build-arg`           | Override using `docker run -e`                                    |
| Not a secure secret store              | Not a secure secret store                                         |

## **Section 4: Kubernetes – Application Startup, Policies and Security**

### **17. If an application takes 5 minutes to start serving traffic after deployment, how do you inform the Kubernetes cluster not to send any traffic to the pod for the first 5 minutes?**

**Answer to speak:**

"I would configure a Kubernetes Readiness Probe.

A readiness probe tells Kubernetes whether a container is ready to receive application traffic.

If my application requires approximately five minutes to initialize, I can configure an initialDelaySeconds value of 300 seconds.

During this initial period, Kubernetes will not consider the container ready, so the Kubernetes Service will not route normal traffic to that pod through its endpoints.

For example:

```
readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 300
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
```

Here, Kubernetes starts checking the health endpoint after five minutes.

However, I would also prefer configuring a startup probe for applications with long initialization times.

The startup probe protects slow-starting containers from being prematurely restarted by liveness probe failures.

Once the startup probe succeeds, readiness and liveness checks can operate normally.

One important point is that a fixed 300-second delay is not always ideal. If the application starts in two minutes, it unnecessarily delays traffic. A health-based readiness probe is generally better because it sends traffic as soon as the application is actually ready."

**Remember the difference:**

| Probe           | Purpose                                          |
| --------------- | ------------------------------------------------ |
| Startup Probe   | Checks whether application startup has completed |
| Readiness Probe | Determines whether pod can receive traffic       |
| Liveness Probe  | Determines whether container should be restarted |

**Recommended configuration for slow-starting applications**

```
startupProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10
  failureThreshold: 30

readinessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /health/live
    port: 8080
  periodSeconds: 20
```

The startup probe allows up to approximately five minutes for startup checks. Readiness controls traffic eligibility after startup.

### **18. Have you used any cluster policy management tools with your Kubernetes cluster (e.g., enforcing pod naming conventions)?**

**Answer to speak:**

"Yes, I understand Kubernetes policy management and how it can be used to enforce organizational standards across a cluster.

For example, in an enterprise Kubernetes environment, we may want to ensure that applications follow naming conventions, use approved container registries, run as non-root users, and define appropriate resource limits.

For policy enforcement, we can use tools such as Open Policy Agent with Gatekeeper or Kyverno.

These tools allow us to define policies that are evaluated when Kubernetes resources are created or updated.

For example, we can create a policy that rejects pods using images from unapproved registries.

We can also enforce mandatory labels, security contexts, and resource requests and limits.

If the interviewer specifically asks about naming conventions, I would explain that we can validate Kubernetes resource metadata against an approved naming pattern through an admission policy.

This helps maintain governance and consistency across multiple development teams."

### **19. Where do you integrate SAST and DAST in your pipeline?**

**Answer to speak:**

"I integrate SAST and DAST at different stages of the CI/CD lifecycle because they identify different types of security issues.

SAST stands for Static Application Security Testing.

It analyzes source code without executing the application.

I generally integrate SAST during the CI stage, after source code checkout and before the application is promoted to the artifact or deployment stage.

Tools such as SonarQube, Checkmarx, and Semgrep can be used for this purpose.

DAST stands for Dynamic Application Security Testing.

It tests the running application from an external perspective to identify security vulnerabilities.

I generally integrate DAST after deploying the application to a test or staging environment.

For example, OWASP ZAP can scan the running application for common security issues.

If critical vulnerabilities are identified, the pipeline can fail or block production promotion according to the organization's security policy.

So, SAST checks the source code, whereas DAST checks the running application."

**Where security scanning fits into CI/CD**

**Code Checkout**

**SAST + SCA**

SonarQube / Semgrep / Dependency scanning

**Build + Docker Image Scan**

**Deploy to QA / Staging**

**DAST – OWASP ZAP**

Tests running application

**Security Approval → Production**

### **20. What tools have you used for SAST/DAST, and can you give examples of vulnerabilities identified?**

**Answer to speak:**

"For static application security testing, I am familiar with SonarQube, Checkmarx, and Semgrep.

For dependency scanning, I work with tools such as Snyk and OWASP Dependency-Check.

For dynamic application security testing, OWASP ZAP is one of the tools I use in the testing workflow.

Some examples of vulnerabilities these tools can help identify include:

**SAST:**

- SQL injection vulnerabilities caused by unsafe query construction.
- Hardcoded passwords or credentials.
- Insecure cryptographic algorithms.
- Improper input validation.
- Potentially unsafe coding patterns.

**DAST:**

- Cross-Site Scripting, or XSS.
- Missing security headers.
- Insecure cookie configurations.
- Authentication and session-management weaknesses.
- Certain injection vulnerabilities observable through application behavior.

For example, suppose an application uses user-supplied input directly in a SQL query.

A SAST tool may identify the unsafe query construction during code analysis.

A DAST scanner may also identify a SQL injection vulnerability by testing the running application with controlled inputs.

After identifying an issue, I work with the development team to understand its severity, prioritize remediation, and rerun the security scan before releasing the application."

### **21. Have you used Open Policy Agent?**

**Answer to speak:**

"Yes, I am familiar with Open Policy Agent, commonly known as OPA.

OPA is a general-purpose policy engine that allows organizations to define and enforce policies using a declarative language called Rego.

In Kubernetes, OPA can be integrated with the API server through Gatekeeper, which acts as an admission control mechanism.

For example, suppose our organization wants to ensure that every application pod must have mandatory labels, must not run as root, and must use images from an approved container registry.

We can define these policies using Gatekeeper constraints and constraint templates.

Whenever a developer tries to create or update a Kubernetes resource, Gatekeeper evaluates the resource against the configured policies.

If the resource violates an enforced policy, the admission request can be rejected.

OPA can also be used outside Kubernetes for infrastructure and application authorization decisions.

The main benefit is centralized, consistent policy enforcement rather than relying only on individual developers to follow security standards."

**One technical distinction worth remembering:**

- OPA = Policy engine.
- Rego = Policy language.
- Gatekeeper = Kubernetes admission-policy integration for OPA.
- Kyverno = Alternative Kubernetes-native policy engine.

## **Section 5: Terraform – Multi-Region Architecture and Cost Management**

### **22. If infrastructure is running in one region and you want to replicate the exact same environment into a new region, what is the best approach using Terraform modular structure?**

**Answer to speak:**

"I would use a reusable Terraform modular structure with region-specific configuration.

The main objective is to avoid duplicating the entire Terraform code for every region.

For example, suppose we have an existing infrastructure in Central India and now we want to deploy the same architecture in South India.

I would first identify the reusable infrastructure components, such as:

- Virtual Network.
- Subnets.
- Network Security Groups.
- Virtual Machines or AKS.
- Storage Accounts.
- Key Vault.
- Load Balancer and other required resources.

I would create reusable Terraform modules for these components.

Then I would create separate environment and regional configurations that call the same modules with different input variables.

For example, the module structure could look like this:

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
│   └── keyvault/
│
├── environments/
│   ├── centralindia/
│   │   ├── main.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   │
│   └── southindia/
│       ├── main.tf
│       ├── terraform.tfvars
│       └── backend.tf
```

Both regions would call the same modules but pass different values for region, resource names, IP address ranges, and other region-specific configurations.

For example:

```
module "networking" {
  source = "../../modules/networking"

  location            = "South India"
  resource_group_name = "rg-prod-south"
  vnet_cidr           = ["10.20.0.0/16"]
}
```

I would also use separate Terraform state files or backend state keys for each regional deployment to avoid accidentally modifying the existing region's infrastructure.

Before deploying, I would run Terraform plan and validate the proposed changes.

One important point is that replicating the same Terraform configuration does not automatically replicate application data or database contents. Those require separate data replication and disaster recovery strategies.

This modular approach makes multi-region deployments repeatable, maintainable, and easier to manage."

### **23. Have you used any cost management or estimation tools before creating infrastructure?**

**Answer to speak:**

"Yes, cost estimation is an important part of infrastructure planning, especially when provisioning resources across multiple Azure environments.

Before provisioning infrastructure, I prefer using the Azure Pricing Calculator to estimate the expected monthly cost.

For example, if we are planning to deploy AKS, Virtual Machines, Storage Accounts, and Azure Firewall, I can estimate the cost based on the selected region, VM sizes, storage capacity, and expected usage.

For Terraform-based infrastructure, we can also use tools such as Infracost to estimate infrastructure costs directly from Terraform configuration.

It can integrate into Azure DevOps pipelines and provide a cost breakdown during Pull Request validation.

For example, if a developer changes a VM SKU or increases the number of AKS nodes, Infracost can highlight the estimated cost difference before the infrastructure is deployed.

After deployment, I use Azure Cost Management to monitor actual consumption, analyze spending trends, and identify optimization opportunities.

I also prefer configuring budgets, alerts, resource tagging, and appropriate autoscaling policies.

The objective is to identify unexpected costs early and maintain financial visibility across environments."

### **24. If you generate a terraform plan today, how do you save and reuse that exact plan file a week later without regenerating or re-running the plan stage?**

**Answer to speak:**

"I would use Terraform's saved plan functionality.

Instead of generating a normal plan output only for review, I generate a saved binary plan file using the `-out` option.

For example:

`terraform plan -out=tfplan`

This creates a binary plan file containing the exact set of proposed infrastructure actions based on the configuration, state, and provider information at the time of planning.

I would then publish this plan file as a pipeline artifact in Azure DevOps.

A week later, if the plan is still valid, the deployment pipeline can download the same artifact and execute:

`terraform apply tfplan`

This applies the saved plan without generating a new plan.

However, there are some important considerations.

First, saved plans can become stale if the infrastructure state changes after the plan is generated.

Second, the Terraform configuration, provider versions, and backend state must remain compatible.

Third, saved plan files may contain sensitive information, so I would store them securely with restricted access and appropriate retention.

For a production environment, I would also consider plan expiry and approval policies.

If the plan is stale or the infrastructure has changed, I would generate a new plan rather than blindly applying the old one.

So, the key commands are `terraform plan -out=tfplan` and `terraform apply tfplan`."

**Practical Azure DevOps example:**

```

stages:
- stage: TerraformPlan
  jobs:
  - job: Plan
    steps:
    - script: |
        terraform init
        terraform plan -out=tfplan
      displayName: Terraform Plan

    - publish: tfplan
      artifact: terraform-plan

- stage: TerraformApply
  dependsOn: TerraformPlan
  jobs:
  - deployment: Apply
    environment: production
    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: terraform-plan

          - script: |
              terraform init
              terraform apply -input=false "$(Pipeline.Workspace)/terraform-plan/tfplan"
            displayName: Apply Saved Plan

```

# **Final LTM Interview Revision – Important Concepts**

Bhai, these are the technical differences you should be able to explain without hesitation. LTM interviewers may ask follow-up questions immediately after your initial answer.

| Topic                | What you must remember                                       |
| -------------------- | ------------------------------------------------------------ |
| CI vs CD             | CI builds and validates; CD deploys                          |
| Maven                | Build and dependency management                              |
| JUnit                | Java unit testing                                            |
| SonarQube            | Static code analysis and quality gates                       |
| Pull Request         | Review and controlled merging                                |
| Cherry-pick          | Selectively move specific commits                            |
| Docker USER          | Run containers with non-root privileges                      |
| Multi-stage build    | Separate build and runtime images                            |
| ENTRYPOINT           | Main container executable                                    |
| CMD                  | Default command or arguments                                 |
| ADD vs COPY          | ADD has additional extraction and remote-source capabilities |
| ARG vs ENV           | Build-time argument vs runtime environment variable          |
| Startup Probe        | Protects slow-starting applications                          |
| Readiness Probe      | Controls traffic eligibility                                 |
| Liveness Probe       | Detects containers that need restarting                      |
| OPA                  | Policy engine                                                |
| Gatekeeper           | OPA integration for Kubernetes admission control             |
| SAST                 | Analyze source code                                          |
| DAST                 | Test running application                                     |
| Terraform Modules    | Reusable infrastructure components                           |
| Infracost            | Terraform infrastructure cost estimation                     |
| Saved Terraform Plan | `terraform plan -out=tfplan`                                 |

## **5 scenario-based questions I would especially prepare**

These are particularly important because they test practical troubleshooting rather than definitions.

**1. A pipeline is successful, but the application is not accessible in AKS. What will you check?**

Check pod status, container logs, readiness probes, Service endpoints, Ingress configuration, network policies, and application health.

**2. SonarQube reports a Quality Gate failure. Can you deploy anyway?**

Not through the normal governed pipeline. I would investigate the failed conditions, coordinate remediation, and allow exceptions only through an authorized security or engineering approval process.

**3. Docker image scanning identifies a critical vulnerability. What will you do?**

Identify the vulnerable package or base image, upgrade or replace it, rebuild the image, scan it again, and prevent promotion until the required security policy is satisfied.

**4. Terraform plan was generated one week ago, but someone manually changed an Azure resource. Can you apply the old plan?**

I would not blindly apply it. Terraform may reject the saved plan as stale if the state has changed. I would investigate the drift and generate a fresh plan if necessary.

**5. Two microservices require different resource configurations in AKS. How would you manage them?**

I would configure individual Deployments with appropriate CPU and memory requests and limits, use namespaces and workload scheduling controls where required, and use separate node pools if there are different compute or isolation requirements.
