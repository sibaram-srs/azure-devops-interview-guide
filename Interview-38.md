# **HCL Azure Release Engineer – Advanced Interview Questions **

## **Part 1 – Introduction and Azure Landing Zone**

### **1. Can you start with your introduction?**

**Answer to speak:**

"Hi, thank you for giving me this opportunity.

I am a DevOps and Cloud Engineer currently working with Ericsson. My experience is primarily focused on Azure cloud infrastructure, Infrastructure as Code, CI/CD automation, and cloud operations.

In my current role, I work with Azure DevOps for managing CI/CD pipelines and Terraform for automating infrastructure provisioning.

I have worked with Azure infrastructure components such as Virtual Machines, Virtual Networks, Subnets, Network Security Groups, Storage Accounts, Key Vault, and other cloud resources.

I am also familiar with Azure networking concepts, including Hub and Spoke architecture, VNet Peering, Private Endpoints, and centralized network security.

From the DevOps perspective, I work with Git-based workflows, pull requests, code reviews, Terraform modules, remote state management, and deployment approvals.

I also have knowledge of Docker and Kubernetes, particularly application deployment and troubleshooting in AKS environments.

Apart from implementation, I am interested in improving automation, maintaining infrastructure consistency, troubleshooting production issues, and following security and governance best practices.

Going forward, I am looking for an opportunity where I can take more ownership of Azure infrastructure automation, release engineering, and platform operations."

*Adjust the experience duration and project claims to match your actual work.*

### **2. In an enterprise-grade Azure Landing Zone, what are the key components that should be present to design it?**

**Answer to speak:**

"An Azure Landing Zone is a standardized foundation for deploying and managing enterprise workloads in Azure.

When designing an enterprise Landing Zone, I consider several important components.

**1. Management Group and Subscription Structure**

We establish a management group hierarchy and organize subscriptions based on platform services and application workloads.

**2. Identity and Access Management**

We integrate Microsoft Entra ID, RBAC, Managed Identities, Privileged Identity Management, and least-privilege access.

**3. Network Architecture**

We establish Hub and Spoke networking, VNets, subnets, Azure Firewall, VPN Gateway or ExpressRoute, DNS, Private Endpoints, and network routing.

**4. Security and Governance**

We implement Azure Policy, resource locks, security baselines, Defender for Cloud, and compliance controls.

**5. Management and Monitoring**

We configure Azure Monitor, Log Analytics Workspace, diagnostic settings, alerts, and centralized logging.

**6. Infrastructure Automation**

We use Terraform, Bicep, or ARM templates to standardize infrastructure provisioning.

**7. Business Continuity**

We consider backup, disaster recovery, availability zones, and regional recovery requirements.

**8. Connectivity and DNS**

We design internal DNS resolution, private DNS zones, DNS forwarding, and connectivity between on-premises and Azure environments.

The objective is to establish a secure, scalable, governed, and automated foundation before onboarding application workloads."

### **3. If you are asked to place a DNS-based solution into your Landing Zone, where will it lie (in which network/subscription)?**

**Answer to speak:**

"It depends on the type of DNS service and the responsibility of that DNS solution.

For centralized enterprise DNS resolution, I would generally place the DNS infrastructure in the Connectivity subscription.

For example, if we are deploying Azure DNS Private Resolver or centralized DNS forwarding infrastructure, it would typically be associated with the Hub networking architecture.

The Hub provides centralized network services to multiple Spoke VNets.

However, Private DNS Zones are different. They are Azure resources and can be managed centrally in the Connectivity subscription or another designated shared-services subscription, depending on the organization's DNS architecture.

The important point is to centralize DNS management and provide consistent name resolution across the Landing Zone."

### **4. Under which subscription should the DNS solution reside?**

**Answer to speak:**

"Typically, the DNS infrastructure is placed in the Connectivity subscription under the Platform Landing Zone.

For example, we can deploy Azure DNS Private Resolver in the Hub VNet, which is hosted in the Connectivity subscription.

We can also manage centralized Private DNS Zones and DNS forwarding configurations through that platform subscription.

