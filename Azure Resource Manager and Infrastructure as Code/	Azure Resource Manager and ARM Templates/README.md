# Azure Resource Manager and ARM Templates

## What is Azure Resource Manager (ARM)?

Azure Resource Manager (ARM) is the deployment and management service of Microsoft Azure.

It provides a centralized management layer for creating, updating, deleting, and managing Azure resources.

Whenever you create a resource using Azure Portal, Azure CLI, PowerShell, ARM Templates, or Bicep, the request passes through Azure Resource Manager.

---

## Azure Resource Manager Architecture

```mermaid
flowchart TD
    A[Azure Portal] --> F[Azure Resource Manager]
    B[Azure CLI] --> F
    C[Azure PowerShell] --> F
    D[ARM Templates] --> F
    E[Bicep] --> F
    F --> G[Authentication and Authorization]
    G --> H[Azure Policy and Resource Locks]
    H --> I[Resource Providers]
    I --> J[Virtual Machines]
    I --> K[Storage Accounts]
    I --> L[Virtual Networks]
    I --> M[Databases]
```

### How ARM Works

1. The user submits a resource management request.
2. Microsoft Entra ID authenticates the user.
3. ARM validates authorization and applicable policies.
4. ARM forwards the request to the appropriate resource provider.
5. The resource provider performs the requested operation.
6. The result is returned to the user.

---

## Benefits of Azure Resource Manager

- Centralized resource management
- Role-Based Access Control (RBAC)
- Infrastructure as Code (IaC)
- Resource tagging
- Resource locks
- Azure Policy enforcement
- Consistent and repeatable deployments
- Resource dependency management

---

## Azure Resource Hierarchy

```mermaid
flowchart TD
    A[Management Group] --> B[Subscription]
    B --> C[Resource Group]
    C --> D[Virtual Machine]
    C --> E[Storage Account]
    C --> F[Virtual Network]
```

| Component | Description |
|---|---|
| Management Group | Organizes multiple subscriptions |
| Subscription | Billing and resource management boundary |
| Resource Group | Logical container for Azure resources |
| Resource | Individual Azure service or component |

---

## Resource Providers

A Resource Provider is an Azure service responsible for managing specific types of resources.

| Resource Provider | Resources |
|---|---|
| Microsoft.Compute | Virtual Machines, Managed Disks, VMSS |
| Microsoft.Network | VNets, NSGs, Load Balancers |
| Microsoft.Storage | Storage Accounts |
| Microsoft.Web | App Services, Function Apps |
| Microsoft.ContainerService | AKS |
| Microsoft.KeyVault | Key Vaults |
| Microsoft.Sql | Azure SQL Databases |
| Microsoft.RecoveryServices | Recovery Services Vaults |
| Microsoft.Insights | Monitoring and Diagnostic Settings |

### List Resource Providers

```bash
az provider list --output table
```

### Check Resource Provider Registration

```bash
az provider show \
  --namespace Microsoft.Compute \
  --query registrationState \
  --output tsv
```

### Register a Resource Provider

```bash
az provider register --namespace Microsoft.Compute
```

---

## Resource Types

A resource type identifies a specific resource managed by a resource provider.

### Syntax

```text
ResourceProvider/ResourceType
```

### Examples

| Resource | Resource Type |
|---|---|
| Virtual Machine | Microsoft.Compute/virtualMachines |
| Storage Account | Microsoft.Storage/storageAccounts |
| Virtual Network | Microsoft.Network/virtualNetworks |
| Network Security Group | Microsoft.Network/networkSecurityGroups |
| Key Vault | Microsoft.KeyVault/vaults |
| AKS | Microsoft.ContainerService/managedClusters |

---

## Azure Resource ID

Every Azure resource has a unique Resource ID.

### Syntax

```text
/subscriptions/{subscription-id}
/resourceGroups/{resource-group}
/providers/{resource-provider}/{resource-type}/{resource-name}
```

### Example

```text
/subscriptions/12345678-xxxx-xxxx-xxxx-123456789012/resourceGroups/rg-demo/providers/Microsoft.Compute/virtualMachines/demo-vm
```

