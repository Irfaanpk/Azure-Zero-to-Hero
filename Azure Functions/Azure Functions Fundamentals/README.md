# Azure Functions Fundamentals

## What is Azure Functions?

Azure Functions is a serverless computing service that allows developers to execute code without managing the underlying servers.

Azure manages the infrastructure, runtime environment, and scaling according to the selected hosting plan.

Functions can execute automatically in response to events such as HTTP requests, scheduled timers, file uploads, and queue messages.

```mermaid
flowchart LR
    A[Event] --> B[Azure Function]
    B --> C[Execute Code]
    C --> D[Return Result]
```

---

## What is Serverless Computing?

Serverless computing is a cloud computing model where the cloud provider manages the underlying infrastructure, allowing developers to focus on application code.

Although servers still exist, developers do not need to manage them directly.

### Benefits

- No direct server management
- Automatic scaling
- Event-driven execution
- Reduced operational overhead
- Faster application development
- Consumption-based pricing on supported hosting plans

---

## Traditional Computing vs Serverless Computing

| Feature | Traditional Computing | Serverless Computing |
|---|---|---|
| Infrastructure | User manages servers | Cloud provider manages servers |
| Scaling | Manual or configured autoscaling | Automatic on supported plans |
| Billing | Provisioned infrastructure | Depends on hosting plan |
| Maintenance | User responsibility | Mostly provider responsibility |
| Execution | Applications generally run continuously | Functions execute in response to events |
| Example | Azure Virtual Machine | Azure Functions |

---

## Azure Functions Architecture

```mermaid
flowchart TD
    A[Event Sources] --> B[Trigger]
    B --> C[Function App]
    C --> D[Function Runtime]
    D --> E[Function Code]
    E --> F[Output Binding]
    F --> G[Destination Service]
```

| Component | Description |
|---|---|
| Function App | Container for one or more functions |
| Function | Individual unit of executable code |
| Trigger | Event that starts function execution |
| Input Binding | Provides additional input data |
| Output Binding | Sends data to another service |
| Function Runtime | Executes and manages function code |
| Hosting Plan | Determines compute, scaling, and billing |
| Storage Account | Supports function runtime operations |
| Application Insights | Monitors function execution and performance |

---

## Function App vs Function

A Function App is an Azure resource that contains one or more individual functions.

Functions within the same Function App share application settings, runtime configuration, and deployment lifecycle.

```mermaid
flowchart TD
    A[Function App] --> B[HTTP Function]
    A --> C[Timer Function]
    A --> D[Blob Function]
    A --> E[Queue Function]
```

| Function App | Function |
|---|---|
| Azure resource | Individual executable code |
| Contains multiple functions | Performs a specific task |
| Defines shared configuration | Defines business logic |
| Deployment and management boundary | Executes when triggered |

### Example

```text
Function App: ecommerce-functions

Functions:
├── ProcessOrder
├── SendNotification
├── GenerateInvoice
└── ProcessUploadedImage
```

---

## Supported Programming Languages

Azure Functions supports multiple programming languages.

| Language | Example Use Case |
|---|---|
| Python | Automation and data processing |
| JavaScript | APIs and event processing |
| TypeScript | Web application backends |
| C# | Enterprise applications |
| Java | Enterprise and backend services |
| PowerShell | Infrastructure automation |

Language and runtime version availability depend on the hosting plan and operating system.

---

## Azure Functions Triggers

A Trigger determines when a function should execute.

Every function must have exactly one trigger.

```mermaid
flowchart LR
    A[HTTP Request] --> E[Azure Functions]
    B[Scheduled Timer] --> E
    C[Blob Upload] --> E
    D[Queue Message] --> E
```

Each event source shown above triggers a separate function.

### Common Trigger Types

| Trigger | Execution Event |
|---|---|
| HTTP Trigger | HTTP request received |
| Timer Trigger | Scheduled time reached |
| Blob Trigger | Blob created or updated |
| Queue Trigger | Storage Queue message received |
| Service Bus Trigger | Service Bus message received |
| Event Grid Trigger | Event Grid event received |
| Event Hub Trigger | Event Hub event received |
| Cosmos DB Trigger | Changes detected in Cosmos DB |

---

## HTTP Trigger

An HTTP Trigger executes a function when an HTTP request is received.

It is commonly used for REST APIs, webhooks, and application backends.