However, the final placement depends on the organization's Landing Zone design and the DNS service being deployed."

### **5. Why would you not place the DNS solution into the Identity subscription?**

**Answer to speak:**

"The reason is separation of responsibilities.

The Identity subscription is generally intended for identity-related platform services, such as Domain Controllers, Active Directory Domain Services, and related identity infrastructure.

DNS is primarily a connectivity and name-resolution service.

In an enterprise Landing Zone, we generally place shared networking and connectivity services in the Connectivity subscription.

This provides centralized management, independent operational ownership, and better separation between identity and networking responsibilities.

However, if a DNS service is tightly integrated with Active Directory, its placement may differ based on the architecture. For example, DNS running on Active Directory domain controllers may reside in the Identity subscription."

**A strong follow-up point:** DNS is not always one single service. Azure DNS Private Resolver, Azure Private DNS Zones, and Active Directory-integrated DNS have different deployment and ownership considerations.

### **6. Are you aware of the design areas in an Azure Landing Zone, and what are those design areas?**

**Answer to speak:**

"Yes. Microsoft Azure Landing Zone architecture is organized around eight main design areas.

| Design area                                       | What it covers                                                   |
| ------------------------------------------------- | ---------------------------------------------------------------- |
| 1. Billing and Microsoft Entra tenant             | Tenant structure, billing accounts and subscription governance   |
| 2. Identity and Access Management                 | Authentication, authorization, RBAC and identity integration     |
| 3. Management Group and Subscription Organization | Hierarchy, subscription placement and management boundaries      |
| 4. Network Topology and Connectivity              | Hub-Spoke, Virtual WAN, DNS, routing and connectivity            |
| 5. Security                                       | Security controls, Defender for Cloud and threat protection      |
| 6. Management                                     | Monitoring, logging, operational management and automation       |
| 7. Governance                                     | Azure Policy, compliance, resource standards and cost management |
| 8. Platform Automation and DevOps                 | IaC, deployment pipelines and platform lifecycle automation      |

The purpose of these design areas is to ensure that the organization has a consistent foundation for deploying and managing Azure workloads."

## **Part 2 – Azure Networking and Identity**

### **7. How do you design outbound internet connectivity for a VM in a Spoke VNet so that all traffic is forced to pass through a central Hub Firewall?**

Important architecture scenario

**Answer to speak:**

"I would implement centralized outbound traffic routing using Azure Firewall in the Hub VNet and User Defined Routes in the Spoke VNet.

First, I would deploy Azure Firewall in a dedicated subnet called AzureFirewallSubnet inside the Hub VNet.

Then I would establish VNet Peering between the Hub and Spoke.

Next, I would create a Route Table and configure a default route.

The route would be:

- Address prefix: `0.0.0.0/0`
- Next hop type: `Virtual appliance`
- Next hop IP: Private IP address of Azure Firewall.

Then I would associate this Route Table with the VM's Spoke subnet.

When the VM sends outbound internet traffic, the UDR directs the traffic to Azure Firewall instead of sending it directly to the internet.

Azure Firewall inspects the traffic based on configured network and application rules and allows or denies it.

For internet-bound traffic, Azure Firewall uses its configured outbound connectivity, such as its public IP address.

I would also verify NSG rules, firewall rules, peering configuration, DNS resolution, and routing to ensure connectivity works correctly."


**Terraform example:**

```
resource "azurerm_route" "default_route" {
  name                   = "route-to-firewall"
  resource_group_name    = var.resource_group_name
  route_table_name       = var.route_table_name

  address_prefix         = "0.0.0.0/0"
  next_hop_type          = "VirtualAppliance"
  next_hop_in_ip_address = var.firewall_private_ip
}
```

**Important additional point:** If the requirement is truly all outbound traffic, verify that no unintended routes, public IP-based direct access, or other egress paths bypass the firewall. The default route alone is not a substitute for a complete network security design.

### **8. If you are assigned as an Owner on an Azure Key Vault that contains a certificate, will you be able to access that certificate directly, or do you need any additional permission/modification?**

**Answer to speak:**