Resource IDs are used for resource identification, permissions, monitoring, and infrastructure deployments.

---

## Infrastructure as Code (IaC)

Infrastructure as Code is the practice of creating and managing infrastructure using configuration files instead of manually configuring resources.

```mermaid
flowchart LR
    A[Infrastructure Code] --> B[Azure Resource Manager]
    B --> C[Virtual Machines]
    B --> D[Storage Accounts]
    B --> E[Virtual Networks]
```

### Benefits

- Automation
- Repeatable deployments
- Version control
- Reduced manual errors
- Consistent environments
- CI/CD integration

---

## Declarative vs Imperative Approach

| Declarative | Imperative |
|---|---|
| Defines what infrastructure is required | Defines how to create infrastructure |
| Focuses on desired state | Focuses on execution steps |
| ARM Templates, Bicep, Terraform | Azure CLI scripts, PowerShell scripts |

Example:

```text
Declarative:
I need a storage account with Standard_LRS.

Imperative:
Execute a command to create a storage account.
```

ARM Templates use a declarative approach.

---

## What is an ARM Template?

An ARM Template is a JSON-based configuration file used to define and deploy Azure infrastructure.

ARM Templates describe the desired configuration of Azure resources.

```mermaid
flowchart LR
    A[ARM Template - JSON] --> B[Azure Resource Manager]
    B --> C[Validate Template]
    C --> D[Resolve Dependencies]
    D --> E[Deploy Resources]
```

### Features

- Declarative syntax
- Repeatable deployments
- Parameterized configurations
- Automatic dependency management
- Deployment validation
- Idempotent deployments
- CI/CD integration

Idempotency means deploying the same template multiple times
generally maintains the same desired resource configuration.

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

| Component | Description |
|---|---|
| $schema | Defines the template schema |
| contentVersion | Identifies the template version |
| parameters | Accepts input values |
| variables | Stores reusable values |
| resources | Defines Azure resources |
| outputs | Returns values after deployment |
| functions | Defines custom reusable functions, if required |

---

## Parameters

Parameters allow users to provide different values during deployment.

```json
"parameters": {
  "storageAccountName": {
    "type": "string"
  },
  "location": {
    "type": "string",
    "defaultValue": "[resourceGroup().location]"
  }
}
```

### Supported Parameter Types

| Type | Purpose |
|---|---|
| string | Text values |
| int | Integer values |
| bool | True or false |
| array | List of values |
| object | Structured values |
| secureString | Sensitive text values |
| secureObject | Sensitive structured values |

Use secureString or secureObject for sensitive inputs.
Do not expose sensitive values through deployment outputs.

---

## Variables

Variables store reusable values and expressions inside the template.

```json
"variables": {
  "storageSku": "Standard_LRS",
  "storageKind": "StorageV2"
}
```

Reference a variable:

```json
"[variables('storageSku')]"
```

### Parameters vs Variables

| Parameters | Variables |
|---|---|
| Accept deployment inputs | Store internal reusable values |
| Can be supplied during deployment | Defined inside the template |
| Customize deployments | Simplify template configuration |

---

## Resources

The resources section defines the Azure resources to be deployed.

```json
"resources": [
  {
    "type": "Microsoft.Storage/storageAccounts",
    "apiVersion": "2023-05-01",
    "name": "[parameters('storageAccountName')]",
    "location": "[parameters('location')]",
    "sku": {
      "name": "Standard_LRS"
    },
    "kind": "StorageV2",
    "properties": {
      "supportsHttpsTrafficOnly": true
    }
  }
]
```

| Property | Description |
|---|---|
| type | Azure resource type |
| apiVersion | Resource provider API version |
| name | Resource name |
| location | Deployment region |
| sku | Pricing or performance configuration |
| kind | Resource category |
| properties | Resource-specific configuration |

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

Outputs can return resource names, resource IDs, endpoints,
and other non-sensitive deployment information.

---

## ARM Template Expressions and Functions

ARM expressions are enclosed within square brackets.

```json
"[parameters('location')]"
```

