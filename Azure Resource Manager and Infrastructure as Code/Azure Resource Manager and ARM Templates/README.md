# Azure Resource Manager and ARM Templates

## What is Azure Resource Manager (ARM)?

Azure Resource Manager (ARM) is the centralized deployment and management service of Microsoft Azure.

Whenever you create, update, or delete resources using Azure Portal, Azure CLI, PowerShell, ARM Templates, or Bicep, the management request passes through ARM.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "padding": 25}}}%%
flowchart LR
    A["Portal"] --> D["ARM"]
    B["CLI"] --> D
    C["PowerShell"] --> D
    D --> E["Resources"]
```

### Benefits

- Centralized resource management
- Automated infrastructure deployment
- Role-Based Access Control (RBAC)
- Resource tagging and locks
- Azure Policy enforcement
- Consistent and repeatable deployments

---

## Azure Resource Hierarchy

```text
Management Group
    └── Subscription
          └── Resource Group
                ├── Virtual Machine
                ├── Storage Account
                └── Virtual Network
```

---

## Resource Providers and Resource Types

A Resource Provider is an Azure service responsible for managing specific resource types.

A Resource Type identifies a particular type of Azure resource.

| Resource Provider | Resource Type |
|---|---|
| Microsoft.Compute | virtualMachines |
| Microsoft.Network | virtualNetworks |
| Microsoft.Storage | storageAccounts |
| Microsoft.Web | sites |
| Microsoft.KeyVault | vaults |
| Microsoft.Sql | servers |

Example:

```text
Microsoft.Compute/virtualMachines
```

- Resource Provider: Microsoft.Compute
- Resource Type: virtualMachines

---

## Infrastructure as Code (IaC)

Infrastructure as Code is the practice of creating and managing infrastructure using configuration files instead of manually creating resources.

### Benefits

- Automation
- Version control
- Reduced manual errors
- Repeatable deployments
- Consistent environments
- CI/CD integration

---

## Declarative vs Imperative Approach

| Declarative | Imperative |
|---|---|
| Defines what to create | Defines how to create |
| Focuses on desired state | Focuses on execution steps |
| ARM Templates, Bicep, Terraform | Azure CLI and PowerShell scripts |

---

## What is an ARM Template?

An ARM Template is a JSON-based configuration file used to define and deploy Azure infrastructure.

ARM Templates follow a declarative approach.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "padding": 25}}}%%
flowchart LR
    A["JSON"] --> B["ARM"]
    B --> C["Validate"]
    C --> D["Deploy"]
```

---

## ARM Template Structure

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {},
  "variables": {},
  "resources": [],
  "outputs": {}
}
```

| Component | Purpose |
|---|---|
| $schema | Defines the template schema |
| contentVersion | Defines the template version |
| parameters | Accepts deployment inputs |
| variables | Stores reusable values |
| resources | Defines Azure resources |
| outputs | Returns deployment information |

---

## Parameters

Parameters accept input values during deployment.

```json
"parameters": {
  "location": {
    "type": "string",
    "defaultValue": "centralindia"
  }
}
```

Parameters allow the same template to be reused across different environments.

---

## Variables

Variables store reusable values inside the template.

```json
"variables": {
  "storageSku": "Standard_LRS"
}
```

---

## Resources

The resources section defines the Azure infrastructure to be deployed.

```json
"resources": [
  {
    "type": "Microsoft.Storage/storageAccounts",
    "apiVersion": "2023-05-01",
    "name": "[parameters('storageAccountName')]",
    "location": "[parameters('location')]",
    "sku": {
      "name": "[variables('storageSku')]"
    },
    "kind": "StorageV2"
  }
]
```

---

## Outputs

Outputs return information after deployment.

```json
"outputs": {
  "storageName": {
    "type": "string",
    "value": "[parameters('storageAccountName')]"
  }
}
```

---

## ARM Template Expressions and Functions

ARM expressions are enclosed within square brackets.

| Function | Purpose |
|---|---|
| parameters() | Retrieves parameter values |
| variables() | Retrieves variable values |
| resourceGroup() | Retrieves resource group information |
| subscription() | Retrieves subscription information |
| resourceId() | Generates a resource ID |
| concat() | Combines strings |
| uniqueString() | Generates a deterministic string |

Example:

```json
"[resourceGroup().location]"
```

---

## Resource Dependencies

Resource dependencies determine the order in which resources are deployed.

```text
Virtual Network
      ↓
Network Interface
      ↓