"No. Having the Owner role on a Key Vault does not automatically mean that I can read the certificate or access its private key.

Owner is a management-plane role. It provides broad management permissions over the Key Vault resource, but data-plane access is controlled separately.

If the Key Vault is using the Azure RBAC permission model, I need an appropriate data-plane role.

For example, Key Vault Certificates Officer provides certificate management permissions, while Key Vault Certificate User provides permissions to read certificate contents.

If I need to access the secret backing a certificate, such as the private key material where export is permitted, I also need the appropriate secret permissions, such as Key Vault Secrets User.

There can also be additional restrictions related to certificate exportability and key type.

So I would verify the permission model, certificate properties, and data-plane RBAC assignments before attempting to access it."

**Remember this distinction:**

- Owner: Management-plane access.
- Key Vault Certificates Officer: Certificate management.
- Key Vault Certificate User: Certificate data access.
- Key Vault Secrets User: Read secret contents.

A certificate's private key is not necessarily exportable just because the caller has a certificate data-plane role.

### **9. Do you know the difference between Control Plane and Data Plane access in Azure RBAC?**

**Answer to speak:**

"Yes. Azure separates management operations and data access into two planes.

The Control Plane, also called the Management Plane, is used to manage the Azure resource itself.

For example, creating a Storage Account, changing its configuration, updating networking settings, or deleting the resource.

The Data Plane is used to access the actual data stored inside that resource.

For example, uploading or downloading blobs from a Storage Account, reading secrets from Key Vault, or accessing certificates.

For example, Storage Account Contributor provides management permissions on the Storage Account, but it does not automatically grant permission to read blob data.

For blob data access, we need a role such as Storage Blob Data Reader or Storage Blob Data Contributor.

So, management access and data access are separate permission boundaries."

### **10. What is the difference between a Service Principal and a Managed Identity?**

**Answer to speak:**

"Both Service Principal and Managed Identity are application identities in Microsoft Entra ID, but they differ in how credentials and lifecycle are managed.

A Service Principal represents an application identity in a Microsoft Entra tenant.

Traditionally, we authenticate using a client ID and a client secret or certificate.

We need to securely manage credential creation, rotation, and expiration.

Managed Identity is an Azure-managed identity that eliminates the need to maintain credentials manually.

Azure handles the identity's credential lifecycle.

There are two types of Managed Identity: System-assigned and User-assigned.

For example, if an Azure VM needs to access Key Vault, I can enable its Managed Identity and assign the Key Vault Secrets User role.

The VM can then obtain an access token through the Azure identity platform without storing credentials in the application."

| Service Principal                                         | Managed Identity                        |
| --------------------------------------------------------- | --------------------------------------- |
| Application identity                                      | Azure-managed identity                  |
| Often uses secret or certificate; can also use federation | Uses managed credential lifecycle       |
| Credentials need lifecycle management                     | Azure manages credentials               |
| Can be used outside Azure                                 | Commonly used by Azure-hosted workloads |
| Can have workload federation configured                   | Identity itself is managed by Azure     |

### **11. What is the lifecycle of Managed Identities?**

**Answer to speak:**

"The lifecycle depends on whether we use a System-assigned or User-assigned Managed Identity.

For a System-assigned Managed Identity:

1. We enable Managed Identity on an Azure resource such as a VM or App Service.
2. Azure automatically creates the identity in Microsoft Entra ID.
3. We assign the required RBAC permissions.
4. The application requests an access token from the Azure identity endpoint.
5. The application uses that token to access services such as Key Vault or Storage.
6. When the associated Azure resource is deleted, its System-assigned identity is also deleted.

For a User-assigned Managed Identity:

1. We create the identity as a separate Azure resource.
2. We assign the required permissions.
3. We associate it with one or more Azure resources.
4. Those resources use the same identity to authenticate.
5. The identity continues to exist independently until it is explicitly deleted.

The main difference is that System-assigned identity follows the lifecycle of its parent resource, while User-assigned identity has an independent lifecycle."

### **12. How does Workload Identity Federation work, and how is it different from a traditional Service Principal?**

