# Azure Monitor Insights

## What are Azure Monitor Insights?

Azure Monitor Insights provide specialized monitoring dashboards and visualizations for supported Azure resources.

Insights help administrators analyze resource performance, health, utilization, and operational issues without manually querying individual metrics and logs.

```mermaid
flowchart TD
    A[Azure Resources] --> B[Azure Monitor]
    B --> C[Azure Monitor Insights]
    C --> D[VM Insights]
    C --> E[Storage Insights]
    C --> F[Network Insights]
    C --> G[Container Insights]
    C --> H[Application Insights]
```

---

## Types of Azure Monitor Insights

| Insights | Purpose |
|---|---|
| VM Insights | Monitors virtual machine performance |
| Storage Insights | Monitors storage performance and utilization |
| Network Insights | Monitors network health and performance |
| Container Insights | Monitors Kubernetes workloads and infrastructure |
| Application Insights | Monitors application performance and availability |

---

## VM Insights

VM Insights provides centralized performance monitoring for Azure Virtual Machines, Virtual Machine Scale Sets, and supported Azure Arc-enabled servers.

### Monitoring Capabilities

- CPU utilization
- Available memory
- Disk utilization and performance
- Network traffic
- Virtual machine availability

```mermaid
flowchart LR
    A[Virtual Machine] --> B[Azure Monitor Agent]
    C[Data Collection Rule] -. Configures .-> B
    B --> D[Log Analytics Workspace]
    D --> E[VM Insights]
```

> [!NOTE]
> Process and dependency mapping requires additional monitoring
> components. It is not enabled by default through AMA alone.

---

## Storage Insights

Storage Insights provides centralized monitoring for Azure Storage accounts.

### Monitoring Capabilities

- Storage capacity
- Transactions
- Availability
- Request latency
- Ingress and egress
- Successful and failed requests

Storage Insights primarily uses Azure Monitor platform metrics.

---

## Network Insights

Network Insights provides centralized monitoring and visualization for supported Azure networking resources.

### Supported Resources

- Virtual Networks
- Network Interfaces
- VPN Gateways
- Application Gateways
- Load Balancers
- ExpressRoute

### Monitoring Capabilities

- Network health
- Connectivity
- Network performance
- Resource topology
- Traffic utilization

---

## Insights vs Metrics vs Logs

| Feature | Metrics | Logs | Insights |
|---|---|---|---|
| Data | Numerical measurements | Detailed records | Resource-focused visualizations |
| Interface | Metrics Explorer | Log Analytics | Insights dashboards |
| Analysis | Metric aggregation | KQL queries | Pre-built monitoring views |
| Example | CPU utilization | System errors | VM performance dashboard |

---

## Practical Lab

### Objective

Enable VM Insights and monitor the performance of an Ubuntu Virtual Machine.

### Lab Architecture

```mermaid
flowchart LR
    A[Ubuntu VM] --> B[Azure Monitor Agent]
    C[Data Collection Rule] -. Configures .-> B
    B --> D[Log Analytics Workspace]
    D --> E[VM Insights Dashboard]
```

### Step 1: Select a Virtual Machine

Use the existing virtual machine and Log Analytics workspace created in **Section 15.5 — Azure Monitor Agent and Data Collection Rules**.

| Configuration | Value |
|---|---|
| Virtual Machine | ama-demo-vm |
| Operating System | Ubuntu |
| Log Analytics Workspace | law-ama-demo |

### Step 2: Enable VM Insights

Navigate to:

```text
Azure Portal
    └── Virtual Machines
          └── ama-demo-vm
                └── Monitoring
                      └── Insights
```

1. Select **Enable** if VM Insights is not configured.
2. Select or create a compatible Data Collection Rule.
3. Select the Log Analytics workspace.
4. Complete the configuration.

> [!NOTE]
> An existing Syslog DCR does not automatically enable VM Insights
> performance collection. A compatible VM Insights DCR is required.

### Step 3: Verify Monitoring Components

Verify the following components:

- Azure Monitor Agent extension
- VM Insights Data Collection Rule
- DCR association
- Log Analytics Workspace

### Step 4: Generate CPU Load

Connect to the Ubuntu VM using SSH.

Install the stress utility:

```bash
sudo apt update
sudo apt install stress -y
```

Check the number of available CPUs:

```bash
nproc
```

Generate CPU load for five minutes:

```bash
stress --cpu $(nproc) --timeout 300s
```

Monitor CPU utilization locally:

```bash
top
```

### Step 5: View VM Insights

Navigate to:

```text
Virtual Machine
    └── Monitoring
          └── Insights
                └── Performance
```

Review the following performance charts:

- CPU utilization
- Available memory
- Disk performance
- Network traffic

The CPU utilization should increase during the stress test.

### Step 6: Query VM Insights Data

Open the Log Analytics workspace and execute:

```kql
InsightsMetrics
| take 10
```

Identify available monitoring metrics:

```kql
InsightsMetrics
| distinct Namespace, Name
```

Analyze CPU utilization:

```kql
InsightsMetrics
| where Namespace == "Processor"
| where Name == "UtilizationPercentage"
| summarize AverageCPU = avg(Val)
    by bin(TimeGenerated, 1m), Computer
| render timechart
```

Analyze available memory:

```kql
InsightsMetrics
| where Namespace == "Memory"
| where Name == "AvailableMB"
| project TimeGenerated, Computer, Val
| sort by TimeGenerated desc
```

> [!NOTE]
> Initial configuration and data ingestion may take several minutes.
> VM Insights data is stored in the InsightsMetrics table, while
> standard performance counter collection commonly uses the Perf table.

### Step 7: Clean Up Resources

Delete unnecessary test resources after completing the lab to avoid additional Azure charges.

---

## Key Takeaways

- Azure Monitor Insights provides resource-specific monitoring dashboards.
- VM Insights monitors virtual machine performance.
- Storage Insights monitors storage capacity and transactions.
- Network Insights monitors network health and connectivity.
- Insights combines monitoring data with pre-built visualizations.
- VM Insights uses AMA, DCR, and Log Analytics for guest performance monitoring.
- KQL provides additional troubleshooting and analysis capabilities.

---

## References

- [Azure Monitor Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/overview)
- [VM Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/vminsights-overview)
- [Storage Insights](https://learn.microsoft.com/en-us/azure/storage/common/storage-insights-overview)
- [Network Insights](https://learn.microsoft.com/en-us/azure/network-watcher/network-insights-overview)
