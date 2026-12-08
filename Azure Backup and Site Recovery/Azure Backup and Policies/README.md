# Azure Backup and Policies

## What is Azure Backup?

Azure Backup is a managed Azure service used to protect and recover data from accidental deletion, corruption, ransomware, and infrastructure failures.

It eliminates the need to maintain a separate backup infrastructure.

```mermaid
flowchart LR
    A[Azure Resources] --> B[Azure Backup]
    B --> C[Backup Vault Storage]
    C --> D[Recovery Points]
    D --> E[Restore Data]
```

---

## Benefits of Azure Backup

- Automated and on-demand backups
- Centralized backup management
- Flexible backup schedules and retention
- Secure and encrypted backup storage
- Protection against accidental deletion
- Long-term data retention
- Recovery of protected workloads

---

## Supported Workloads

Azure Backup supports various Azure and on-premises workloads.

| Workload | Vault Type |
|---|---|
| Azure Virtual Machines | Recovery Services vault |
| Azure Files | Recovery Services vault |
| SQL Server in Azure VM | Recovery Services vault |
| SAP HANA in Azure VM | Recovery Services vault |
| On-premises Windows Server | Recovery Services vault |
| Azure Blob Storage | Backup vault |
| Azure Managed Disks | Backup vault |
| Azure Database for PostgreSQL | Backup vault |
| Azure Kubernetes Service (AKS) | Backup vault |

---

## Azure Backup Architecture

```mermaid
flowchart TD
    A[Azure Backup] --> B[Recovery Services Vault]
    A --> C[Backup Vault]
    B --> D[Azure VMs]
    B --> E[Azure Files]
    B --> F[SQL and SAP HANA]
    B --> G[On-premises Servers]
    C --> H[Azure Blobs]
    C --> I[Managed Disks]
    C --> J[PostgreSQL]
    C --> K[AKS]
```

Azure Backup uses policies to manage backup schedules and retention. Depending on the workload, it uses snapshots, agents, or backup extensions to protect data.

---

## Recovery Services Vault

A Recovery Services vault manages backups, recovery points, backup policies, and disaster recovery operations for supported workloads.

### Features

- Azure VM backup
- Azure Files backup
- On-premises backup
- Backup policies
- Recovery point management
- Azure Site Recovery integration
- Backup monitoring and alerts

---

## Backup Vault

A Backup vault manages data protection for supported Azure workloads such as managed disks, Blob Storage, PostgreSQL, and AKS.

### Recovery Services Vault vs Backup Vault

| Feature | Recovery Services Vault | Backup Vault |
|---|---|---|
| Azure VM Backup | Supported | Not supported |
| Azure Files Backup | Supported | Not supported |
| Azure Blob Backup | Not supported | Supported |
| Managed Disk Backup | Not directly supported | Supported |
| PostgreSQL Backup | Not supported | Supported |
| On-premises Backup | Supported | Not supported |
| Azure Site Recovery | Supported | Not supported |

> [!NOTE]
> The appropriate vault depends on the workload being protected.
> Some workloads use operational backups stored at the source
> rather than transferring backup data into vault storage.

---

## Backup Storage Redundancy

Azure Backup provides different storage redundancy options for supported vaulted backups.

| Redundancy | Description |
|---|---|
| LRS | Replicates backup data within a single data center |
| ZRS | Replicates backup data across availability zones |
| GRS | Replicates backup data to a secondary region |

```mermaid
flowchart TD
    A[Backup Storage] --> B[LRS]
    A --> C[ZRS]
    A --> D[GRS]
    B --> E[Single Data Center]
    C --> F[Multiple Availability Zones]
    D --> G[Primary and Secondary Regions]
```

Recovery Services vaults use GRS by default.

Redundancy options depend on workload and regional support.

---

## Backup Types

| Backup Type | Description |
|---|---|
| Full Backup | Creates a complete copy of the protected data |
| Incremental Backup | Captures changes since the previous backup |
| Differential Backup | Captures changes since the last full backup |
| Snapshot-based Backup | Captures the state of supported resources at a specific time |

Azure VM Backup generally uses an initial full backup followed by incremental backups.

---

## Backup Policies

A Backup Policy defines when backups should occur and how long recovery points should be retained.

```mermaid
flowchart TD
    A[Backup Policy] --> B[Backup Schedule]
    A --> C[Retention Period]
    A --> D[Recovery Points]
    A --> E[Instant Restore Settings]
```

### Backup Policy Components

| Component | Description |
|---|---|
| Backup Frequency | How often backups are performed |
| Backup Schedule | When backups are performed |
| Retention | How long recovery points are preserved |
| Time Zone | Time zone used for backup scheduling |
| Instant Restore | Retention of snapshots for faster VM recovery |

---

## Standard vs Enhanced Backup Policy

Azure VM Backup supports Standard and Enhanced backup policies.

| Feature | Standard Policy | Enhanced Policy |
|---|---|---|
| Backup Frequency | Daily or weekly | Multiple backups per day |
| Minimum Backup Interval | 24 hours for daily backups | 4 hours |
| Instant Restore Retention | Up to 5 days | Up to 30 days, subject to configuration |
| Use Case | General workloads | Workloads requiring frequent backups |