**Answer to speak:**

"Workload Identity Federation allows an external workload to authenticate with Microsoft Entra ID without storing a client secret or certificate.

For example, an Azure DevOps pipeline or a GitHub Actions workflow can obtain an identity token from its identity provider.

Microsoft Entra ID validates that token using a federated identity credential configured on an application or user-assigned Managed Identity.

The configuration contains details such as issuer, subject, and audience.

If the token claims match the configured trust relationship, Entra ID issues an access token for the target Azure resource.

The pipeline can then access Azure resources based on its assigned RBAC permissions.

With traditional Service Principal authentication, we commonly use a client secret or certificate, which needs secure storage and rotation.

With Workload Identity Federation, we avoid long-lived credentials and use short-lived tokens.

This improves security and reduces credential management overhead."

**Important distinction:** A Service Principal is not inherently insecure. Workload Identity Federation is a credential method that can be configured for an application Service Principal, so the two are not mutually exclusive.

## **Part 3 – Advanced Terraform**

### **13. What happens internally when you run the terraform refresh command?**

**Answer to speak:**

"When we run Terraform Refresh, Terraform communicates with the cloud provider APIs and checks the current status and attributes of the resources that are already tracked in the state file.

It reads the actual infrastructure information from Azure and updates the Terraform state file with the latest values.

For example, if someone manually changes a VM's size in the Azure Portal, refresh can detect that the actual VM size is different from the value previously recorded in the state.

However, refresh does not update the Terraform configuration files and does not automatically correct the infrastructure.

It only synchronizes the state with the observed infrastructure."

**Important modern Terraform point:**

The standalone `terraform refresh` command is deprecated. The preferred approach is:

```
terraform plan -refresh-only
```

If you want to review and save the refreshed state:

```
terraform apply -refresh-only
```

This is safer because it lets you review the state changes before recording them.

### **14. Once you identify configuration drift in your state, how do you resolve it?**

**Answer to speak:**

"First, I identify the difference between the Terraform configuration and the actual Azure infrastructure.

I use Terraform Plan to understand which resources or attributes have changed.

Then I determine whether the manual change was intentional or accidental.

If the change is intentional and should be retained, I update the Terraform configuration to match the approved infrastructure state.

If the change is not expected, I review the Terraform plan and restore the resource to the desired configuration through an approved apply.

If the resource was created outside Terraform and is not tracked in the state, I use Terraform Import to bring it under Terraform management.

Finally, I run another Terraform Plan and verify that no unexpected changes remain."

### **15. How do you perform a targeted apply on a specific resource without running the entire configuration?**

**Answer to speak:**

"We can use Terraform's `-target` option to target a particular resource or module.

For example:

```
terraform plan \
  -target=azurerm_virtual_machine.example
```

To apply:

```
terraform apply \
  -target=azurerm_virtual_machine.example
```

If we want to target a resource inside a module, we can use:

```
terraform apply \
  -target=module.vm.azurerm_linux_virtual_machine.example
```

However, targeted operations should be used carefully and only for exceptional situations, such as recovery or troubleshooting.

Terraform may also include dependencies of the targeted resource.

After the targeted apply, I would always run a full Terraform Plan to check whether any remaining changes are pending."

**Interview trap:** Targeting does not guarantee that only one resource will change. Terraform can include dependencies.

### **16. Can Terraform accept configuration files in JSON format instead of .tf or .tfvars?**

**Answer to speak:**

"Yes. Terraform supports both HashiCorp Configuration Language, or HCL, and JSON configuration.

For Terraform configuration, JSON files use the `.tf.json` extension.

For variable values, we can use `.tfvars` or `.tfvars.json`.

For example, we can define resource configurations in a `.tf.json` file and pass variable values through a JSON variable file.

However, I generally prefer HCL because it is easier to read, maintain, and review, especially when working with reusable Terraform modules."

**Example&#x20;**`terraform.tfvars.json`**:**

```
{
  "location": "Central India",
  "vm_size": "Standard_D2s_v5",
  "environment": "dev"
}
```

