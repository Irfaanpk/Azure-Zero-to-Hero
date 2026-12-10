# Azure Functions Fundamentals

## What is Azure Functions?

Azure Functions is a serverless computing service that allows you to execute code without managing the underlying servers.

Functions execute automatically in response to events such as HTTP requests, scheduled timers, file uploads, and queue messages.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "padding": 25}}}%%
flowchart LR
    A["Event"] --> B["Trigger"]
    B --> C["Function"]
    C --> D["Result"]
```

---

## Serverless Computing

Serverless computing allows developers to focus on application code while the cloud provider manages the underlying infrastructure.

### Benefits

- No direct server management
- Automatic scaling
- Event-driven execution
- Reduced operational overhead
- Consumption-based pricing on supported plans

---

## Azure Functions Components

| Component | Description |
|---|---|
| Function App | Contains and manages one or more functions |
| Function | Individual unit of executable code |
| Trigger | Determines when a function executes |
| Input Binding | Retrieves data from another service |
| Output Binding | Sends data to another service |
| Runtime | Manages function execution |
| Hosting Plan | Determines compute, scaling, and pricing |
| Storage Account | Supports function runtime operations |
| Application Insights | Monitors function execution |

---

## Function App vs Function

A Function App is an Azure resource that contains one or more functions.

Functions within a Function App share runtime configuration, application settings, and deployment lifecycle.

```text
Function App
├── HTTP Function
├── Timer Function
├── Blob Function
└── Queue Function
```

| Function App | Function |
|---|---|
| Management container | Individual executable code |
| Contains multiple functions | Performs a specific task |
| Shared configuration | Individual business logic |

---

## Supported Programming Languages

- Python
- JavaScript
- TypeScript
- C#
- Java
- PowerShell

---

## Azure Functions Triggers

A trigger determines when a function should execute.

Every function must have exactly one trigger.

| Trigger | Purpose | Example |
|---|---|---|
| HTTP Trigger | Executes when an HTTP request is received | REST API |
| Timer Trigger | Executes at a scheduled time | Daily reports |
| Blob Trigger | Executes when a blob is created or updated | Image processing |
| Queue Trigger | Executes when a queue message is available | Order processing |
| Service Bus Trigger | Processes Service Bus messages | Enterprise messaging |
| Event Grid Trigger | Responds to events | Resource notifications |
| Event Hub Trigger | Processes streaming events | Log processing |
| Cosmos DB Trigger | Responds to database changes | Data processing |

---

## HTTP Trigger

Executes a function whenever an HTTP request is received.

```text
Client → HTTP Request → Function → HTTP Response
```

### Use Cases

- REST APIs
- Webhooks
- Backend services
- Application integration

### Authorization Levels

| Level | Description |
|---|---|
| Anonymous | No function key required |
| Function | Requires a function or host key |
| Admin | Requires the master key |

---

## Timer Trigger

Executes a function automatically according to a schedule.

```text
Schedule → Timer Trigger → Function
```

Azure Functions supports NCRONTAB expressions.

### Syntax

```text
Second Minute Hour Day Month DayOfWeek
```

| Expression | Schedule |
|---|---|
| `0 */1 * * * *` | Every minute |
| `0 */5 * * * *` | Every five minutes |
| `0 0 * * * *` | Every hour |
| `0 0 9 * * *` | Every day at 9 AM |
| `0 0 0 * * *` | Every day at midnight |

Timer schedules use UTC by default.

---

## Blob Trigger

Executes a function when a file is created or updated in an Azure Blob Storage container.

```text
File Upload → Blob Storage → Function → Process File
```

### Use Cases

- Image processing
- Document processing
- Log analysis
- File validation

---

## Queue Trigger

Executes a function when a message becomes available in Azure Storage Queue.

```text
Application → Storage Queue → Function → Process Message
```

### Use Cases

- Order processing
- Background tasks
- Email notifications
- Asynchronous processing

---

## Azure Functions Bindings

Bindings provide a declarative way to connect functions with other Azure services without writing extensive integration code.

### Input Binding

Retrieves additional data from an external service.

```text
Blob Storage → Input Binding → Function
```

### Output Binding

Sends data from a function to another service.

```text
Function → Output Binding → Storage Queue
```

### Trigger vs Bindings

| Trigger | Input Binding | Output Binding |
|---|---|---|
| Starts execution | Retrieves data | Sends data |
| Mandatory | Optional | Optional |
| Exactly one | Multiple supported | Multiple supported |

---

## Event-Driven Architecture

Event-driven architecture allows applications to respond automatically to events.

Example: E-commerce order processing.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "padding": 25}}}%%
flowchart LR
    A["Order"] --> B["HTTP Function"]
    B --> C["Queue"]
    C --> D["Queue Function"]
    D --> E["Process Order"]
```

---

## Cold Start vs Warm Start

