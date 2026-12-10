# Azure Functions Configuration and Deployment

## Function App Configuration

Function App configuration determines how Azure Functions execute, scale, connect to external services, and manage application settings.

```text
Function App
├── Hosting Plan
├── Application Settings
├── Runtime Configuration
├── Scaling
├── Networking
├── Deployment
└── Monitoring
```

---

## Azure Functions Hosting Plans

A hosting plan determines the compute resources, scaling behavior, networking capabilities, and pricing of a Function App.

| Hosting Plan | Description |
|---|---|
| Flex Consumption | Modern serverless hosting with flexible scaling and networking |
| Consumption | Automatic scaling and execution-based billing |
| Premium | Prewarmed instances, reduced cold starts, and advanced networking |
| Dedicated | Runs functions on an Azure App Service Plan |
| Container Apps | Runs containerized functions with event-driven scaling |

### Hosting Plan Comparison

| Feature | Flex Consumption | Consumption | Premium | Dedicated |
|---|---|---|---|---|
| Automatic Scaling | Yes | Yes | Yes | Configurable |
| Scale to Zero | Yes | Yes | No | No |
| Cold Start | Possible | Possible | Reduced | Reduced with Always On |
| VNet Integration | Yes | No | Yes | Supported tiers |
| Billing | Consumption-based | Consumption-based | Allocated compute | App Service Plan |

Flex Consumption is generally recommended for new serverless workloads when supported.

---

## Application Settings

Application Settings are key-value pairs available to functions as environment variables.

They allow administrators to modify application configuration without changing source code.

| Setting | Purpose |
|---|---|
| AzureWebJobsStorage | Configures storage used by the Functions host |
| FUNCTIONS_WORKER_RUNTIME | Defines the language worker on applicable plans |
| FUNCTIONS_EXTENSION_VERSION | Defines the runtime version on applicable plans |
| APPLICATIONINSIGHTS_CONNECTION_STRING | Configures monitoring |
| Custom Settings | Stores application-specific configuration |

Some runtime settings are managed differently in Flex Consumption.

### Example

```text
APP_ENVIRONMENT = production
```

Access the setting using JavaScript:

```javascript
const environment = process.env.APP_ENVIRONMENT;
```

---

## Runtime Configuration

The Azure Functions Runtime manages triggers, bindings, function execution, and language workers.

| File | Purpose |
|---|---|
| host.json | Shared function runtime configuration |
| local.settings.json | Local development settings |
| package.json | Node.js dependencies and project configuration |
| requirements.txt | Python dependencies |

Example `host.json`:

```json
{
  "version": "2.0",
  "functionTimeout": "00:05:00"
}
```

The supported execution timeout depends on the hosting plan.

---

## Azure Functions Scaling

Azure Functions can automatically increase or decrease instances based on incoming events and workload demand.

```text
Incoming Requests
       ↓
Scaling Mechanism
       ├── Instance 1
       ├── Instance 2
       └── Instance 3
```

| Scaling Concept | Description |
|---|---|
| Scale Out | Adds more instances |
| Scale In | Removes unnecessary instances |
| Scale to Zero | Removes active instances when idle |
| Always-ready Instances | Maintains initialized instances |
| Concurrency | Simultaneous executions per instance |

Scaling behavior depends on the hosting plan and trigger type.

---

## Azure Functions Networking

| Feature | Purpose |
|---|---|
| VNet Integration | Outbound connectivity to private resources |
| Private Endpoint | Private inbound access to Function Apps |
| Access Restrictions | Controls incoming network traffic |
| Private DNS | Resolves private endpoints |
| NAT Gateway | Provides predictable outbound public IP addresses where supported |

### VNet Integration vs Private Endpoint

```text
Private Client
      ↓
Private Endpoint
      ↓
Function App
      ↓
VNet Integration
      ↓
Private Database
```

Networking feature availability depends on the hosting plan.

---

## Azure Functions Security

| Feature | Purpose |
|---|---|
| Function Keys | Controls HTTP function access |
| Microsoft Entra ID | Identity-based authentication |
| Managed Identity | Access Azure services without stored credentials |
| Azure Key Vault | Securely stores secrets |
| Azure RBAC | Controls resource management permissions |
| HTTPS | Encrypts network communication |

---

## Azure Functions Deployment Methods

| Method | Description |
|---|---|
| Azure Portal | Creates and edits functions on supported configurations |
| Visual Studio Code | Develops and deploys functions |
| Azure Functions Core Tools | Publishes local function projects |
| Azure CLI | Automates infrastructure and supported deployments |
| ZIP Deployment | Deploys packaged application code on supported plans |
| One Deploy | Package deployment used by Flex Consumption |
| GitHub Actions | Automated CI/CD deployment |
| Azure DevOps Pipelines | Automated build and deployment |
| Container Deployment | Deploys containerized functions |

---

## Deployment Slots

Deployment Slots provide separate environments for testing application changes before production deployment.

```text
New Code → Staging → Validation → Production
```