### **17. If a client uses your VM module to provision 13 VMs simultaneously and the pipeline fails due to a timeout, how can you manage and increase the timeout setting for a specific resource block in Terraform?**

**Answer to speak:**

"Terraform supports resource-specific timeouts through the `timeouts` block, if the particular provider resource supports it.

For example, in an Azure Linux Virtual Machine resource, I can configure a longer create, update, or delete timeout.

```
resource "azurerm_linux_virtual_machine" "vm" {

  name                = var.vm_name
  resource_group_name = var.resource_group_name
  location            = var.location
  size                = var.vm_size

  admin_username = var.admin_username

  network_interface_ids = [
    var.network_interface_id
  ]

  admin_ssh_key {
    username   = var.admin_username
    public_key = var.admin_ssh_public_key
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "0001-com-ubuntu-server-jammy"
    sku       = "22_04-lts"
    version   = "latest"
  }

  timeouts {
    create = "90m"
    update = "90m"
    delete = "60m"
  }
}
```

If we are provisioning 13 VMs simultaneously, I would also check whether the issue is actually due to Azure API throttling, subscription quotas, provider timeouts, or excessive parallel operations.

We can control parallelism using:

```
terraform apply -parallelism=5
```

This reduces concurrent resource operations.

I would first identify the actual cause and then tune the timeout or parallelism rather than simply increasing the timeout."

**Important:** Always check the resource documentation because not every Terraform resource supports every timeout operation.

### **18. In your VM module, how do you handle and pass the passwords for the VMs?**

**Answer to speak:**

"I avoid hardcoding VM passwords directly inside Terraform configuration files.

For Linux VMs, I generally prefer SSH public key authentication.

For Windows VMs or environments requiring passwords, I use secure mechanisms such as Azure Key Vault and sensitive Terraform variables.

The password can be passed into the Terraform module through a sensitive input variable.

For example:

```
variable "admin_password" {
  type      = string
  sensitive = true
}
```

Then inside the VM resource, I pass it through the relevant password argument.

I also ensure that the password is not printed in pipeline logs and that access to Terraform state is restricted, because sensitive values can still be stored in the state file."

### **19. How is the password value fetched from Key Vault and placed into Terraform variables?**

**Answer to speak:**

"There are multiple ways to achieve this.

One approach is to retrieve the password from Azure Key Vault using the Terraform Key Vault data source.

First, I configure the AzureRM provider with an approved identity that has permission to read the required secret.

Then I use the `azurerm_key_vault_secret` data source to retrieve the password.

I pass the secret value into the VM module through a sensitive variable.

For example:"

```
data "azurerm_key_vault" "kv" {
  name                = "kv-dev-platform"
  resource_group_name = "rg-dev-platform"
}

data "azurerm_key_vault_secret" "vm_password" {
  name         = "vm-admin-password"
  key_vault_id = data.azurerm_key_vault.kv.id
}

module "vm" {
  source = "./modules/vm"

  vm_name        = "dev-vm01"
  admin_password = data.azurerm_key_vault_secret.vm_password.value
}
```

"I would also make sure the pipeline identity has the appropriate Key Vault data-plane permissions.

One important consideration is that although the variable is marked sensitive, Terraform may still store its value in the state file. Therefore, I would tightly restrict state access.

For highly sensitive credentials, I would consider avoiding retrieval into Terraform state entirely and use a deployment mechanism that retrieves the secret at runtime, where supported."

### **20. Are Key Vault usernames and passwords created manually beforehand, or shared across VM deployments?**

**Answer to speak:**

"It depends on the organization's security policy and credential management strategy.

Generally, we provision the Key Vault and the required secret-management structure as part of the platform setup.

The credentials may be generated through an approved automation process or provided through a secure onboarding process.

I would not recommend sharing the same administrative password across multiple VMs.

For better security, I prefer unique credentials for each VM or workload, or SSH keys and Managed Identities wherever supported.

We can store the required secrets in Key Vault and retrieve them through an authorized identity.

We should also configure appropriate rotation, auditing, and access restrictions."