```mermaid
flowchart LR
    A[Client] -->|HTTP Request| B[Azure Function]
    B --> C[Execute Logic]
    C -->|HTTP Response| A
```

### Use Cases

- REST APIs
- Webhooks
- Backend services
- Application integrations
- Automation endpoints

### Python Example

```python
import azure.functions as func

app = func.FunctionApp()

@app.route(
    route="hello",
    auth_level=func.AuthLevel.FUNCTION
)
def hello(req: func.HttpRequest) -> func.HttpResponse:
    return func.HttpResponse(
        "Hello from Azure Functions!",
        status_code=200
    )
```

Example endpoint:

```text
https://<function-app-name>.azurewebsites.net/api/hello
```

---

## HTTP Trigger Authorization Levels

| Authorization Level | Description |
|---|---|
| Anonymous | No function access key required |
| Function | Requires a function or host key |
| Admin | Requires the master key |

Function keys provide basic access control.

For production applications, consider Microsoft Entra ID authentication or Azure API Management for stronger authentication and authorization.

---

## Timer Trigger

A Timer Trigger executes a function according to a configured schedule.

```mermaid
flowchart LR
    A[Scheduled Timer] --> B[Azure Function]
    B --> C[Execute Scheduled Task]
```

### Use Cases

- Automated backups
- Scheduled reports
- Resource cleanup
- Infrastructure automation
- Periodic health checks

Azure Functions uses NCRONTAB expressions for timer scheduling.

### NCRONTAB Format

```text
{second} {minute} {hour} {day} {month} {day-of-week}
```

| Expression | Schedule |
|---|---|
| `0 */5 * * * *` | Every 5 minutes |
| `0 0 * * * *` | Every hour |
| `0 0 9 * * *` | Every day at 9 AM |
| `0 0 0 * * *` | Every day at midnight |
| `0 0 9 * * 1` | Every Monday at 9 AM |

Timer schedules use UTC by default.

### Python Example

```python
import azure.functions as func
import logging

app = func.FunctionApp()

@app.timer_trigger(
    schedule="0 */5 * * * *",
    arg_name="timer",
    run_on_startup=False
)
def scheduled_task(timer: func.TimerRequest):
    logging.info("Scheduled function executed.")
```

This function executes every five minutes.

---

## Blob Trigger

A Blob Trigger executes a function when a blob is created or updated in a monitored Azure Storage container.

```mermaid
flowchart LR
    A[Upload File] --> B[Blob Storage]
    B --> C[Blob Trigger]
    C --> D[Azure Function]
    D --> E[Process File]
```

### Use Cases

- Image processing
- Document processing
- Log analysis
- File validation
- Data transformation

### Python Example

```python
import azure.functions as func
import logging

app = func.FunctionApp()

@app.blob_trigger(
    arg_name="myblob",
    path="uploads/{name}",
    connection="AzureWebJobsStorage"
)
def process_blob(myblob: func.InputStream):
    logging.info(f"File name: {myblob.name}")
    logging.info(f"File size: {myblob.length} bytes")
```

Whenever a supported blob event is detected in the `uploads`
container, the function processes the blob.

---

## Queue Trigger

A Queue Trigger executes a function when a message becomes available in an Azure Storage Queue.

```mermaid
flowchart LR
    A[Application] --> B[Storage Queue]
    B --> C[Queue Trigger]
    C --> D[Azure Function]
    D --> E[Process Message]
```

### Use Cases

- Order processing
- Background jobs
- Email notifications
- Asynchronous processing
- Distributed application workflows

### Python Example

```python
import azure.functions as func
import logging

app = func.FunctionApp()

@app.queue_trigger(
    arg_name="msg",
    queue_name="orders",
    connection="AzureWebJobsStorage"
)
def process_order(msg: func.QueueMessage):
    message = msg.get_body().decode("utf-8")
    logging.info(f"Order received: {message}")
```

If processing fails, Azure Functions can retry the message.

Messages that exceed the configured retry limit can be moved
to a poison queue for investigation.

---

## Trigger Comparison

| Trigger | Execution Condition | Example |
|---|---|---|
| HTTP | HTTP request received | REST API |
| Timer | Scheduled time reached | Daily cleanup |
| Blob | Blob created or updated | Image processing |
| Queue | Queue message available | Order processing |

---

## Azure Functions Bindings

Bindings provide a declarative way to connect Azure Functions
with other services without writing extensive integration code.

There are two main binding types:

- Input Binding
- Output Binding