### Benefits

- Reduced deployment downtime
- Application testing before production
- Simplified rollback
- Environment-specific configuration

Deployment Slots are available only on supported hosting plans.

---

## Azure Functions Monitoring

Azure Functions integrates with Azure Monitor and Application Insights.

Administrators can monitor:

- Function execution count
- Execution duration
- Successful and failed executions
- HTTP requests
- Application logs
- Exceptions and performance

---

## Practical Lab

### Objective

Configure application settings, update function code, test deployment,
and monitor an Azure Function using the Azure Portal.

Reuse the Function App created in **Section 18.1**.

### Step 1: Open the Function App

Navigate to:

```text
Azure Portal
    └── Function App
          └── func-demo-app12345
```

Verify the Function App is running.

If the previous lab resources were deleted, recreate the Function App
using the configuration from Section 18.1.

---

### Step 2: Configure Application Settings

Navigate to:

```text
Function App
    └── Settings
          └── Environment variables
                └── App settings
                      └── Add
```

Configure:

| Name | Value |
|---|---|
| APP_ENVIRONMENT | production |

Select **Apply** to save the configuration.

---

### Step 3: Update Function Code

Navigate to:

```text
Function App
    └── Functions
          └── HttpTriggerDemo
                └── Code + Test
```

For a Node.js function using the v3 programming model,
replace the existing function code with:

```javascript
module.exports = async function (context, req) {

    const environment = process.env.APP_ENVIRONMENT;

    context.log("HTTP function executed");

    context.res = {
        status: 200,
        body: `Welcome to Azure Functions! Environment: ${environment}`
    };
};
```

Select **Save**.

> [!NOTE]
> This code uses the Node.js v3 programming model.
> Portal editing must be supported by the Function App configuration.

---

### Step 4: Test the Function

Navigate to:

```text
Code + Test
    └── Test/Run
```

Select the GET method and click **Run**.

Expected output:

```text
Welcome to Azure Functions! Environment: production
```

---

### Step 5: Modify Application Settings

Navigate back to **Environment variables**.

Change:

```text
APP_ENVIRONMENT = testing
```

Save the configuration and wait for the Function App to restart
or apply the changes.

Execute the function again.

Expected output:

```text
Welcome to Azure Functions! Environment: testing
```

This demonstrates how application behavior can be changed
without modifying source code.

---

### Step 6: Explore Scaling Configuration

Navigate to the Function App's scaling configuration.

Review the available settings:

- Hosting plan
- Maximum instance count
- Automatic scaling
- Instance configuration

Available scaling options depend on the hosting plan.

---

### Step 7: Explore Networking and Security

Navigate to:

```text
Function App
    ├── Networking
    ├── Authentication
    └── Identity
```

Review:

- Public network access
- Access restrictions
- Managed Identity
- Microsoft Entra ID authentication
- Private Endpoint and VNet Integration availability

Creating additional networking resources is not required for this lab.

---

### Step 8: Monitor Function Execution

Navigate to:

```text
Function App
    └── Monitoring
          └── Application Insights
```

Review function executions, requests, failures, and application logs.

Generate several HTTP requests before checking the monitoring data.

---

### Step 9: Query Logs Using KQL

Open the Log Analytics Workspace associated with Application Insights.

View application logs:

```kql
AppTraces
| take 10
```

Search for function execution messages:

```kql
AppTraces
| where Message contains "HTTP function executed"
```

View HTTP requests:

```kql
AppRequests
| sort by TimeGenerated desc
| take 10
```

View failed requests:

```kql
AppRequests
| where Success == false
```

> [!NOTE]
> These queries use workspace-based Application Insights tables.
> Telemetry may take several minutes to appear.

---

### Step 10: Explore Deployment Options

Navigate to:

```text
Function App
    └── Deployment
          └── Deployment Center
```

Review the available deployment sources and CI/CD integration options.

External deployment methods such as GitHub Actions and Azure DevOps
can automate future application updates.

---

### Step 11: Clean Up Resources

Navigate to:

```text
Resource Groups
    └── rg-functions-demo
          └── Delete resource group
```

Delete the dedicated lab resources after completing the exercise.

> [!NOTE]
> Function execution may qualify for free grants.
> Storage Accounts, Application Insights, and other associated
> resources may incur charges.

---

## Key Takeaways

- Hosting plans determine compute, scaling, networking, and pricing.
- Application Settings provide environment-specific configuration.
- host.json manages shared runtime behavior.
- Azure Functions supports automatic scaling.
- VNet Integration provides outbound private connectivity.
- Private Endpoints provide inbound private connectivity.
- Managed Identity eliminates the need for stored credentials.
- Azure Functions supports multiple deployment methods.
- Application Insights provides monitoring and troubleshooting.

---

## References

- [Azure Functions Hosting Plans](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)
- [Application Settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings)
- [Azure Functions Networking](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options)
- [Deployment Methods](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies)
- [Azure Functions Monitoring](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring)