### **21. How can you use Terraform to automatically generate a secure random string/password and place it directly into Azure Key Vault without manual intervention?**

**Answer to speak:**

"Terraform provides the Random provider, which allows us to generate random passwords or strings.

We can use the `random_password` resource to generate a strong password and then store it directly in Azure Key Vault using the Key Vault Secret resource.

For example:"

```
resource "random_password" "vm_password" {
  length           = 24
  special          = true
  override_special = "!#$%&*()-_=+[]{}<>:?"
}

resource "azurerm_key_vault_secret" "vm_secret" {
  name         = "vm-admin-password"
  value        = random_password.vm_password.result
  key_vault_id = var.key_vault_id
}
```

"Terraform generates the password, and the generated value is stored as a secret in Key Vault.

We can then reference that secret wherever required.

However, the generated password is also stored in Terraform state, so the remote backend must be secured and state access tightly restricted.

For production, I would also consider a dedicated credential-generation and rotation workflow to avoid unnecessarily exposing passwords to Terraform state."

## **Part 4 – Multi-Subscription Terraform Deployment**

### **22. How can you deploy 5 VMs into 5 different Azure subscriptions using a single Terraform pipeline/module setup?**

Important Terraform architecture question

**Answer to speak:**

"We can achieve this using Terraform provider aliases.

First, we create a reusable VM module that contains the common VM provisioning logic.

Then, in the root Terraform configuration, we define multiple AzureRM provider configurations, each pointing to a different Azure subscription.

We use the `alias` argument to distinguish the providers.

When calling the VM module, we pass the appropriate provider configuration to each module instance.

For example, if we have five subscriptions, we can configure five provider aliases and call the same VM module five times.

This allows us to reuse the same Terraform code while deploying resources into different subscriptions.

The pipeline identity must also have the required permissions on all five subscriptions."

**Example:**

```
provider "azurerm" {
  alias           = "sub1"
  subscription_id = var.subscription_1
  features {}
}

provider "azurerm" {
  alias           = "sub2"
  subscription_id = var.subscription_2
  features {}
}

provider "azurerm" {
  alias           = "sub3"
  subscription_id = var.subscription_3
  features {}
}

provider "azurerm" {
  alias           = "sub4"
  subscription_id = var.subscription_4
  features {}
}

provider "azurerm" {
  alias           = "sub5"
  subscription_id = var.subscription_5
  features {}
}
```

**Calling the same module:**

```
module "vm_sub1" {
  source = "./modules/vm"

  providers = {
    azurerm = azurerm.sub1
  }

  vm_name = "vm-sub1"
}

module "vm_sub2" {
  source = "./modules/vm"

  providers = {
    azurerm = azurerm.sub2
  }

  vm_name = "vm-sub2"
}

module "vm_sub3" {
  source = "./modules/vm"

  providers = {
    azurerm = azurerm.sub3
  }

  vm_name = "vm-sub3"
}

module "vm_sub4" {
  source = "./modules/vm"

  providers = {
    azurerm = azurerm.sub4
  }

  vm_name = "vm-sub4"
}

module "vm_sub5" {
  source = "./modules/vm"

  providers = {
    azurerm = azurerm.sub5
  }

  vm_name = "vm-sub5"
}
```

**Explain this important point:**

"The VM module remains the same. Only the provider configuration changes based on the target subscription."

For production, I would also consider separate state management per subscription or deployment boundary, rather than putting every independently managed subscription into one large state file. We can still orchestrate all deployments through one Azure DevOps pipeline.

## **Part 5 – AKS StatefulSet and DaemonSet**

### **23. What is the purpose of a StatefulSet in AKS, and where/why would you use it, for example, databases?**

**Answer to speak:**

"StatefulSet is a Kubernetes workload object used to manage stateful applications that require stable network identities and persistent storage.

Unlike a Deployment, where Pods are generally interchangeable, StatefulSet provides stable Pod identities and predictable ordering.

For example, if I deploy a database using StatefulSet, the Pods can have predictable names such as:

- mysql-0
- mysql-1
- mysql-2

Each Pod can also have its own Persistent Volume through a PersistentVolumeClaim.

