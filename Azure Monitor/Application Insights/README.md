# Application Insights

## What is Application Insights?

Application Insights is an Application Performance Monitoring (APM) feature of Azure Monitor used to monitor application performance, availability, failures, and dependencies.

It helps developers and administrators identify application issues and troubleshoot performance bottlenecks.

```mermaid
flowchart LR
    A[User] --> B[Application]
    B --> C[Application Insights]
    C --> D[Log Analytics Workspace]
    C --> E[Metrics and Dashboards]
    C --> F[Azure Monitor Alerts]
```

---

## Application Telemetry

Telemetry is monitoring data collected from an application's operations and behavior.

| Telemetry | Description |
|---|---|
| Requests | Incoming requests, response times, and status codes |
| Dependencies | Database queries, external APIs, and service calls |
| Exceptions | Application errors and exceptions |
| Traces | Application diagnostic messages |
| Availability | Application availability and endpoint health |
| Performance | Application execution and response times |
| Custom Events | Application-specific business or operational events |

---

## Application Instrumentation

Instrumentation enables applications to generate and send telemetry to Application Insights.

| Method | Description |
|---|---|
| Auto-instrumentation | Collects telemetry without modifying application code for supported environments |
| Code-based Instrumentation | Uses OpenTelemetry or supported SDKs to collect application telemetry |

The Azure Monitor OpenTelemetry Distro is recommended for supported new code-based instrumentation scenarios.

Application Insights supports various application technologies, including:

- .NET
- Java
- Python
- Node.js

---

## Application Insights Features

### Application Map

Visualizes application components and their dependencies.

```mermaid
flowchart LR
    A[User] --> B[Web Application]
    B --> C[SQL Database]
    B --> D[External API]
    B --> E[Storage Account]
```

Application Map helps identify failing dependencies and communication bottlenecks.

### Performance

Analyzes application performance using:

- Request duration
- Response time
- Request count
- Dependency duration
- Slow operations

### Failures

Helps investigate application failures using:

- Failed requests
- HTTP error codes
- Application exceptions
- Dependency failures

### Live Metrics

Provides near-real-time application monitoring.

- Incoming requests
- Failed requests
- Request duration
- Dependency activity
- Server performance

### Availability

Monitors application endpoint availability using scheduled availability tests.

```mermaid
flowchart LR
    A[Availability Test Locations] --> B[Application URL]
    B --> C{Endpoint Available?}
    C -->|Yes| D[Successful Test]
    C -->|No| E[Failed Test]
    E --> F[Azure Monitor Alert]
```

### Transaction Search

Provides detailed information about individual application operations, including correlated requests, dependencies, traces, and exceptions.

---

## Application Insights vs Azure Monitor Agent

| Feature | Application Insights | Azure Monitor Agent |
|---|---|---|
| Monitoring Level | Application level | Guest operating system level |
| Requests | Supported | Not directly supported |
| Exceptions | Supported | Not directly supported |
| Application Dependencies | Supported | Not directly supported |
| Linux Syslog | Not the primary purpose | Supported |
| Windows Event Logs | Not the primary purpose | Supported |
| Configuration | Application instrumentation | Data Collection Rules |

---

## Application Insights and Log Analytics

Workspace-based Application Insights stores application telemetry in a Log Analytics workspace.

| Workspace Table | Description |
|---|---|
| `AppRequests` | Application requests |
| `AppDependencies` | Dependency calls |
| `AppExceptions` | Application exceptions |
| `AppTraces` | Application traces |
| `AppAvailabilityResults` | Availability test results |
| `AppPerformanceCounters` | Performance counters |
| `AppEvents` | Custom application events |

---

## Application Insights and Alerts

Application Insights integrates with Azure Monitor Alerts and Action Groups.

```mermaid
flowchart LR
    A[Application] --> B[Application Insights]
    B --> C[High Failure Rate]
    C --> D[Alert Rule]
    D --> E[Action Group]
    E --> F[Email Notification]
```

Common alert scenarios:

- High application failure rate
- Increased response time
- Application unavailability
- Dependency failures
- Increased exception count

---

## Practical Lab

### Objective

Enable Application Insights for an Azure App Service and monitor application requests, response times, failures, and availability.

### Lab Architecture

```mermaid
flowchart LR
    A[User] --> B[Azure App Service]
    B --> C[Application Insights]
    C --> D[Log Analytics Workspace]
    D --> E[KQL Queries]
    C --> F[Monitoring Dashboards]
```

### Step 1: Create or Select an App Service