### Common ARM Functions

| Function | Purpose |
|---|---|
| parameters() | Retrieves a parameter value |
| variables() | Retrieves a variable value |
| resourceGroup() | Retrieves resource group information |
| subscription() | Retrieves subscription information |
| resourceId() | Generates a resource ID |
| concat() | Combines strings |
| uniqueString() | Generates a deterministic string |
| reference() | Retrieves resource runtime properties |
| length() | Returns the length of a value |

### Examples

```json
"[resourceGroup().location]"
```

```json
"[concat('st', uniqueString(resourceGroup().id))]"
```

```json
"[resourceId('Microsoft.Storage/storageAccounts', parameters('storageAccountName'))]"
```

---

## Resource Dependencies

Resource dependencies ensure resources are deployed in the required order.

For example, a network interface may depend on a virtual network,
and a virtual machine may depend on the network interface.

```mermaid
flowchart LR
    A[Virtual Network] --> B[Network Interface]
    B --> C[Virtual Machine]
```

Explicit dependencies can be defined using `dependsOn`.

```json
"dependsOn": [
  "[resourceId('Microsoft.Network/virtualNetworks', 'demo-vnet')]"
]
```

ARM also supports implicit dependencies in certain resource references.

Independent resources can be deployed in parallel.

---

## Deployment Scopes

ARM Templates support deployments at different Azure management levels.

| Scope | Azure CLI Command |
|---|---|
| Resource Group | az deployment group create |
| Subscription | az deployment sub create |
| Management Group | az deployment mg create |
| Tenant | az deployment tenant create |

Resource group deployment is commonly used for application infrastructure.

---

## ARM Deployment Modes

| Mode | Description |
|---|---|
| Incremental | Deploys or updates defined resources without deleting unrelated resources |
| Complete | Can delete existing resources not defined in the template at the deployment scope |

Incremental mode is the default and recommended deployment mode.

> [!WARNING]
> Complete mode can delete existing resources.
> Microsoft recommends deployment stacks for managing resource
> deletions instead of relying on complete mode.

---

## ARM Template Deployment Methods

ARM Templates can be deployed using:

- Azure Portal
- Azure CLI
- Azure PowerShell
- Azure DevOps Pipelines
- GitHub Actions

---

## Practical Lab

### Objective

Deploy an Azure Storage Account using an ARM Template with
parameters, variables, expressions, resources, and outputs.

### Lab Architecture

```mermaid
flowchart LR
    A[ARM Template] --> C[Azure Resource Manager]
    B[Parameters File] --> C
    C --> D[Resource Group]
    D --> E[Storage Account]
    E --> F[Deployment Outputs]
```

---

### Step 1: Login to Azure

```bash
az login
```

Verify the subscription:

```bash
az account show --output table
```

---

### Step 2: Create a Resource Group

```bash
az group create --name rg-arm-demo --location centralindia
```

---

### Step 3: Create the ARM Template

Create a file named:

```text
azuredeploy.json
```

Add the following content:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]"
    },
    "storageSku": {
      "type": "string",
      "defaultValue": "Standard_LRS",
      "allowedValues": [
        "Standard_LRS",
        "Standard_GRS",
        "Standard_ZRS"
      ]
    }
  },
  "variables": {
    "storageAccountName": "[concat('st', uniqueString(resourceGroup().id))]"
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-05-01",
      "name": "[variables('storageAccountName')]",
      "location": "[parameters('location')]",
      "sku": {
        "name": "[parameters('storageSku')]"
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
    "storageAccountName": {
      "type": "string",
      "value": "[variables('storageAccountName')]"
    },
    "storageAccountId": {
      "type": "string",
      "value": "[resourceId('Microsoft.Storage/storageAccounts', variables('storageAccountName'))]"
    }
  }
}
```

The `uniqueString()` function generates a deterministic suffix
based on the resource group ID to reduce storage account naming conflicts.

---

### Step 4: Create a Parameters File

Create a file named:

```text
azuredeploy.parameters.json
```

Add the following content:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageSku": {
      "value": "Standard_LRS"
    },
    "location": {
      "value": "centralindia"
    }
  }
}
```