Even if a Pod is deleted and recreated, it can reconnect to its associated persistent storage.

We generally use StatefulSets for databases, distributed systems, Kafka, and other applications that require stable identity and storage.

However, StatefulSet alone does not provide database replication or clustering. That functionality must be implemented by the database itself or an appropriate operator."

**Example YAML:**

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 3

  selector:
    matchLabels:
      app: mysql

  template:
    metadata:
      labels:
        app: mysql

    spec:
      containers:
        - name: mysql
          image: mysql:8
          ports:
            - containerPort: 3306

          volumeMounts:
            - name: mysql-data
              mountPath: /var/lib/mysql

  volumeClaimTemplates:
    - metadata:
        name: mysql-data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 10Gi
```

### **24. How is a StatefulSet different from a DaemonSet?**

**Answer to speak:**

"Both are Kubernetes workload controllers, but they serve different purposes.

A StatefulSet manages stateful applications that require stable identities and persistent storage.

A DaemonSet ensures that a particular Pod runs on every eligible Kubernetes node, or on a selected set of nodes.

For example, StatefulSet is useful for database workloads such as MySQL or Cassandra.

DaemonSet is commonly used for node-level services such as monitoring agents, log collectors, and security agents.

The main difference is that StatefulSet focuses on stable application identity and storage, whereas DaemonSet focuses on running a Pod on each eligible node."

| StatefulSet                       | DaemonSet                                           |
| --------------------------------- | --------------------------------------------------- |
| Manages stateful applications     | Manages node-level agents                           |
| Stable Pod identities             | Pod scheduled per eligible node                     |
| Supports persistent volume claims | Usually does not require per-Pod persistent storage |
| Ordered creation/deletion options | Pod placement follows node eligibility              |
| Example: Database                 | Example: Fluent Bit, monitoring agent               |

## **Part 6 – Kubernetes Dependencies and Readiness**

### **25. If an application consists of a web app Pod and a backend database Pod, how do you ensure that the database Pod only comes up after the application Pod is up and ready?**

**First, understand the question carefully.**

In a normal application architecture, the database should generally start and become ready before the web application starts serving requests.

The web application depends on the database, not usually the other way around.

If the interviewer specifically wants the database to start only after the web application is ready, we can implement orchestration, but it is an unusual dependency.

**Answer to speak:**

"In Kubernetes, there is no built-in startup order guarantee between independent Deployments.

Kubernetes continuously reconciles the desired state, so both Deployments can start independently.

If we have an actual dependency, I would handle it through readiness checks and application-level orchestration rather than relying only on Pod creation order.

For a normal web application and database architecture, I would first ensure that the database is ready and accepting connections.

The web application can then use an Init Container or application-level retry mechanism to wait until the database is reachable.

I would also configure readiness and liveness probes.

If there is a specific requirement for one workload to start only after another is ready, we can use an orchestration mechanism such as an Init Container or a dedicated controller."

**Example: Web application waiting for the database**

```
initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command:
      - sh
      - -c
      - |
        until nc -z mysql-service 3306; do
          echo "Waiting for database..."
          sleep 5
        done
