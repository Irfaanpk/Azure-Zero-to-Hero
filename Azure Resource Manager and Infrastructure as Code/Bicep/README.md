# Bicep

## What is Bicep?

Bicep is a declarative Infrastructure as Code (IaC) language developed by Microsoft for deploying and managing Azure resources.

Bicep provides a simpler and more readable alternative to JSON-based ARM Templates.

Azure Resource Manager converts Bicep deployments into ARM-compatible JSON templates.

```mermaid
flowchart LR
    A[Bicep File] --> B[Bicep Compiler]
    B --> C[ARM Template - JSON]
    C --> D[Azure Resource Manager]
    D --> E[Azure Resources]
```

---

## Benefits of Bicep

- Simple and readable syntax
- Reduced code compared to ARM Templates
- Declarative infrastructure management
- Automatic dependency management
- Reusable modules
- Strong type validation
- IntelliSense support in Visual Studio Code
- Integration with CI/CD pipelines
- No separate infrastructure state file required

---

## Bicep File Structure

Bicep files use the `.bicep` extension.

```bicep
param location string = resourceGroup().location

var storageSku = 'Standard_LRS'

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'demostorageaccount123'
  location: location
  sku: {
    name: storageSku
  }
  kind: 'StorageV2'
}

output storageName string = storageAccount.name
```

| Component | Description |
|---|---|
| param | Accepts deployment inputs |
| var | Defines reusable values |
| resource | Defines Azure resources |
| module | References reusable Bicep modules |
| output | Returns deployment information |
| targetScope | Defines the deployment scope |

---

## Parameters

Parameters accept input values during infrastructure deployment.

```bicep
param storageAccountName string
param location string = resourceGroup().location
param instanceCount int = 2
```

### Parameter Types

| Type | Description |
|---|---|
| string | Text values |
| int | Integer values |
| bool | Boolean values |
| array | List of values |
| object | Structured values |

### Parameter Decorators

Decorators provide validation, descriptions, and additional configuration.

```bicep
@description('Azure deployment region')
param location string = resourceGroup().location

@allowed([
  'Standard_LRS'
  'Standard_GRS'
  'Standard_ZRS'
])
param storageSku string = 'Standard_LRS'

@secure()
param adminPassword string

@minValue(1)
@maxValue(5)
param instanceCount int = 2
```

| Decorator | Purpose |
|---|---|
| @description() | Adds a parameter description |
| @allowed() | Restricts accepted values |
| @secure() | Protects sensitive parameter values |
| @minValue() | Defines minimum numeric value |
| @maxValue() | Defines maximum numeric value |
| @minLength() | Defines minimum length |
| @maxLength() | Defines maximum length |

---

## Variables

Variables store reusable values and expressions.

```bicep
var environment = 'dev'
var storageSku = 'Standard_LRS'
var storageName = 'st${uniqueString(resourceGroup().id)}'
```

Bicep supports string interpolation using `${}`.

```bicep
param environment string = 'dev'

var vmName = 'vm-${environment}'
```

Result:

```text
vm-dev
```

---

## Resources

The resource declaration defines Azure infrastructure.

### Syntax

```bicep
resource symbolicName 'ResourceProvider/ResourceType@APIVersion' = {
  name: 'resource-name'
  location: location
  properties: {
  }
}
```

### Example

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'demostorageaccount123'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
  }
}
```

The symbolic name is used to reference the resource within the Bicep file.

---

## Outputs

Outputs return information after deployment.

```bicep
output storageName string = storageAccount.name

output storageId string = storageAccount.id

output blobEndpoint string = storageAccount.properties.primaryEndpoints.blob
```

Outputs are useful for:

- Resource identification
- Application configuration
- CI/CD pipelines
- Integration with other deployments

Avoid returning sensitive information through regular outputs.

---

## Bicep Functions

Bicep provides built-in functions for infrastructure configuration.

| Function | Purpose |
|---|---|
| resourceGroup() | Returns resource group information |
| subscription() | Returns subscription information |
| uniqueString() | Generates a deterministic string |
| resourceId() | Generates a resource ID |
| length() | Returns the length of a value |
| toLower() | Converts text to lowercase |
| contains() | Checks whether a value exists |
| empty() | Checks whether a value is empty |

### Example

```bicep
var storageName = 'st${uniqueString(resourceGroup().id)}'

