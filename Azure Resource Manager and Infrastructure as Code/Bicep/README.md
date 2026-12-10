# Bicep

## What is Bicep?

Bicep is a declarative Infrastructure as Code (IaC) language developed by Microsoft to deploy and manage Azure resources.

It provides a simpler and more readable alternative to JSON-based ARM Templates.

```text
Bicep File → ARM JSON Template → Azure Resource Manager → Azure Resources
```

Bicep automatically compiles into ARM JSON Templates during deployment.

---

## Benefits of Bicep

- Simple and readable syntax
- Less code compared to ARM Templates
- Automatic dependency management
- Reusable modules
- Repeatable infrastructure deployments
- CI/CD integration
- No separate state file required

---

## Bicep File Structure

Bicep files use the `.bicep` extension.

| Component | Purpose |
|---|---|
| param | Accepts deployment inputs |
| var | Stores reusable values |
| resource | Defines Azure resources |
| module | References reusable Bicep files |
| output | Returns deployment information |
| targetScope | Defines the deployment scope |

---

## Parameters

Parameters accept input values during deployment.

```bicep
param location string = 'centralindia'
param storageAccountName string
```

### Parameter Types

| Type | Description |
|---|---|
| string | Text values |
| int | Integer values |
| bool | True or false |
| array | List of values |
| object | Structured values |

### Parameter Decorators

Decorators provide additional validation and configuration.

```bicep
@description('Storage account SKU')
@allowed([
  'Standard_LRS'
  'Standard_GRS'
])
param storageSku string = 'Standard_LRS'
```

Use `@secure()` for sensitive parameters.

---

## Variables

Variables store reusable values inside a Bicep file.

```bicep
var storageSku = 'Standard_LRS'
var environment = 'dev'
var storageName = 'st${uniqueString(resourceGroup().id)}'
```

Bicep supports string interpolation using `${}`.

---

## Resources

Resources define the Azure infrastructure to be deployed.

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'stbicepdemo12345'
  location: resourceGroup().location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}
```

| Property | Description |
|---|---|
| resource | Declares an Azure resource |
| storageAccount | Symbolic resource name |
| Microsoft.Storage/storageAccounts | Resource type |
| 2023-05-01 | API version |
| name | Actual Azure resource name |
| location | Deployment region |
| sku | Storage redundancy configuration |

---

## Outputs

Outputs return information after deployment.

```bicep
output storageName string = storageAccount.name

output storageId string = storageAccount.id
```

Outputs can be used in other deployments and CI/CD pipelines.

---

## Bicep Functions

| Function | Purpose |
|---|---|
| resourceGroup() | Retrieves resource group information |
| subscription() | Retrieves subscription information |
| uniqueString() | Generates a deterministic string |
| resourceId() | Generates a resource ID |
| length() | Returns the length of a value |
| toLower() | Converts text to lowercase |

---

## Resource Dependencies

Bicep automatically identifies dependencies when one resource references another.

```text
Storage Account
      ↓
Blob Service
      ↓
Blob Container
```

Explicit dependencies can also be defined using `dependsOn`.

Implicit dependencies are generally recommended.

---

## Bicep Modules

Modules divide infrastructure code into smaller, reusable files.

```text
Infrastructure/
├── main.bicep
└── modules/
    ├── storage.bicep
    ├── network.bicep
    └── compute.bicep
```

### Example

```bicep
module storage './modules/storage.bicep' = {
  name: 'storageDeployment'
  params: {
    location: resourceGroup().location
  }
}
```

Modules improve code reusability and simplify infrastructure management.

---

## Bicep Parameter Files

Bicep supports `.bicepparam` files for environment-specific configurations.

```bicep
using './main.bicep'

param location = 'centralindia'
param storageSku = 'Standard_LRS'
```

Example:

```text
Infrastructure/
├── main.bicep
├── dev.bicepparam
├── test.bicepparam
└── prod.bicepparam
```

---

## Conditional Deployments and Loops

Conditions deploy resources only when a specified condition is true.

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

Loops allow multiple resources to be deployed using a single declaration.

```bicep
var numbers = [for i in range(0, 3): i]
```

---

## Deployment Scopes

Bicep supports four deployment scopes.

| Scope | Configuration |
|---|---|
| Resource Group | targetScope = 'resourceGroup' |
| Subscription | targetScope = 'subscription' |
| Management Group | targetScope = 'managementGroup' |
| Tenant | targetScope = 'tenant' |

Resource Group is the default deployment scope.

---

## ARM Templates vs Bicep

| Feature | ARM Templates | Bicep |
|---|---|---|
| Language | JSON | Bicep |
| File Extension | .json | .bicep |
| Syntax | Complex | Simple |
| Code Length | More | Less |
| Reusability | Nested templates | Modules |
| Dependency Management | Explicit and implicit | Primarily implicit |
| State File | Not required | Not required |
| Deployment Engine | ARM | ARM |

### ARM Template Example

```json
"parameters": {
  "location": {
    "type": "string",
    "defaultValue": "centralindia"
  }
}
```

### Bicep Equivalent

```bicep
param location string = 'centralindia'
```

Bicep is recommended for new Azure-native infrastructure deployments.
ARM Templates can still be used for existing JSON-based infrastructure.

---

## Practical Lab

### Objective

Create an Azure Storage Account using Bicep and deploy it
through the Azure Portal.

### Lab Architecture

```text
Bicep File
     ↓