```

The above is placed under the web application's Pod `spec`.

**If the interviewer insists on database waiting for web application readiness:**

"I would use a dedicated initialization or orchestration mechanism to check the web application's readiness endpoint before allowing the database workload to proceed. However, I would challenge that dependency during design review because it introduces an unusual circular dependency for a conventional web/database architecture."

This last sentence demonstrates architectural understanding.

## **Part 7 – AKS Secrets Store CSI Driver and Azure Key Vault**

### **26. How can an AKS Pod fetch or mount secrets from Azure Key Vault using the Secret Store CSI Driver?**

Very important AKS security question

**Answer to speak:**

"AKS supports integration with Azure Key Vault through the Secrets Store CSI Driver and Azure Key Vault provider.

This allows Kubernetes Pods to retrieve secrets, certificates, and keys directly from Azure Key Vault and mount them as files inside the container.

First, we enable the Azure Key Vault Secrets Provider add-on on the AKS cluster.

Then we configure an identity, preferably Microsoft Entra Workload Identity, and grant it the required Key Vault data-plane permissions.

Next, we create a Kubernetes Service Account and configure the federated identity relationship.

After that, we create a SecretProviderClass resource that specifies the Key Vault name, tenant ID, identity client ID, and the secrets to retrieve.

Finally, in the application Deployment YAML, we configure a CSI volume and mount it inside the container.

When the Pod starts, the CSI Driver retrieves the required secret from Key Vault and makes it available as a mounted file.

This avoids hardcoding secrets inside Kubernetes manifests or application images."

### **27. On a high level, what steps and manifest configurations are required to set up and use the Secret Store CSI Driver in AKS?**

**Answer to speak:**

"I would follow these steps:

1. Enable the Azure Key Vault Secrets Provider add-on in AKS.
2. Enable the OIDC issuer and configure Workload Identity if using federated authentication.
3. Create or select a User-assigned Managed Identity.
4. Grant the identity the required Key Vault data-plane RBAC permissions.
5. Create a Kubernetes Service Account.
6. Configure the federated identity credential between the AKS OIDC issuer and the Service Account.
7. Create a SecretProviderClass manifest.
8. Configure the Pod or Deployment to mount the CSI volume.
9. Validate that the secret is mounted successfully inside the container.

Let me explain the important YAML configurations."

**Step 1 – Enable the AKS add-on**

```
az aks enable-addons \
  --addons azure-keyvault-secrets-provider \
  --name myAKSCluster \
  --resource-group rg-aks
```

For Workload Identity, ensure the cluster has OIDC issuer enabled and the appropriate federation configuration.

For example:

```
az aks update \
  --resource-group rg-aks \
  --name myAKSCluster \
  --enable-oidc-issuer \
  --enable-workload-identity
```

The Key Vault CSI add-on and the Workload Identity add-on have distinct purposes. The CSI volume-mount flow uses the cluster OIDC issuer and a federated identity credential; the application may additionally need the Workload Identity add-on if it independently requests Entra tokens.

**Step 2 – Create a Service Account**

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-service-account
  namespace: default
```

**Step 3 – Create a SecretProviderClass**

This tells the CSI Driver which Key Vault and which secret to retrieve.

```
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-kv-provider
  namespace: default

spec:
  provider: azure

  parameters:
    usePodIdentity: "false"

    clientID: "<MANAGED-IDENTITY-CLIENT-ID>"

    keyvaultName: "<KEYVAULT-NAME>"

    tenantId: "<TENANT-ID>"

    objects: |
      array:
        - |
          objectName: db-password
          objectType: secret
          objectVersion: ""
```

The identity must have the `Key Vault Secrets User` role if the Key Vault uses Azure RBAC authorization and the Pod needs to read secrets.

For certificates or keys, use the corresponding data-plane role, such as Key Vault Certificate User or Key Vault Crypto User, according to the object and required operation.

**Step 4 – Configure the Deployment to mount the secret**

```
apiVersion: apps/v1
kind: Deployment

metadata:
  name: web-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: web-app

  template:
    metadata:
      labels:
        app: web-app

    spec:
      serviceAccountName: app-service-account

      containers:
        - name: web-app
          image: myacr.azurecr.io/web-app:v1

          volumeMounts:
            - name: secrets-store
              mountPath: "/mnt/secrets"
              readOnly: true

      volumes:
        - name: secrets-store
          csi:
            driver: secrets-store.csi.k8s.io
            readOnly: true

            volumeAttributes:
              secretProviderClass: azure-kv-provider
```

**Step 5 – Validate the deployment**

```
kubectl apply -f service-account.yaml

kubectl apply -f secret-provider-class.yaml

kubectl apply -f deployment.yaml
```

Check the Pod:

```
kubectl get pods

kubectl describe pod <pod-name>

kubectl get secretproviderclass
```

Check whether the secret is mounted:

```
kubectl exec -it <pod-name> -- ls /mnt/secrets
```
If everything is configured correctly, the secret should be available as a file inside the container.