var location = resourceGroup().location
```

---

## Resource Dependencies

Bicep automatically identifies dependencies when one resource references another resource.

```mermaid
flowchart LR
    A[Virtual Network] --> B[Subnet]
    B --> C[Network Interface]
    C --> D[Virtual Machine]
```

### Implicit Dependency

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'st${uniqueString(resourceGroup().id)}'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storageAccount
  name: 'default'
}
```

Bicep automatically deploys the storage account before the blob service.

### Explicit Dependency

Explicit dependencies can be configured using `dependsOn`.

```bicep
dependsOn: [
  storageAccount
]
```

Prefer implicit dependencies whenever possible.

---

## Existing Resources

The `existing` keyword references resources that have already been deployed.

```bicep
resource existingStorage 'Microsoft.Storage/storageAccounts@2023-05-01' existing = {
  name: 'existingstorage123'
}

output storageId string = existingStorage.id
```

Bicep references the existing resource without creating or modifying it.

---

## Conditional Deployments

Conditional deployments create resources only when a specified condition is true.

```bicep
param deployStorage bool = true

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = if (deployStorage) {
  name: 'st${uniqueString(resourceGroup().id)}'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

If `deployStorage` is false, the storage account is not deployed.

---

## Loops

Loops allow multiple resources to be created using a single resource declaration.

```bicep
param storageCount int = 2

resource storageAccounts 'Microsoft.Storage/storageAccounts@2023-05-01' = [for i in range(0, storageCount): {
  name: 'st${uniqueString(resourceGroup().id)}${i}'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}]
```

This example creates two storage accounts.

---

## Bicep Modules

Modules allow infrastructure code to be divided into smaller, reusable files.

```mermaid
flowchart TD
    A[main.bicep] --> B[network.bicep]
    A --> C[storage.bicep]
    A --> D[compute.bicep]
    B --> E[Virtual Network]
    C --> F[Storage Account]
    D --> G[Virtual Machine]
```

### Benefits of Modules

- Code reusability
- Modular infrastructure management
- Reduced code duplication
- Easier maintenance
- Consistent infrastructure deployments

### Module Syntax

```bicep
module storage './modules/storage.bicep' = {
  name: 'storageDeployment'
  params: {
    location: resourceGroup().location
    storageSku: 'Standard_LRS'
  }
}
```

Module outputs can be accessed using:

```bicep
output storageName string = storage.outputs.storageName
```

---

## Deployment Scopes

Bicep supports multiple Azure deployment scopes.

| Scope | Configuration |
|---|---|
| Resource Group | targetScope = 'resourceGroup' |
| Subscription | targetScope = 'subscription' |
| Management Group | targetScope = 'managementGroup' |
| Tenant | targetScope = 'tenant' |

Example:

```bicep
targetScope = 'resourceGroup'
```

Resource group is the default deployment scope.

---

## Bicep Parameter Files

Bicep supports dedicated parameter files using the `.bicepparam` extension.

```bicep
using './main.bicep'