### Project Structure

```text
ARM-Template-Lab/
├── azuredeploy.json
└── azuredeploy.parameters.json
```

---

### Step 5: Validate the ARM Template

```bash
az deployment group validate --resource-group rg-arm-demo --template-file azuredeploy.json --parameters @azuredeploy.parameters.json
```

Validation checks the template and deployment configuration
without provisioning the resources.

---

### Step 6: Preview Deployment Using What-If

```bash
az deployment group what-if --resource-group rg-arm-demo --template-file azuredeploy.json --parameters @azuredeploy.parameters.json
```

What-If previews the expected infrastructure changes before deployment.

| Change Type | Description |
|---|---|
| Create | A new resource will be created |
| Modify | An existing resource will be updated |
| Delete | A resource is expected to be deleted |
| NoChange | No changes are expected |

---

### Step 7: Deploy the ARM Template

```bash
az deployment group create --name arm-storage-deployment --resource-group rg-arm-demo --template-file azuredeploy.json --parameters @azuredeploy.parameters.json
```

Wait until the deployment succeeds.

---

### Step 8: Verify the Deployment

List the storage accounts:

```bash
az storage account list --resource-group rg-arm-demo --output table
```

Check deployment status:

```bash
az deployment group show --resource-group rg-arm-demo --name arm-storage-deployment --query properties.provisioningState --output tsv
```

Expected output:

```text
Succeeded
```

Retrieve deployment outputs:

```bash
az deployment group show --resource-group rg-arm-demo --name arm-storage-deployment --query properties.outputs --output json
```

---

### Step 9: Verify Through Azure Portal

Navigate to:

```text
Azure Portal
    └── Resource Groups
          └── rg-arm-demo
                ├── Storage Account
                └── Deployments
                      └── arm-storage-deployment
```

Review:

- Deployment status
- Deployment operations
- Input parameters
- Deployment outputs
- Created resources

---

### Step 10: Test Idempotency

Execute the same deployment command again.

```bash
az deployment group create --name arm-storage-deployment --resource-group rg-arm-demo --template-file azuredeploy.json --parameters @azuredeploy.parameters.json
```

ARM maintains the defined resource configuration instead of
creating another storage account with a different name.

---

### Step 11: Export an Existing ARM Template

Azure allows administrators to export templates from existing resources.

Navigate to:

```text
Azure Portal
    └── Resource Groups
          └── rg-arm-demo
                └── Export template
```

Alternatively, use Azure CLI:

```bash
az group export --name rg-arm-demo
```

Exported templates can be used as a starting point for future
infrastructure deployments.

Review and modify exported templates before reusing them,
because some resource configurations may not be fully exported.

---

### Step 12: Clean Up Resources

```bash
az group delete --name rg-arm-demo --yes --no-wait
```

> [!NOTE]
> ARM Templates and Azure Resource Manager do not have a separate
> deployment charge. However, the Azure resources created through
> templates may incur charges.

---

## Best Practices

- Use parameters for environment-specific values.
- Use variables for reusable expressions.
- Use supported resource API versions.
- Store templates in Git repositories.
- Never hardcode credentials or secrets.
- Validate templates before deployment.
- Use What-If to review infrastructure changes.
- Prefer incremental deployment mode.
- Integrate infrastructure deployments with CI/CD pipelines.

---

## Key Takeaways

- ARM is the centralized Azure resource management layer.
- Resource providers manage specific Azure resource types.
- ARM Templates use JSON and declarative syntax.
- Parameters accept deployment inputs.
- Variables store reusable values.
- Resources define infrastructure.
- Outputs return deployment information.
- Dependencies control resource deployment order.
- What-If previews infrastructure changes.
- ARM Templates enable automated and repeatable deployments.

---

## References

- [Azure Resource Manager Overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure Resource Providers](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types)
- [ARM Templates Overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview)
- [ARM Template Syntax](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/syntax)
- [ARM Template Functions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions)
- [ARM Deployment Modes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deployment-modes)
- [ARM Template What-If](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-what-if)