| Cold Start | Warm Start |
|---|---|
| New function instance initializes | Existing instance is available |
| Higher initial response time | Faster response |
| Runtime must be loaded | Runtime is already loaded |

---

## Practical Lab

### Objective

Create an Azure Function App using the Azure Portal and test
HTTP and Timer Triggers without using Azure CLI.

### Lab Architecture

```text
Azure Function App
├── HTTP Trigger
│   └── Browser Request
└── Timer Trigger
    └── Scheduled Execution
```

---

### Step 1: Create a Function App

Navigate to:

```text
Azure Portal
    └── Function App
          └── Create
```

Select the **Consumption** hosting plan (Windows).

Configure:

| Configuration | Value |
|---|---|
| Resource Group | rg-functions-demo |
| Function App Name | func-demo-app12345 |
| Operating System | Windows |
| Runtime Stack | Node.js |
| Version | Supported version |
| Region | Central India |
| Hosting Plan | Consumption |

Select a supported runtime that allows in-portal function editing.

> [!NOTE]
> Function App names must be globally unique.
> Windows Consumption is selected for this portal-based lab.
> Flex Consumption and Python may require external development tools.

---

### Step 2: Configure Storage and Monitoring

Under the Storage and Monitoring configuration, configure:

| Configuration | Value |
|---|---|
| Storage Account | Create new |
| Storage Redundancy | LRS, if available |
| Application Insights | Enable |

Select:

```text
Review + create → Create
```

Wait until the deployment completes.

---

### Step 3: Create an HTTP Trigger

Navigate to:

```text
Function App
    └── Functions
          └── Create
```

Select the portal-based development option, if available.

Configure:

| Configuration | Value |
|---|---|
| Template | HTTP Trigger |
| Function Name | HttpTriggerDemo |
| Authorization Level | Function |

Select **Create**.

---

### Step 4: Explore Function Code

Navigate to:

```text
HttpTriggerDemo
    └── Code + Test
```

Review the automatically generated function code.

The function receives an HTTP request and returns an HTTP response.

---

### Step 5: Test the HTTP Trigger

Select:

```text
Code + Test
    └── Test/Run
```

Configure:

| Configuration | Value |
|---|---|
| HTTP Method | GET |
| Query Parameter | name |
| Value | Student |

Select **Run**.

Expected response from the standard HTTP template:

```text
Hello, Student
```

The exact response depends on the generated template.

---

### Step 6: Access the Function Through Browser

Navigate to:

```text
HttpTriggerDemo
    └── Get Function URL
```

Copy the generated URL and open it in the browser.

Example:

```text
https://<function-hostname>/api/HttpTriggerDemo?code=<function-key>&name=Student
```

The HTTP Trigger executes whenever the URL is accessed.

> [!IMPORTANT]
> Do not share or commit function keys to GitHub.

---

### Step 7: Create a Timer Trigger

Navigate to:

```text
Function App
    └── Functions
          └── Create
```

Configure:

| Configuration | Value |
|---|---|
| Template | Timer Trigger |
| Function Name | TimerTriggerDemo |
| Schedule | 0 */1 * * * * |

Select **Create**.

The function executes automatically every minute.

---

### Step 8: Monitor Function Execution

Navigate to:

```text
TimerTriggerDemo
    └── Monitor
```

Alternatively:

```text
TimerTriggerDemo
    └── Code + Test
          └── Logs
```

Observe the function execution logs.

Verify:

- Execution time
- Execution status
- Function duration
- Successful executions
- Failed executions

Application Insights telemetry may take several minutes to appear.

---

### Step 9: Explore Blob and Queue Triggers

Navigate to:

```text
Function App
    └── Functions
          └── Create
```

Review the available templates:

- Azure Blob Storage Trigger
- Azure Queue Storage Trigger

Explore their configuration options, including storage account
connections, container paths, and queue names.

Also review the **Integration** section of an existing function
to explore triggers and input/output bindings, where supported.

---

### Step 10: Clean Up Resources

Navigate to:

```text
Resource Groups
    └── rg-functions-demo
          └── Delete resource group
```

Delete the resource group after completing the lab.

> [!NOTE]
> Azure Functions may qualify for free execution grants.
> Storage Accounts and Application Insights may incur charges.

---

## Key Takeaways

- Azure Functions provides serverless computing.
- A Function App contains one or more functions.
- Triggers determine when functions execute.
- HTTP Triggers respond to HTTP requests.
- Timer Triggers execute scheduled tasks.
- Blob Triggers respond to file changes.
- Queue Triggers process queue messages.
- Input Bindings retrieve data.
- Output Bindings send data.
- Azure Functions supports event-driven architecture.

---

## References

- [Azure Functions Overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview)
- [Triggers and Bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings)
- [Create a Function in Azure Portal](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal)
- [HTTP Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger)
- [Timer Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer)