```mermaid
flowchart LR
    A[Trigger] --> C[Azure Function]
    B[Input Binding] --> C
    C --> D[Output Binding]
    D --> E[Destination Service]
```

A function can have multiple input and output bindings,
but it must have exactly one trigger.

Bindings are optional.

---

## Input Binding

An Input Binding retrieves additional data from an external service
and makes it available to the function.

```mermaid
flowchart LR
    A[HTTP Request] --> C[Azure Function]
    B[Blob Storage] -->|Input Binding| C
    C --> D[HTTP Response]
```

### Python Example

```python
import azure.functions as func

app = func.FunctionApp()

@app.route(
    route="read-file",
    auth_level=func.AuthLevel.FUNCTION
)
@app.blob_input(
    arg_name="myblob",
    path="uploads/sample.txt",
    connection="AzureWebJobsStorage"
)
def read_file(
    req: func.HttpRequest,
    myblob: func.InputStream
) -> func.HttpResponse:

    content = myblob.read().decode("utf-8")

    return func.HttpResponse(content)
```

The HTTP Trigger starts the function, and the Input Binding
retrieves the file from Blob Storage.

---

## Output Binding

An Output Binding sends data from a function to another service.

```mermaid
flowchart LR
    A[HTTP Request] --> B[Azure Function]
    B -->|Output Binding| C[Storage Queue]
```

### Python Example

```python
import azure.functions as func

app = func.FunctionApp()

@app.route(
    route="create-order",
    auth_level=func.AuthLevel.FUNCTION
)
@app.queue_output(
    arg_name="message",
    queue_name="orders",
    connection="AzureWebJobsStorage"
)
def create_order(
    req: func.HttpRequest,
    message: func.Out[str]
) -> func.HttpResponse:

    message.set("New order received")

    return func.HttpResponse(
        "Order submitted successfully",
        status_code=200
    )
```

The function automatically sends a message to Azure Storage Queue
through the Output Binding.

---

## Trigger vs Input Binding vs Output Binding

| Feature | Trigger | Input Binding | Output Binding |
|---|---|---|---|
| Purpose | Starts execution | Retrieves data | Sends data |
| Required | Yes | No | No |
| Quantity | Exactly one | Multiple supported | Multiple supported |
| Example | HTTP request | Read Blob Storage | Write to Storage Queue |

---

## Event-Driven Architecture

Event-driven architecture allows applications to respond
automatically to events instead of continuously checking for changes.

### Example: E-commerce Order Processing

```mermaid
flowchart TD
    A[Customer Places Order] --> B[HTTP Function]
    B -->|Output Binding| C[Storage Queue]
    C -->|Queue Trigger| D[Order Processing Function]
    D --> E[Process Order]
    E --> F[Send Notification]
```

### Workflow

1. A customer submits an order.
2. An HTTP-triggered function receives the request.
3. An Output Binding sends the order to Storage Queue.
4. A Queue Trigger starts another function.
5. The second function processes the order.
6. A notification is sent to the customer.

This architecture separates application components and supports
asynchronous processing.

---

## Azure Functions Runtime

The Azure Functions Runtime manages function execution.

Its responsibilities include:

- Detecting trigger events
- Loading function code
- Executing functions
- Managing bindings
- Handling execution logs
- Coordinating function instances

The language worker executes function code for supported
language-specific programming models.

---

## Cold Start and Warm Start

| Cold Start | Warm Start |
|---|---|
| A new function instance must initialize | An initialized instance is available |
| Higher initial response time | Generally faster response |
| Runtime and dependencies are loaded | Runtime is already initialized |

```mermaid
flowchart TD
    A[Incoming Request] --> B{Instance Available?}
    B -->|No| C[Initialize Instance]
    C --> D[Execute Function]
    B -->|Yes| D
    D --> E[Return Response]
```

Cold starts can occur when functions scale from zero or when
new instances are initialized.

Supported always-ready or prewarmed instance configurations
can help reduce cold-start latency.

---

## Azure Functions vs Azure App Service vs Azure Virtual Machines

| Feature | Azure Functions | Azure App Service | Azure VM |
|---|---|---|---|
| Service Model | Serverless / FaaS | PaaS | IaaS |
| Primary Purpose | Event-driven code | Web applications and APIs | General-purpose computing |
| Server Management | Azure managed | Azure managed | User managed |
| Execution | Trigger-based | Application hosting | General workloads |
| Scaling | Hosting-plan dependent | Configurable autoscaling | Manual or autoscaling |
| Infrastructure Control | Low | Moderate | High |

