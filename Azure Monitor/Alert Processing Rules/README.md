# Alert Processing Rules

## What are Alert Processing Rules?

Azure Monitor Alert Processing Rules control how fired alerts are handled without modifying the underlying alert rules.

They allow administrators to suppress Action Groups or apply additional Action Groups based on configured scopes, filters, and schedules.

```mermaid
flowchart TD
    A[Azure Resource] --> B[Alert Rule]
    B --> C[Alert Fired]
    C --> D[Alert Processing Rule]
    D --> E[Suppress Action Groups]
    D --> F[Apply Additional Action Groups]
    E --> G[No Notification]
    F --> H[Notifications or Automation]
```

---

## Benefits of Alert Processing Rules

- Suppress notifications during planned maintenance.
- Reduce unnecessary alert notifications.
- Apply additional Action Groups to matching alerts.
- Centrally manage notification behavior.
- Configure scheduled notification suppression.

---

## Types of Alert Processing Rules

### 1. Suppress Notifications

Suppresses Action Groups associated with matching alerts.

The alert is still generated and visible in Azure Monitor, but the associated notifications and automated actions are suppressed.

```mermaid
flowchart LR
    A[Alert Fired] --> B[Alert Processing Rule]
    B --> C[Suppress Action Groups]
    C --> D[No Notification]
```

**Use Cases:**

- Planned maintenance
- Scheduled deployments
- Infrastructure upgrades
- Expected service interruptions

### 2. Apply Action Groups

Adds additional Action Groups to matching alerts without modifying the original alert rule.

```mermaid
flowchart LR
    A[Alert Fired] --> B[Alert Processing Rule]
    B --> C[Additional Action Group]
    C --> D[Operations Team]
```

**Use Cases:**

- Notify additional support teams.
- Centralize notification configurations.
- Route critical alerts to incident response teams.

---

## Alert Processing Rule Components

| Component | Description |
|---|---|
| Scope | Defines the subscriptions, resource groups, or resources affected |
| Filters | Defines which alerts should be processed |
| Rule Settings | Suppresses or applies Action Groups |
| Scheduling | Defines when the rule should be active |
| Details | Defines the rule name, description, and resource group |

---

## Alert Processing Rule Filters

Filters determine which alerts are affected by the processing rule.

| Filter | Description |
|---|---|
| Severity | Filters alerts based on severity levels |
| Alert Rule Name | Targets specific alert rules |
| Resource | Targets specific Azure resources |
| Resource Type | Targets a particular resource type |
| Monitor Service | Filters alerts based on the monitoring service |
| Alert Context | Filters based on alert context information |

---

## Scheduling

Alert Processing Rules can be configured to run continuously or during specific time periods.

| Schedule Type | Description |
|---|---|
| Always | Rule remains continuously active |
| One-time | Rule applies during a specific maintenance window |
| Recurring | Rule applies daily, weekly, or monthly |

---

## Planned Maintenance Example

Consider a production VM with a CPU alert configured.

| Configuration | Value |
|---|---|
| Resource | Production VM |
| Alert Condition | CPU > 80% |
| Action Group | Administrator Email |
| Maintenance Window | 10:00 PM - 11:00 PM |
| Processing Rule | Suppress Notifications |

```mermaid
flowchart TD
    A[CPU Alert Fired] --> B{Maintenance Window?}
    B -->|Yes| C[Suppress Action Groups]
    B -->|No| D[Execute Action Group]
    D --> E[Email Notification]
```

During the maintenance window, alerts continue to be generated, but their associated notifications are suppressed.

---

## Alert Rule vs Alert Processing Rule vs Action Group

| Component | Responsibility | Example |
|---|---|---|
| Alert Rule | Detects monitoring conditions | CPU > 80% |
| Alert Processing Rule | Controls Action Group execution | Suppress during maintenance |
| Action Group | Performs notifications or actions | Send email |

```text
Alert Rule
    └── Detects the condition

Alert Processing Rule
    └── Controls notification behavior

Action Group
    └── Executes notifications or automated actions
```

> [!IMPORTANT]
> Alert Processing Rules do not disable alert rules or prevent
> alerts from being generated. They control Action Group execution.
> Suppression takes priority over rules that apply Action Groups.

---

## Practical Implementation

No separate lab is required for this topic.

Alert Processing Rules can be understood as an extension of
**Section 15.6 — Azure Monitor Alerts and Action Groups**.

An existing alert rule and Action Group can be used to test
notification suppression during a scheduled maintenance window.

---

## Key Takeaways

- Alert Processing Rules operate on fired alerts.
- They can suppress or apply additional Action Groups.
- Scopes and filters determine which alerts are affected.
- Scheduling helps manage planned maintenance windows.
- Suppressed alerts remain visible in Azure Monitor.
- Alert Rules detect conditions, Alert Processing Rules control
  Action Group execution, and Action Groups perform actions.

---

## References

- [Azure Monitor Alert Processing Rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-processing-rules)
- [Azure Monitor Alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)
- [Azure Monitor Action Groups](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)