Use an existing Azure Web App with a deployed application and a runtime that supports Application Insights auto-instrumentation.

| Configuration | Value |
|---|---|
| Resource Group | rg-monitoring |
| Web App | Existing test application |
| Application Insights | appinsights-demo |
| Log Analytics Workspace | law-ama-demo |

### Step 2: Enable Application Insights

Navigate to:

```text
Azure Portal
    └── App Services
          └── Web App
                └── Monitoring
                      └── Application Insights
```

1. Select **Enable Application Insights**.
2. Create or select an Application Insights resource.
3. Select the appropriate Log Analytics workspace.
4. Apply the configuration.
5. Restart the application if required.

> [!NOTE]
> Auto-instrumentation availability depends on the application
> runtime and hosting environment. Unsupported applications
> require code-based instrumentation.

### Step 3: Verify Application Configuration

Navigate to:

```text
App Service
    └── Settings
          └── Environment variables
```

Verify the Application Insights connection string:

```text
APPLICATIONINSIGHTS_CONNECTION_STRING
```

The connection string identifies the Application Insights resource to which telemetry is sent.

A connection string alone does not enable telemetry collection without instrumentation.

### Step 4: Generate Application Traffic

Open the Web App URL:

```text
https://<your-app>.azurewebsites.net
```

Generate multiple requests using a browser or execute:

```bash
for i in {1..20}; do
    curl -s -o /dev/null \
    -w "%{http_code}\n" \
    https://<your-app>.azurewebsites.net
done
```

Generate a failed request using a nonexistent endpoint:

```bash
curl -i https://<your-app>.azurewebsites.net/nonexistent
```

The expected response is HTTP `404` if the application does not handle unknown routes differently.

### Step 5: Monitor Application Performance

Navigate to:

```text
Application Insights
    └── Investigate
          ├── Application Map
          ├── Performance
          ├── Failures
          ├── Transaction Search
          └── Live Metrics
```

Review:

- Request count
- Average response time
- Failed requests
- HTTP status codes
- Application dependencies

### Step 6: Query Application Telemetry

Open the associated **Log Analytics Workspace → Logs**.

#### View Application Requests

```kql
AppRequests
| take 10
```

#### View Failed Requests

```kql
AppRequests
| where Success == false
| project TimeGenerated, Name, ResultCode, DurationMs
| sort by TimeGenerated desc
```

#### Analyze Average Response Time

```kql
AppRequests
| summarize AverageResponseTime = avg(DurationMs)
    by bin(TimeGenerated, 5m)
| render timechart
```

#### Analyze HTTP Status Codes

```kql
AppRequests
| summarize TotalRequests = sum(ItemCount) by ResultCode
| render barchart
```

#### View Application Exceptions

```kql
AppExceptions
| take 10
```

#### View Application Dependencies

```kql
AppDependencies
| take 10
```

> [!NOTE]
> Exception and dependency tables may remain empty if the
> application has not generated the corresponding telemetry.
> An HTTP 404 response does not necessarily generate an exception.

### Step 7: Configure an Availability Test

Navigate to:

```text
Application Insights
    └── Availability
          └── Add Standard test
```

Configure:

| Configuration | Value |
|---|---|
| Test Name | webapp-availability-test |
| URL | Web App URL |
| Test Frequency | 5 minutes |
| Test Locations | Select available locations |
| Expected HTTP Status | 200 |

Create the availability test.

Wait for the test results and execute:

```kql
AppAvailabilityResults
| project TimeGenerated, Name, Success, DurationMs, Location
| sort by TimeGenerated desc
```

> [!NOTE]
> Standard availability tests require an endpoint reachable
> from the selected test locations and may incur additional charges.

### Step 8: Clean Up Resources

Delete unnecessary availability tests, Application Insights resources, and App Service resources after completing the lab to avoid additional charges.

---

## Key Takeaways

- Application Insights provides Application Performance Monitoring (APM).
- Application instrumentation enables telemetry collection.
- Application Map visualizes application dependencies.
- Live Metrics provides near-real-time monitoring.
- Availability tests monitor application endpoint availability.
- Application Insights integrates with Log Analytics, KQL, and Azure Monitor Alerts.
- Application Insights monitors application-level behavior, while AMA collects guest operating system data.

---

## References

- [Application Insights Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview)
- [Azure Monitor OpenTelemetry](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable)
- [Application Map](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-map)
- [Availability Tests](https://learn.microsoft.com/en-us/azure/azure-monitor/app/availability-overview)