param location = 'centralindia'
param storageSku = 'Standard_LRS'
param environment = 'dev'
```

Parameter files allow the same infrastructure code to be reused across multiple environments.

```text
Infrastructure/
├── main.bicep
├── dev.bicepparam
├── test.bicepparam
└── prod.bicepparam
```

---

## ARM Templates vs Bicep

| Feature | ARM Templates | Bicep |
|---|---|---|
| Language | JSON | Bicep DSL |
| File Extension | .json | .bicep |
| Syntax | Verbose | Simple and readable |
| Parameters | Supported | Supported |
| Variables | Supported | Supported |
| Outputs | Supported | Supported |
| Reusability | Nested and linked templates | Modules |
| Dependencies | Explicit and implicit | Primarily implicit |
| Deployment Engine | Azure Resource Manager | Azure Resource Manager |
| State File | Not required | Not required |
| Learning Curve | Relatively higher | Relatively lower |

### ARM Template Example

```json
{
  "parameters": {
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]"
    }
  }
}
```

### Bicep Equivalent

```bicep
param location string = resourceGroup().location
```

### When to Use Each

| Scenario | Recommended Option |
|---|---|
| Existing JSON-based infrastructure | ARM Templates |
| New Azure-native infrastructure | Bicep |
| Reusable infrastructure components | Bicep Modules |
| Maintaining existing ARM deployments | ARM Templates or migrate to Bicep |

Bicep is generally recommended for new Azure-native infrastructure deployments.

---

## Practical Lab

### Objective

Deploy an Azure Storage Account using Bicep with parameters,
variables, modules, outputs, and deployment validation.

### Lab Architecture

```mermaid
flowchart TD
    A[main.bicep] --> B[storage.bicep Module]
    C[dev.bicepparam] --> A
    B --> D[Azure Resource Manager]
    D --> E[Resource Group]
    E --> F[Storage Account]
    F --> G[Blob Container]
    F --> H[Deployment Outputs]
```

---

### Step 1: Install Azure CLI and Bicep

Verify Azure CLI:

```bash
az version
```

Install Bicep:

```bash
az bicep install
```

Verify the installation:

```bash
az bicep version
```

Upgrade Bicep if required:

```bash
az bicep upgrade
```

For Visual Studio Code, install the Microsoft Bicep extension
for syntax highlighting, IntelliSense, and validation.

---

### Step 2: Login to Azure

```bash
az login
```

Verify the subscription:

```bash
az account show --output table
```

---

### Step 3: Create a Resource Group

```bash
az group create --name rg-bicep-demo --location centralindia
```

---

### Step 4: Create the Project Structure

```text
Bicep-Lab/
├── main.bicep
├── dev.bicepparam
└── modules/
    └── storage.bicep
```

---

### Step 5: Create the Storage Module

Create:

```text
modules/storage.bicep
```

Add the following content:

```bicep
@description('Azure deployment region')
param location string

@description('Storage account name')
param storageAccountName string

@allowed([
  'Standard_LRS'
  'Standard_GRS'
  'Standard_ZRS'
])
param storageSku string = 'Standard_LRS'

param containerName string = 'app-data'

resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: storageSku
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storageAccount
  name: 'default'
}

resource blobContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: containerName
  properties: {
    publicAccess: 'None'
  }
}

output storageName string = storageAccount.name
output storageId string = storageAccount.id
output blobEndpoint string = storageAccount.properties.primaryEndpoints.blob
output containerName string = blobContainer.name
```

This module creates a storage account and a private blob container.

---

### Step 6: Create the Main Bicep File

Create:

```text
main.bicep
```

Add the following content:

```bicep
targetScope = 'resourceGroup'

@description('Azure deployment region')
param location string = resourceGroup().location

@allowed([
  'dev'
  'test'
  'prod'
])
param environment string = 'dev'

@allowed([
  'Standard_LRS'
  'Standard_GRS'
  'Standard_ZRS'
])
param storageSku string = 'Standard_LRS'

var storageAccountName = 'st${environment}${uniqueString(resourceGroup().id)}'

module storage './modules/storage.bicep' = {
  name: 'storageDeployment'
  params: {
    location: location
    storageAccountName: storageAccountName
    storageSku: storageSku
    containerName: 'app-data'
  }
}

output storageName string = storage.outputs.storageName
output storageId string = storage.outputs.storageId
output blobEndpoint string = storage.outputs.blobEndpoint
output containerName string = storage.outputs.containerName
```

The main Bicep file calls the storage module and passes the
required parameters.

---

### Step 7: Create the Parameter File

Create:

```text
dev.bicepparam
```

Add:

```bicep
using './main.bicep'