Virtual Machine
```

Explicit dependencies can be defined using `dependsOn`.

ARM also supports implicit dependencies through supported resource references.

---

## Deployment Scopes

ARM Templates support deployments at different management levels.

- Resource Group
- Subscription
- Management Group
- Tenant

---

## Deployment Modes

| Mode | Description |
|---|---|
| Incremental | Creates or updates defined resources without deleting unrelated resources |
| Complete | Can delete existing resources not defined in the template |

Incremental mode is the default and recommended deployment mode.

> [!WARNING]
> Complete mode can delete existing resources.
> Deployment stacks are recommended for managing resource deletions.

---

## ARM Template Deployment Methods

- Azure Portal
- Azure CLI
- Azure PowerShell
- Azure DevOps Pipelines
- GitHub Actions

---

## Practical Lab

### Objective

Deploy an Azure Storage Account using an ARM Template through
the Azure Portal without using Azure CLI or PowerShell.

### Lab Architecture

```text
ARM Template
      ↓
Azure Resource Manager
      ↓
Resource Group
      ↓
Storage Account
```

---

### Step 1: Create a Resource Group

Navigate to:

```text
Azure Portal
    └── Resource Groups
          └── Create
```

Configure:

| Configuration | Value |
|---|---|
| Resource Group | rg-arm-demo |
| Region | Central India |

Select **Review + create** and **Create**.

---

### Step 2: Open Custom Template Deployment

Search for:

```text
Deploy a custom template
```

Select:

```text
Build your own template in the editor
```

---

### Step 3: Create the ARM Template

Remove the existing template content and paste the following JSON:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageAccountName": {
      "type": "string"
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]"
    }
  },
  "variables": {
    "storageSku": "Standard_LRS"
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-05-01",
      "name": "[parameters('storageAccountName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "[variables('storageSku')]"
      },
      "kind": "StorageV2",
      "properties": {
        "supportsHttpsTrafficOnly": true,
        "minimumTlsVersion": "TLS1_2",
        "allowBlobPublicAccess": false
      }
    }
  ],
  "outputs": {
    "storageName": {
      "type": "string",
      "value": "[parameters('storageAccountName')]"
    }
  }
}
```

Select **Save**.

---

### Step 4: Configure Deployment Parameters

Configure:

| Configuration | Value |
|---|---|
| Subscription | Your Azure Subscription |
| Resource Group | rg-arm-demo |
| Region | Central India |
| Storage Account Name | starmdemo12345 |
| Location | centralindia |

> [!NOTE]
> Storage Account names must be globally unique and contain
> only lowercase letters and numbers.

---

### Step 5: Validate and Deploy

Select:

```text
Review + create
```

Azure validates the template and deployment configuration.

After successful validation, select **Create**.

Wait until the deployment is completed.

---

### Step 6: Verify the Storage Account

Navigate to:

```text
Azure Portal
    └── Resource Groups
          └── rg-arm-demo
                └── Storage Account
```

Verify:

- Storage Account name
- Region
- Storage redundancy
- Account type
- Security configuration

The Storage Account was created using the ARM Template instead
of manually configuring it through the Storage Account creation page.

---

### Step 7: Verify Deployment History

Navigate to:

```text
Resource Group
    └── Deployments
          └── Select Deployment
```

Review:

- Deployment status
- Deployment operations
- Input parameters
- Template
- Outputs

Expected output:

```text
storageName: starmdemo12345
```

---

### Step 8: Test Idempotency

Deploy the same ARM Template again using the same parameters.

Azure updates or maintains the existing resource configuration
instead of creating another Storage Account.

This behavior is known as idempotency.

---

### Step 9: Export an ARM Template

Navigate to:

```text
Resource Group
    └── Export template
```

Review the automatically generated ARM Template.

Select **Download** to download the template.

Exported templates can be used as a starting point for future
infrastructure deployments.

Review exported templates before reusing them.

---

### Step 10: Clean Up Resources

Navigate to:

```text
Resource Groups
    └── rg-arm-demo
          └── Delete resource group
```

Confirm the resource group deletion.

> [!NOTE]
> ARM Templates do not have a separate deployment charge.
> Resources created through ARM Templates may incur charges.

---

## Key Takeaways

- ARM is the centralized Azure resource management service.
- Resource providers manage specific Azure resource types.
- ARM Templates use JSON and declarative syntax.
- Parameters accept deployment inputs.
- Variables store reusable values.
- Resources define infrastructure.
- Outputs return deployment information.
- Dependencies control resource deployment order.
- ARM Templates enable automated and repeatable deployments.

---

## References

- [Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [ARM Templates Overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview)
- [ARM Template Syntax](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/syntax)
- [Deploy ARM Templates Using Azure Portal](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-portal)