---

## Backup Schedule

A backup schedule defines when Azure Backup automatically performs backups.

Example:

| Configuration | Value |
|---|---|
| Frequency | Daily |
| Backup Time | 10:00 PM |
| Time Zone | IST |

```text
Monday      → Backup at 10 PM
Tuesday     → Backup at 10 PM
Wednesday   → Backup at 10 PM
Thursday    → Backup at 10 PM
Friday      → Backup at 10 PM
```

---

## Backup Retention

Retention defines how long backup recovery points are preserved.

Example retention policy:

| Retention Type | Duration |
|---|---|
| Daily | 30 days |
| Weekly | 12 weeks |
| Monthly | 12 months |
| Yearly | 5 years |

Recovery points are automatically expired according to the configured retention policy.

---

## Recovery Points

A Recovery Point represents the state of protected data at a specific time.

```text
Monday      → Recovery Point 1
Tuesday     → Recovery Point 2
Wednesday   → Recovery Point 3
Thursday    → Recovery Point 4
Friday      → Recovery Point 5
```

If data is accidentally deleted on Friday, an administrator can restore data using an available earlier recovery point.

### Recovery Point Consistency

| Type | Description |
|---|---|
| Application-consistent | Captures application data in a consistent state |
| File-system-consistent | Captures files in a consistent state |
| Crash-consistent | Captures disk state without application coordination |

---

## RPO and RTO

| Concept | Description |
|---|---|
| Recovery Point Objective (RPO) | Maximum acceptable amount of data loss |
| Recovery Time Objective (RTO) | Maximum acceptable time to recover a service |

Example:

```text
RPO: 4 Hours
Maximum acceptable data loss = 4 hours

RTO: 2 Hours
Target recovery time = 2 hours
```

Backup frequency influences the achievable RPO, while restore performance influences the RTO.

---

## Azure Backup Security

| Feature | Purpose |
|---|---|
| Soft Delete | Helps recover accidentally or maliciously deleted backups |
| Immutability | Protects recovery points against premature deletion |
| Azure RBAC | Controls backup and restore permissions |
| Encryption | Protects backup data |
| Multi-User Authorization | Adds authorization for supported critical operations |
| Cross Region Restore | Enables recovery in a secondary region for supported workloads |

---

## Practical Lab

### Objective

Create a Recovery Services vault and configure an Azure VM backup policy.

### Step 1: Create a Recovery Services Vault

Navigate to:

```text
Azure Portal
    └── Recovery Services vaults
          └── Create
```

Configure:

| Configuration | Value |
|---|---|
| Resource Group | rg-backup-demo |
| Vault Name | rsv-backup-demo |
| Region | Same region as VM |

Select **Review + create** and **Create**.

### Step 2: Configure Storage Redundancy

Navigate to:

```text
Recovery Services vault
    └── Properties
          └── Backup Configuration
```

Select:

```text
Locally Redundant Storage (LRS)
```

LRS is selected for this lab to reduce backup storage costs.

Configure redundancy before enabling backup protection.

### Step 3: Create a Backup Policy

Navigate to:

```text
Recovery Services vault
    └── Backup Policies
          └── Add
                └── Azure Virtual Machine
```

Configure:

| Configuration | Value |
|---|---|
| Policy Name | daily-vm-backup |
| Policy Type | Standard |
| Backup Frequency | Daily |
| Backup Time | 10:00 PM |
| Time Zone | IST |
| Daily Retention | 7 days |
| Instant Restore Retention | 2 days |

Select **Create**.

### Step 4: Verify the Backup Policy

Navigate to:

```text
Recovery Services vault
    └── Backup Policies
          └── daily-vm-backup
```

Verify the backup schedule, retention, and instant restore settings.

The policy will be associated with a virtual machine in
**Section 16.2 — Backup, Restore and Monitoring**.

> [!NOTE]
> Creating a vault and backup policy alone does not protect
> a virtual machine. Backup protection must be enabled for
> the workload.
>
> Backup storage and protected instances may incur charges.

---

## Key Takeaways

- Azure Backup provides centralized data protection and recovery.
- Recovery Services vaults and Backup vaults protect different workloads.
- LRS, ZRS, and GRS provide backup storage redundancy.
- Backup policies define backup schedules and retention.
- Recovery points represent protected data at specific times.
- Standard and Enhanced policies provide different backup frequencies.
- RPO defines acceptable data loss, while RTO defines acceptable recovery time.
- Soft delete, immutability, encryption, and RBAC help secure backups.

---

## References

- [Azure Backup Overview](https://learn.microsoft.com/en-us/azure/backup/backup-overview)
- [Azure Backup Architecture](https://learn.microsoft.com/en-us/azure/backup/backup-architecture)
- [Recovery Services Vault](https://learn.microsoft.com/en-us/azure/backup/backup-azure-recovery-services-vault-overview)
- [Backup Vault](https://learn.microsoft.com/en-us/azure/backup/backup-vault-overview)
- [Azure VM Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-vms)
- [Azure Backup Support Matrix](https://learn.microsoft.com/en-us/azure/backup/backup-support-matrix)
