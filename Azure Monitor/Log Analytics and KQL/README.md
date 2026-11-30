# Azure Log Analytics and KQL

## What is Log Analytics?

Azure Log Analytics is a tool within Azure Monitor used to query, analyze, and troubleshoot log data stored in a Log Analytics workspace using Kusto Query Language (KQL).

## Log Analytics Workspace

A Log Analytics workspace is a centralized location where monitoring data from multiple Azure resources is stored and analyzed.

```mermaid
flowchart TD
    A[Azure Virtual Machines] --> D[Log Analytics Workspace]
    B[Azure Storage] --> D
    C[Azure Activity Logs] --> D
    D --> E[KQL Queries]
    E --> F[Query Results]
    E --> G[Alerts and Dashboards]
```

## Benefits of Log Analytics

- Centralized log management
- Infrastructure and application troubleshooting
- Performance monitoring
- Security and activity investigation
- Log-based alerts and reporting

---

## What is KQL?

Kusto Query Language (KQL) is a query language used to search, filter, aggregate, and analyze data in Azure Monitor Logs.

### Query Structure

```kql
TableName
| Operator
| Operator
```

Example:

```kql
AzureActivity
| where ActivityStatusValue =~ "Success"
| take 10
```

The pipe (`|`) passes the output of one operation to the next operation.

---

## Common KQL Operators

| Operator | Purpose |
|---|---|
| `where` | Filters records |
| `project` | Selects specific columns |
| `take` | Returns a limited number of records |
| `sort` | Sorts query results |
| `top` | Returns top records |
| `count` | Counts records |
| `summarize` | Aggregates and groups data |
| `distinct` | Returns unique values |
| `extend` | Creates calculated columns |
| `render` | Creates visualizations |

---

## KQL Operators with Examples

### 1. where

Filters records based on a condition.

```kql
AzureActivity
| where ActivityStatusValue =~ "Failure"
```

### 2. project

Displays only the selected columns.

```kql
AzureActivity
| project TimeGenerated, OperationNameValue, ActivityStatusValue
```

### 3. take

Returns up to the specified number of records.

```kql
AzureActivity
| take 10
```

### 4. sort

Sorts records in ascending or descending order.

```kql
AzureActivity
| sort by TimeGenerated desc
```

### 5. top

Returns the top records based on a specified column.

```kql
AzureActivity
| top 10 by TimeGenerated desc
```

### 6. count

Counts the total number of records.

```kql
AzureActivity
| count
```

### 7. summarize

Aggregates and groups records.

```kql
AzureActivity
| summarize Total = count() by ActivityStatusValue
```

### 8. distinct

Returns unique values from a column.

```kql
AzureActivity
| distinct ResourceGroup
```

### 9. extend

Creates a new calculated column.

```kql
AzureActivity
| extend Operation = OperationNameValue
| project TimeGenerated, Operation
```

### 10. render

Displays query results as a visualization.

```kql
AzureActivity
| summarize Total = count() by ActivityStatusValue
| render piechart
```

---

## Time-Based Queries

The `ago()` function filters records based on a relative time period.

```kql
AzureActivity
| where TimeGenerated > ago(1h)
```

| Function | Time Period |
|---|---|
| `ago(30m)` | Last 30 minutes |
| `ago(1h)` | Last 1 hour |
| `ago(6h)` | Last 6 hours |
| `ago(1d)` | Last 24 hours |
| `ago(7d)` | Last 7 days |

---

## Searching and Filtering Logs

### Search for Delete Operations

```kql
AzureActivity
| where OperationNameValue contains "delete"
```

### Combine Multiple Conditions

```kql
AzureActivity
| where ActivityStatusValue =~ "Failure"
| where TimeGenerated > ago(24h)
```

### Group Activities by Resource Group

```kql
AzureActivity
| summarize Total = count() by ResourceGroup
| sort by Total desc
```

---

## Common Log Analytics Tables

| Table | Description |
|---|---|
| `AzureActivity` | Azure resource management activities |
| `Heartbeat` | Monitoring agent heartbeat records |
| `Perf` | CPU, memory, and performance counters |
| `Syslog` | Linux operating system logs |
| `Event` | Windows event logs |
| `AzureDiagnostics` | Resource diagnostic logs |
| `SigninLogs` | Microsoft Entra ID sign-in logs |
| `AuditLogs` | Microsoft Entra ID audit logs |
| `ContainerLogV2` | Kubernetes container logs |

> **Note:** Available tables depend on the configured data sources, diagnostic settings, and data collection rules.

---

## Practical Lab

### Objective

Create a Log Analytics workspace, collect Azure Activity Logs, and analyze them using KQL.

### Step 1: Create a Log Analytics Workspace

1. Open the Azure Portal.
2. Search for **Log Analytics workspaces**.
3. Select **Create**.
4. Configure the following details:

| Configuration | Value |
|---|---|
| Subscription | Select your subscription |
| Resource Group | rg-monitoring |
| Workspace Name | law-demo |
| Region | Central India |

5. Select **Review + create**.
6. Select **Create**.

### Step 2: Configure Activity Log Export

1. Navigate to **Subscriptions**.
2. Select your subscription.
3. Open **Activity log**.
4. Select **Export Activity Logs**.
5. Select **Add diagnostic setting**.
6. Enter the diagnostic setting name as `activity-logs`.
7. Select the **Administrative** category.
8. Select **Send to Log Analytics workspace**.
9. Select `law-demo`.
10. Save the configuration.

### Step 3: Generate Activity Logs

Perform any Azure management operation:

- Create a resource group.
- Update a resource.
- Delete a test resource group.

### Step 4: Query Activity Logs

Navigate to:

```text
Log Analytics Workspace
    └── law-demo
          └── Logs
```

Run the following query:

```kql
AzureActivity
| take 10
```

> **Note:** Newly generated logs may take several minutes to appear in the workspace.

### Step 5: Analyze Failed Operations

```kql
AzureActivity
| where ActivityStatusValue =~ "Failure"
| project TimeGenerated, OperationNameValue, ResourceGroup
| sort by TimeGenerated desc
```

### Step 6: Analyze Activity Status

```kql
AzureActivity
| summarize Total = count() by ActivityStatusValue
| render piechart
```

### Step 7: Identify Recent Activities

```kql
AzureActivity
| where TimeGenerated > ago(1h)
| project TimeGenerated, OperationNameValue, ActivityStatusValue
| sort by TimeGenerated desc
```

### Step 8: Identify Who Performed an Operation

```kql
AzureActivity
| project TimeGenerated, Caller, OperationNameValue, ActivityStatusValue
| sort by TimeGenerated desc
```

---

## Key Takeaways

- Log Analytics provides centralized log querying and analysis.
- Log Analytics workspace stores collected monitoring data.
- KQL is used to filter, search, and analyze logs.
- Diagnostic settings route supported Azure logs to the workspace.
- Azure Monitor Agent and Data Collection Rules collect guest OS monitoring data.
- KQL queries can be used to create log-based alerts and dashboards.

---

## References

- [Azure Log Analytics Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview)
- [KQL Documentation](https://learn.microsoft.com/en-us/kusto/query/)
- [Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log)