param location = 'centralindia'
param environment = 'dev'
param storageSku = 'Standard_LRS'
```

---

### Step 8: Build the Bicep File

Convert Bicep into an ARM JSON Template.

```bash
az bicep build --file main.bicep
```

Generated file:

```text
main.json
```

This demonstrates how Bicep compiles into an ARM Template.

You do not need to manually build Bicep before deploying it
using Azure CLI.

---

### Step 9: Validate the Deployment

```bash
az deployment group validate --resource-group rg-bicep-demo --parameters dev.bicepparam
```

Validation checks the deployment configuration without
creating the infrastructure.

---

### Step 10: Preview Infrastructure Changes

```bash
az deployment group what-if --resource-group rg-bicep-demo --parameters dev.bicepparam
```

Review the expected infrastructure changes.

Expected resources:

```text
Storage Account
Blob Service
Blob Container
Nested Module Deployment
```

---

### Step 11: Deploy the Infrastructure

```bash
az deployment group create --name bicep-storage-deployment --resource-group rg-bicep-demo --parameters dev.bicepparam
```

Azure CLI compiles the Bicep file and submits the deployment
to Azure Resource Manager.

---

### Step 12: Verify the Deployment

List the storage accounts:

```bash
az storage account list --resource-group rg-bicep-demo --output table
```

Check deployment status:

```bash
az deployment group show --resource-group rg-bicep-demo --name bicep-storage-deployment --query properties.provisioningState --output tsv
```

Expected output:

```text
Succeeded
```

Retrieve deployment outputs:

```bash
az deployment group show --resource-group rg-bicep-demo --name bicep-storage-deployment --query properties.outputs --output json
```

Verify through Azure Portal:

```text
Azure Portal
    └── Resource Groups
          └── rg-bicep-demo
                ├── Storage Account
                │     └── Containers
                │           └── app-data
                └── Deployments
                      ├── bicep-storage-deployment
                      └── storageDeployment
```

---

### Step 13: Test Idempotency

Run the same deployment again:

```bash
az deployment group create --name bicep-storage-deployment --resource-group rg-bicep-demo --parameters dev.bicepparam
```

Bicep maintains the desired infrastructure configuration
without creating duplicate storage accounts.

---

### Step 14: Convert ARM Template to Bicep

Use the ARM Template created in Section 17.1.

```bash
az bicep decompile --file azuredeploy.json
```

Generated file:

```text
azuredeploy.bicep
```

Review the generated Bicep file.

> [!NOTE]
> Decompilation may require manual corrections.
> Not every ARM Template can be converted perfectly.

---

### Step 15: Clean Up Resources

```bash
az group delete --name rg-bicep-demo --yes --no-wait
```

> [!NOTE]
> Bicep does not have a separate deployment charge.
> Azure resources deployed through Bicep may incur charges.

---

## Best Practices

- Use parameters for environment-specific configurations.
- Use variables for reusable expressions.
- Organize infrastructure using modules.
- Maintain separate parameter files for each environment.
- Use secure parameters for sensitive information.
- Prefer implicit resource dependencies.
- Use supported resource API versions.
- Validate deployments before execution.
- Use What-If to preview infrastructure changes.
- Store Bicep files in Git repositories.
- Integrate Bicep deployments with CI/CD pipelines.

---

## Key Takeaways

- Bicep is a declarative Infrastructure as Code language for Azure.
- Bicep compiles into ARM JSON Templates.
- Parameters accept deployment inputs.
- Variables store reusable values.
- Resources define Azure infrastructure.
- Outputs return deployment information.
- Modules enable reusable infrastructure components.
- Loops and conditions support dynamic deployments.
- Bicep automatically manages implicit resource dependencies.
- Bicep parameter files support multiple environments.
- What-If previews infrastructure changes.
- Bicep provides simpler syntax compared to ARM Templates.

---

## References

- [Bicep Overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)
- [Install Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/install)
- [Bicep File Structure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/file)
- [Bicep Parameters](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/parameters)
- [Bicep Modules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/modules)
- [Bicep Parameter Files](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/parameter-files)
- [Deploy Bicep Using Azure CLI](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-cli)
- [ARM Template to Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/decompile)
