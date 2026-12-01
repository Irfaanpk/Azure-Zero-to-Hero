# Azure Monitor Agent and Data Collection Rules

## Azure Monitor Agent (AMA)

Azure Monitor Agent (AMA) is used to collect guest operating system monitoring data from Azure Virtual Machines, Azure Arc-enabled servers, and other supported machines.

### Supported Data Sources

- Windows Event Logs
- Linux Syslog
- Performance Counters
- Custom Logs

---

## Data Collection Rule (DCR)

A Data Collection Rule defines what monitoring data should be collected, how it should be processed, and where it should be sent.

```mermaid
flowchart LR
    A[Data Collection Rule] -. Configures .-> B[Azure Monitor Agent]
    C[Virtual Machine] --> B
    B --> D[Azure Monitor]
    D --> E[Log Analytics Workspace]
    E --> F[KQL Queries]
```

### DCR Components

| Component | Description |
|---|---|
| Data Sources | Defines which monitoring data is collected |
| Transformations | Filters or transforms supported data before ingestion |
| Destinations | Defines where the collected data is sent |
| Resource Association | Associates the DCR with monitored resources |

---

## AMA and DCR Relationship

| Component | Responsibility |
|---|---|
| Azure Monitor Agent | Collects monitoring data |
| Data Collection Rule | Defines collection and routing configuration |
| DCR Association | Connects the rule to monitored resources |
| Log Analytics Workspace | Stores collected monitoring data |
| KQL | Queries and analyzes collected data |

A single DCR can be associated with multiple virtual machines.

```mermaid
flowchart TD
    A[Data Collection Rule] --> B[VM 1]
    A --> C[VM 2]
    A --> D[VM 3]
    B --> E[Log Analytics Workspace]
    C --> E
    D --> E
```

---

## Supported Monitoring Data

### Windows Event Logs

Collects events from Windows operating systems.

Common event log channels:

- Application
- System
- Security

Common event levels:

- Critical
- Error
- Warning
- Information

### Linux Syslog

Collects system and application logs from Linux machines.

Common Syslog facilities:

- auth
- authpriv
- cron
- daemon
- kern
- syslog
- user

### Performance Counters

Collects operating system performance information.

- CPU utilization
- Memory utilization
- Disk performance
- Network performance

---

## Azure Monitor Agent vs Diagnostic Settings

| Feature | Azure Monitor Agent | Diagnostic Settings |
|---|---|---|
| Purpose | Collects guest OS data | Routes Azure platform monitoring data |
| Configuration | Data Collection Rules | Diagnostic Settings |
| Installation | Requires an agent on the machine | No guest OS agent required |
| Windows Event Logs | Supported | Not collected directly |
| Linux Syslog | Supported | Not collected directly |
| Guest OS Performance Counters | Supported | Not collected directly |
| Azure Resource Logs | Not the primary purpose | Supported |
| Azure Activity Logs | Not supported | Supported through subscription-level settings |

---

## Common Log Analytics Tables

| Table | Description |
|---|---|
| `Heartbeat` | Agent connectivity and health information |
| `Syslog` | Linux system logs |
| `Event` | Windows Event Logs |
| `Perf` | Performance counters |

---

## Practical Lab

### Objective

Configure Azure Monitor Agent and a Data Collection Rule to collect Linux Syslog and performance data from an Azure Virtual Machine.

### Lab Architecture

```mermaid
flowchart LR
    A[Ubuntu VM] --> B[Azure Monitor Agent]
    C[Data Collection Rule] -. Configures .-> B
    B --> D[Log Analytics Workspace]
    D --> E[KQL Queries]
```

### Step 1: Create a Log Analytics Workspace

Navigate to:

```text
Azure Portal
    └── Log Analytics workspaces
          └── Create
```

Configure the following details:

| Configuration | Value |
|---|---|
| Resource Group | rg-monitoring |
| Workspace Name | law-ama-demo |
| Region | Central India |

Select **Review + create** and **Create**.

### Step 2: Create a Virtual Machine

Create an Azure Virtual Machine with the following configuration:

| Configuration | Value |
|---|---|
| VM Name | ama-demo-vm |
| Operating System | Ubuntu 24.04 LTS |
| Region | Central India |
| Authentication | SSH Key or Password |