---

## Practical Lab

### Objective

Create and test an HTTP-triggered Azure Function using Python,
then implement a Timer Trigger using Azure Functions Core Tools.

### Lab Architecture

```mermaid
flowchart LR
    A[Browser or curl] --> B[HTTP Trigger]
    C[Scheduled Timer] --> D[Timer Trigger]
    B --> E[Function Runtime]
    D --> E
    E --> F[Execute Python Code]
    F --> G[Response or Logs]
```

---

### Step 1: Install Prerequisites

Install the following tools:

- Python 3.12
- Visual Studio Code
- Azure Functions extension for VS Code
- Azure Functions Core Tools v4
- Azurite storage emulator

Verify Python:

```bash
python --version
```

Verify Azure Functions Core Tools:

```bash
func --version
```

Official installation guide:

https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local

---

### Step 2: Create a Function Project

Create a project directory:

```bash
mkdir azure-functions-demo
cd azure-functions-demo
```

Initialize the project:

```bash
func init . --python --model V2
```

Create an HTTP-triggered function:

```bash
func new --name HttpTrigger --template "HTTP trigger" --authlevel anonymous
```

### Project Structure

```text
azure-functions-demo/
├── function_app.py
├── host.json
├── local.settings.json
├── requirements.txt
└── .gitignore
```

| File | Purpose |
|---|---|
| function_app.py | Contains function code and decorators |
| host.json | Defines function host configuration |
| local.settings.json | Stores local application settings |
| requirements.txt | Defines Python dependencies |
| .gitignore | Excludes unnecessary or sensitive files |

---

### Step 3: Configure the HTTP Function

Replace the contents of `function_app.py` with:

```python
import azure.functions as func
import logging

app = func.FunctionApp(
    http_auth_level=func.AuthLevel.ANONYMOUS
)

@app.route(route="hello")
def hello(req: func.HttpRequest) -> func.HttpResponse:

    logging.info("HTTP function executed.")

    name = req.params.get("name", "Azure User")

    return func.HttpResponse(
        f"Hello {name}, Welcome to Azure Functions!",
        status_code=200
    )
```

---

### Step 4: Install Python Dependencies

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on Linux:

```bash
source .venv/bin/activate
```

For Windows Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Ensure `requirements.txt` contains:

```text
azure-functions
```

---

### Step 5: Configure Local Storage

Install Azurite using npm if Node.js is available:

```bash
npm install -g azurite
```

Start Azurite in a separate terminal:

```bash
azurite
```

Configure `local.settings.json`:

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "python"
  }
}
```

Azurite emulates Azure Storage locally and supports testing
storage-dependent functions without provisioning Azure resources.

---

### Step 6: Start the Function App

```bash
func start
```

Expected endpoint:

```text
http://localhost:7071/api/hello
```

---

### Step 7: Test the HTTP Trigger

Open the browser:

```text
http://localhost:7071/api/hello?name=Student
```

Alternatively:

```bash
curl "http://localhost:7071/api/hello?name=Student"
```

Expected output:

```text
Hello Student, Welcome to Azure Functions!
```

The function executes whenever an HTTP request is received.

---

### Step 8: Add a Timer Trigger

Add the following code to the existing `function_app.py` file.

Do not create another FunctionApp object.

```python
@app.timer_trigger(
    schedule="0 */1 * * * *",
    arg_name="timer",
    run_on_startup=False
)
def scheduled_task(timer: func.TimerRequest):

    logging.info("Timer function executed successfully.")
```

The function executes every minute.

Restart the Function App:

```bash
func start
```

---

### Step 9: Verify Timer Execution

Observe the terminal logs.

Expected output:

```text
Executing 'Functions.scheduled_task'

Timer function executed successfully.

Executed 'Functions.scheduled_task' (Succeeded)
```

The Timer Trigger executes automatically without an HTTP request.

---

### Step 10: Add a Queue Output Binding

Add the following code to `function_app.py`:

```python
@app.route(route="create-order")
@app.queue_output(
    arg_name="message",
    queue_name="orders",
    connection="AzureWebJobsStorage"
)
def create_order(
    req: func.HttpRequest,
    message: func.Out[str]
) -> func.HttpResponse:

    order_id = req.params.get("id", "1001")

    message.set(f"Order ID: {order_id}")

    return func.HttpResponse(
        f"Order {order_id} submitted successfully."
    )