ARM JSON Template
     ↓
Azure Portal Deployment
     ↓
Storage Account
     ↓
Blob Container
```

> [!NOTE]
> The Azure Portal custom template editor accepts ARM JSON
> Templates rather than raw Bicep code. This lab uses the
> Bicep Playground to convert Bicep into JSON without CLI commands.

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
| Resource Group | rg-bicep-demo |
| Region | Central India |

Select **Review + create** and **Create**.

---

### Step 2: Open Bicep Playground

Open:

https://aka.ms/bicepdemo

Bicep Playground allows you to write Bicep code and view
the generated ARM JSON Template directly in the browser.

No local Bicep installation is required.

---

### Step 3: Create the Bicep Template

Replace the existing Bicep code with:

```bicep
targetScope = 'resourceGroup'

@description('Azure deployment region')
param location string = resourceGroup().location

@description('Storage account name')
param storageAccountName string

var storageSku = 'Standard_LRS'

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
  name: 'app-data'
  properties: {
    publicAccess: 'None'
  }
}

output storageName string = storageAccount.name
output storageId string = storageAccount.id
output containerName string = blobContainer.name
```

This template creates:

- Storage Account
- Blob Service
- Private Blob Container
- Deployment Outputs

---

### Step 4: Convert Bicep to ARM Template

The Bicep Playground automatically generates the equivalent
ARM JSON Template.

Copy the generated JSON code.

This demonstrates how Bicep compiles into ARM Templates.

---

### Step 5: Open Custom Template Deployment

Navigate to Azure Portal and search for:

```text
Deploy a custom template
```

Select:

```text
Build your own template in the editor
```

Remove the existing content and paste the generated ARM JSON Template.

Select **Save**.

---

### Step 6: Configure Deployment Parameters

| Configuration | Value |
|---|---|
| Subscription | Your Azure Subscription |
| Resource Group | rg-bicep-demo |
| Region | Central India |
| Storage Account Name | stbicepdemo12345 |
| Location | centralindia |

> [!NOTE]
> Storage Account names must be globally unique.
> Change the example name if it is unavailable.

---

### Step 7: Validate and Deploy

Select:

```text
Review + create
```

After successful validation, select **Create**.

Wait until the deployment is completed.

---

### Step 8: Verify the Resources

Navigate to:

```text
Resource Groups
    └── rg-bicep-demo
          └── Storage Account
                └── Containers
                      └── app-data
```

Verify:

- Storage Account name
- Region
- Storage redundancy
- Blob Container
- Security configuration

---

### Step 9: Verify Deployment Outputs

Navigate to:

```text
Resource Group
    └── Deployments
          └── Select Deployment
                └── Outputs
```

Verify the following outputs:

| Output | Expected Value |
|---|---|
| storageName | stbicepdemo12345 |
| storageId | Azure Storage Account Resource ID |
| containerName | app-data |

---

### Step 10: Test Idempotency

Deploy the same template again using the same parameters.

Azure maintains or updates the existing resource configuration
instead of creating duplicate resources.

---

### Step 11: Clean Up Resources

Navigate to:

```text
Resource Groups
    └── rg-bicep-demo
          └── Delete resource group
```

Confirm the deletion.

> [!NOTE]
> Bicep does not have a separate deployment charge.
> Azure resources deployed through Bicep may incur charges.

---

## Best Practices

- Use parameters for environment-specific configurations.
- Use modules for reusable infrastructure.
- Avoid hardcoding credentials.
- Prefer implicit resource dependencies.
- Validate templates before deployment.
- Store Bicep files in Git repositories.
- Integrate deployments with CI/CD pipelines.

---

## Key Takeaways

- Bicep is a declarative IaC language for Azure.
- Bicep compiles into ARM JSON Templates.
- Parameters accept deployment inputs.
- Variables store reusable values.
- Resources define infrastructure.
- Outputs return deployment information.
- Modules provide reusable infrastructure components.
- Bicep provides simpler syntax than ARM Templates.
- Azure Resource Manager handles the actual deployment.

---

## References

- [Bicep Overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)
- [Bicep File Structure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/file)
- [Bicep Modules](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/modules)
- [Bicep Parameter Files](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/parameter-files)
- [Bicep Playground](https://aka.ms/bicepdemo)