Ensure the VM is running and has connectivity to the required Azure Monitor endpoints.

### Step 3: Create a Data Collection Rule

Navigate to:

```text
Azure Portal
    └── Monitor
          └── Data Collection Rules
                └── Create
```

Configure the following details:

| Configuration | Value |
|---|---|
| Rule Name | dcr-ama-demo |
| Resource Group | rg-monitoring |
| Region | Central India |
| Platform Type | Linux |

Select **Next: Resources**.

### Step 4: Associate the Virtual Machine

1. Select **Add resources**.
2. Select `ama-demo-vm`.
3. Select **Apply**.
4. Proceed to **Collect and deliver**.

Azure can automatically install Azure Monitor Agent when the VM is added through the portal.

### Step 5: Configure Data Sources

Select **Add data source**.

Configure Linux Syslog:

| Configuration | Value |
|---|---|
| Data Source Type | Linux Syslog |
| Facility | user |
| Minimum Log Level | Info |

Optionally, add another data source for **Performance Counters** and select CPU, memory, and disk counters.

### Step 6: Configure Destination

Under **Destination**, configure:

| Configuration | Value |
|---|---|
| Destination Type | Azure Monitor Logs |
| Log Analytics Workspace | law-ama-demo |

Select **Add data source**.

Select **Review + create** and **Create**.

### Step 7: Verify Azure Monitor Agent

Navigate to:

```text
Virtual Machine
    └── ama-demo-vm
          └── Extensions + applications
```

Verify the following extension:

```text
AzureMonitorLinuxAgent
```

Expected provisioning status:

```text
Provisioning succeeded
```

### Step 8: Generate Linux Syslog Data

Connect to the Ubuntu VM using SSH.

Execute the following commands:

```bash
logger -p user.info "Azure Monitor Agent test log"
```

```bash
logger -p user.warning "Azure Monitor warning test"
```

```bash
logger -p user.err "Azure Monitor error test"
```

Verify the locally generated logs:

```bash
journalctl -t "$(whoami)" --since "10 minutes ago"
```

### Step 9: Verify Agent Connectivity

Navigate to:

```text
Log Analytics Workspace
    └── law-ama-demo
          └── Logs
```

Execute:

```kql
Heartbeat
| take 10
```

To check the latest heartbeat:

```kql
Heartbeat
| summarize LastHeartbeat = max(TimeGenerated) by Computer
```

### Step 10: Query Linux Syslog

```kql
Syslog
| take 10
```

Search for the generated test logs:

```kql
Syslog
| where SyslogMessage contains "Azure Monitor"
| project TimeGenerated, Computer, SeverityLevel, SyslogMessage
| sort by TimeGenerated desc
```

Example output:

| Computer | SeverityLevel | SyslogMessage |
|---|---|---|
| ama-demo-vm | info | Azure Monitor Agent test log |
| ama-demo-vm | warning | Azure Monitor warning test |
| ama-demo-vm | err | Azure Monitor error test |

### Step 11: Query Performance Data

If performance counter collection is configured, execute:

```kql
Perf
| take 10
```

Identify available performance counters:

```kql
Perf
| distinct ObjectName, CounterName
```

Analyze average CPU utilization:

```kql
Perf
| where CounterName == "% Processor Time"
| summarize AverageCPU = avg(CounterValue)
    by bin(TimeGenerated, 5m), Computer
| render timechart
```

> [!NOTE]
> Initial agent configuration and log ingestion may take several
> minutes. Verify the agent extension, DCR association, network
> connectivity, and selected log categories if no results appear.

### Step 12: Clean Up Resources

After completing the lab, delete the test resources if they are no longer required to avoid unnecessary Azure charges.

---

## Key Takeaways

- AMA collects guest operating system monitoring data.
- DCR defines data sources, transformations, and destinations.
- DCR associations connect collection rules to monitored machines.
- Log Analytics Workspace stores collected monitoring data.
- KQL is used to query and analyze monitoring data.
- AMA collects guest OS data, while Diagnostic Settings route Azure platform monitoring data.

---

## References

- [Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-overview)
- [Data Collection Rules](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-rule-overview)
- [Collect Syslog Data](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-syslog)