```

This function receives an HTTP request and sends an order
message to Storage Queue.

---

### Step 11: Add a Queue Trigger

Add the following code:

```python
@app.queue_trigger(
    arg_name="msg",
    queue_name="orders",
    connection="AzureWebJobsStorage"
)
def process_order(msg: func.QueueMessage):

    order = msg.get_body().decode("utf-8")

    logging.info(f"Processing order: {order}")
```

Restart the Function App:

```bash
func start
```

Test the workflow:

```bash
curl "http://localhost:7071/api/create-order?id=1001"
```

Expected HTTP response:

```text
Order 1001 submitted successfully.
```

Expected function log:

```text
Processing order: Order ID: 1001
```

### Workflow

```mermaid
flowchart LR
    A[HTTP Request] --> B[Create Order Function]
    B -->|Output Binding| C[Storage Queue]
    C -->|Queue Trigger| D[Process Order Function]
    D --> E[Execution Logs]
```

---

### Step 12: Test Blob Trigger and Input Binding

Using Azure Storage Explorer, connect to the local Azurite emulator.

Create a Blob Storage container:

```text
uploads
```

Add the following functions to `function_app.py`:

```python
@app.blob_trigger(
    arg_name="myblob",
    path="uploads/{name}",
    connection="AzureWebJobsStorage"
)
def process_blob(myblob: func.InputStream):

    logging.info(f"Blob received: {myblob.name}")
    logging.info(f"Blob size: {myblob.length} bytes")


@app.route(route="read-file")
@app.blob_input(
    arg_name="myblob",
    path="uploads/sample.txt",
    connection="AzureWebJobsStorage"
)
def read_file(
    req: func.HttpRequest,
    myblob: func.InputStream
) -> func.HttpResponse:

    return func.HttpResponse(
        myblob.read().decode("utf-8")
    )
```

Restart the Function App.

Create a file named `sample.txt`:

```text
Welcome to Azure Blob Storage.
```

Upload the file to the `uploads` container.

Observe the Blob Trigger execution logs.

Test the Input Binding:

```bash
curl "http://localhost:7071/api/read-file"
```

Expected output:

```text
Welcome to Azure Blob Storage.
```

Blob Trigger detection using the local emulator may not be immediate.

---

### Step 13: Verify All Functions

The Function App now contains:

| Function | Trigger | Binding |
|---|---|---|
| hello | HTTP | None |
| scheduled_task | Timer | None |
| create_order | HTTP | Queue Output |
| process_order | Queue | None |
| process_blob | Blob | None |
| read_file | HTTP | Blob Input |

All functions run within the same local Function App.

Azure deployment, hosting plans, application settings,
networking, and scaling are covered in:

**Section 18.2 — Azure Functions Configuration and Deployment**

---

### Step 14: Clean Up

Stop the Function App:

```text
Ctrl + C
```

Stop Azurite:

```text
Ctrl + C
```

Deactivate the Python virtual environment:

```bash
deactivate
```

> [!NOTE]
> This lab runs locally using Azure Functions Core Tools and
> Azurite. No Azure resources need to be provisioned.

---

## Best Practices

- Keep functions small and focused on specific tasks.
- Use environment variables for configuration.
- Avoid hardcoding credentials and connection strings.
- Use Managed Identity where supported.
- Implement proper exception handling.
- Design event processing functions to be idempotent.
- Use asynchronous processing for background tasks.
- Monitor function execution using Application Insights.
- Protect production HTTP endpoints.
- Never commit sensitive local.settings.json values to Git.

---

## Key Takeaways

- Azure Functions provides serverless computing.
- A Function App contains one or more functions.
- Triggers determine when functions execute.
- Every function requires exactly one trigger.
- HTTP Triggers respond to HTTP requests.
- Timer Triggers execute scheduled tasks.
- Blob Triggers respond to blob changes.
- Queue Triggers process queue messages.
- Input Bindings retrieve external data.
- Output Bindings send data to external services.
- Azure Functions supports event-driven architecture.
- Azure Functions Core Tools enables local development.
- Azurite enables local Azure Storage emulation.

---

## References

- [Azure Functions Overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview)
- [Azure Functions Triggers and Bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings)
- [HTTP Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger)
- [Timer Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer)
- [Blob Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger)
- [Queue Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger)
- [Python Developer Guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python)
- [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local)
- [Azurite Storage Emulator](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite)
