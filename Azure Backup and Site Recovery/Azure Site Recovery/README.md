# 16.3 Azure Site Recovery

## What is Azure Site Recovery?

Azure Site Recovery (ASR) is a disaster recovery service that helps maintain business continuity by replicating workloads to a secondary location.

If the primary infrastructure becomes unavailable, workloads can fail over to the recovery location.

```mermaid
flowchart LR
    A[Primary Region] --> B[Azure Site Recovery]
    B -->|Continuous Replication| C[Secondary Region]
    C --> D[Failover]
    D --> E[Recovered Virtual Machine]
```

---

## Why Use Azure Site Recovery?

- Protect applications against regional failures.
- Maintain business continuity.
- Reduce application downtime.
- Replicate workloads to a secondary location.
- Automate disaster recovery operations.
- Test disaster recovery without affecting production.

---

## Supported Workloads

| Source | Recovery Destination |
|---|---|
| Azure Virtual Machines | Another Azure region |
| On-premises VMware VMs | Azure |
| On-premises Hyper-V VMs | Azure |
| Supported physical servers | Azure |

Azure Site Recovery uses a **Recovery Services vault** to manage replication and disaster recovery operations.

---

## Azure Site Recovery Architecture

```mermaid
flowchart TD
    A[Primary Region] --> B[Source VM]
    B --> C[Cache Storage Account]
    C -->|Replication| D[Target Region]
    D --> E[Replica Managed Disks]
    F[Recovery Services Vault] -. Manages .-> B
    F -. Manages .-> E
    E -->|Failover| G[Recovery VM]
    G --> H[Target Virtual Network]
```

### Architecture Components

| Component | Purpose |
|---|---|
| Source VM | Virtual machine being protected |
| Recovery Services Vault | Manages replication and recovery |
| Cache Storage Account | Temporarily stores replication data |
| Replica Managed Disks | Stores replicated VM disk data |
| Target Region | Disaster recovery location |
| Target Virtual Network | Provides networking for recovered VMs |
| Replication Policy | Defines recovery point settings |
| Mobility Service | Captures and replicates disk changes |

---

## Replication

Replication continuously transfers disk changes from the source workload to the recovery location.

### Initial Replication

Copies the existing protected disk data to the target region.

### Continuous Replication

Replicates subsequent disk changes after initial replication is completed.

```mermaid
flowchart LR
    A[Source VM] -->|Initial Replication| B[Replica Disks]
    A -->|Continuous Disk Changes| B
    B --> C[Recovery Points]
```

> [!NOTE]
> Azure Site Recovery replicates VM disk data. The recovery VM
> is created during failover rather than continuously running
> another VM in the target region.

---

## Replication Policy

A replication policy defines how recovery points are created and retained.

| Configuration | Description |
|---|---|
| Recovery Point Retention | How long recovery points are retained |
| Application-consistent Snapshot Frequency | How frequently application-consistent recovery points are created |

### Recovery Point Types

| Recovery Point | Description |
|---|---|
| Crash-consistent | Captures disk state without application coordination |
| Application-consistent | Captures application data in a consistent state |

---

## RPO and RTO

| Concept | Description |
|---|---|
| Recovery Point Objective (RPO) | Maximum acceptable amount of data loss |
| Recovery Time Objective (RTO) | Maximum acceptable recovery time |

Example:

```text
RPO: 5 minutes
Maximum acceptable data loss: 5 minutes

RTO: 30 minutes
Target application recovery time: 30 minutes
```

Azure Site Recovery helps reduce RPO and RTO through continuous replication and automated recovery.

Actual recovery performance depends on workload size, replication health, and recovery configuration.

---

## Failover

Failover is the process of recovering workloads in the secondary location when the primary location becomes unavailable.

```mermaid
flowchart LR
    A[Primary Region Failure] --> B[Azure Site Recovery]
    B --> C[Select Recovery Point]
    C --> D[Create Recovery VM]
    D --> E[Secondary Region]
    E --> F[Application Recovery]
```

### Failover Operations

| Operation | Description |
|---|---|
| Test Failover | Tests disaster recovery without interrupting production |
| Planned Failover | Performs a controlled migration for supported replication scenarios |
| Failover | Recovers workloads in the target location |
| Commit | Finalizes the selected recovery point |
| Re-protect | Enables replication in the reverse direction |
| Failback | Returns workloads to the original location |

---

## Test Failover

Test Failover validates disaster recovery readiness without affecting the running production VM or ongoing replication.

```mermaid
flowchart TD
    A[Production VM] -->|Replication Continues| B[Replica Disks]
    B --> C[Test Failover]
    C --> D[Test VM]
    D --> E[Isolated Test Network]
    E --> F[Validate Application]
    F --> G[Cleanup Test Failover]
```

Test Failover helps verify:

- Virtual machine recovery
- Operating system availability
- Application functionality
- Network connectivity
- Disaster recovery readiness

An isolated virtual network is recommended to avoid conflicts with production resources.

---

## Failback

Failback returns workloads to their original location after the primary infrastructure becomes available again.

```mermaid
flowchart TD
    A[Primary Region Failure] --> B[Failover to Secondary Region]
    B --> C[Commit Failover]
    C --> D[Primary Region Restored]
    D --> E[Re-protect VM]
    E --> F[Reverse Replication]
    F --> G[Failback to Primary Region]
    G --> H[Commit and Re-protect]
```

---

## Recovery Plans

Recovery Plans automate and coordinate the recovery of multiple virtual machines in a specific order.

Example: Three-tier application recovery.

```mermaid
flowchart TD
    A[Recovery Plan] --> B[Group 1 - Database Servers]
    B --> C[Group 2 - Application Servers]
    C --> D[Group 3 - Web Servers]
    D --> E[Application Available]
```

Recovery Plans support:

- Grouping virtual machines
- Sequential recovery of VM groups
- Automated recovery workflows
- Manual recovery actions
- Azure Automation integration

---

## Azure Backup vs Azure Site Recovery

| Feature | Azure Backup | Azure Site Recovery |
|---|---|---|
| Purpose | Data protection | Disaster recovery |
| Operation | Scheduled or on-demand backup | Continuous replication |
| Recovery | Restore from recovery points | Failover to recovery location |
| Primary Use | Data deletion or corruption | Infrastructure or regional failure |
| Recovery Speed | Depends on restore operation | Designed to minimize downtime |
| Vault | Recovery Services vault or Backup vault | Recovery Services vault |

```mermaid
flowchart TD
    A[Azure Data Protection] --> B[Azure Backup]
    A --> C[Azure Site Recovery]
    B --> D[Backup and Restore]
    C --> E[Replication and Failover]
    D --> F[Data Recovery]
    E --> G[Business Continuity]
```

Azure Backup and Azure Site Recovery complement each other.

Replication alone is not a replacement for backup because corrupted or deleted data can also be replicated.

---

## Practical Lab

### Objective

Configure Azure Site Recovery for an Azure Virtual Machine,
replicate it to another Azure region, and perform a test failover.

### Lab Architecture

```mermaid
flowchart LR
    subgraph Primary Region - East US
        A[Ubuntu VM]
        B[Cache Storage Account]
        A --> B
    end

    subgraph Secondary Region - West US 2
        C[Replica Managed Disks]
        D[Test Recovery VM]
        E[Isolated Test VNet]
        C --> D
        D --> E
    end

    B -->|Replication| C
    F[Recovery Services Vault] -. Manages .-> C
```

---

### Step 1: Create a Virtual Machine

Create an Azure Virtual Machine.

| Configuration | Value |
|---|---|
| Resource Group | rg-asr-source |
| VM Name | asr-demo-vm |
| Region | East US |
| Operating System | Ubuntu |
| VM Size | Supported small VM size |
| Virtual Network | vnet-source |

Connect to the VM using SSH.

Install Nginx:

```bash
sudo apt update
sudo apt install nginx -y
```

Create a sample web page:

```bash
echo "Azure Site Recovery Demo" | sudo tee /var/www/html/index.html
```

Verify the application:

```bash
curl http://localhost
```

Expected output:

```text
Azure Site Recovery Demo
```

---

### Step 2: Create a Recovery Services Vault

Navigate to:

```text
Azure Portal
    └── Recovery Services vaults
          └── Create
```

Configure:

| Configuration | Value |
|---|---|
| Resource Group | rg-asr-target |
| Vault Name | rsv-asr-demo |
| Region | West US 2 |

Select **Review + create** and **Create**.

> [!NOTE]
> For Azure-to-Azure disaster recovery, the Recovery Services
> vault must be in a different region from the source VM.

---

### Step 3: Enable Replication

Navigate to:

```text
Virtual Machine
    └── Operations
          └── Disaster recovery
```

Configure:

| Configuration | Value |
|---|---|
| Source Region | East US |
| Target Region | West US 2 |
| Recovery Services Vault | rsv-asr-demo |
| Target Resource Group | rg-asr-target |
| Target Virtual Network | vnet-target |
| Cache Storage Account | Automatically created or selected |
| Replication Policy | Default policy |

Review the configuration and select **Enable replication**.

Azure Site Recovery will configure the required replication
components and begin initial replication.

---

### Step 4: Monitor Replication

Navigate to:

```text
Recovery Services Vault
    └── Replicated items
          └── asr-demo-vm
```

Verify:

- Replication health
- Replication status
- Recovery points
- Recovery Point Objective (RPO)
- Source and target configuration

Wait until replication is healthy and recovery points are available.

> [!NOTE]
> Initial replication may take considerable time depending on
> disk size, used storage, and replication throughput.

---

### Step 5: Create a Test Virtual Network

Create an isolated virtual network in the target region.

| Configuration | Value |
|---|---|
| Name | vnet-asr-test |
| Region | West US 2 |
| Address Space | 10.20.0.0/16 |
| Subnet | 10.20.1.0/24 |

The isolated network prevents the test recovery VM from
interfering with production resources.

---

### Step 6: Perform Test Failover

Navigate to:

```text
Recovery Services Vault
    └── Replicated items
          └── asr-demo-vm
                └── Test failover
```

Configure:

| Configuration | Value |
|---|---|
| Recovery Point | Latest processed |
| Virtual Network | vnet-asr-test |

Select **OK** to initiate the test failover.

Azure Site Recovery creates a test virtual machine using
the selected recovery point.

The original source VM continues running.

---

### Step 7: Verify the Recovery VM

Navigate to:

```text
Azure Portal
    └── Virtual Machines
          └── Test Recovery VM
```

Verify:

- VM provisioning status
- Operating system availability
- Disk configuration
- Network configuration

Connect to the recovery VM using an approved connectivity
method such as Azure Bastion or a temporary public IP with
restricted SSH access.

Verify Nginx:

```bash
systemctl status nginx
```

Verify the recovered application:

```bash
curl http://localhost
```

Expected output:

```text
Azure Site Recovery Demo
```

This confirms that the application and its disk data were
successfully recovered in the secondary region.

---

### Step 8: Cleanup Test Failover

Navigate to:

```text
Recovery Services Vault
    └── Replicated items
          └── asr-demo-vm
                └── Cleanup test failover
```

Confirm that the test is completed and clean up the test
recovery resources.

The original VM and ongoing replication remain unaffected.

---

### Step 9: Explore Actual Failover

Navigate to:

```text
Recovery Services Vault
    └── Replicated items
          └── asr-demo-vm
                └── Failover
```

The general recovery process is:

```text
Failover
    ↓
Validate Recovery VM
    ↓
Commit
    ↓
Re-protect
    ↓
Reverse Replication
    ↓
Failback
    ↓
Commit and Re-protect
```

Actual failover is optional for this lab.

> [!IMPORTANT]
> Unlike Test Failover, an actual failover can affect workload
> availability and production operations. Perform it only in
> a dedicated test environment with a recovery plan.

---

### Step 10: Monitor Site Recovery

Navigate to:

```text
Recovery Services Vault
    ├── Replicated items
    ├── Site Recovery jobs
    ├── Recovery plans
    └── Monitoring
```

Monitor:

- Replication health
- Replication failures
- Recovery points
- RPO
- Failover jobs
- Test failover status
- Recovery readiness

---

### Step 11: Clean Up Resources

After completing the lab:

1. Complete test failover cleanup.
2. Disable replication for the protected VM.
3. Delete unnecessary replica disks.
4. Delete unnecessary cache storage accounts.
5. Delete test virtual machines and virtual networks.
6. Delete the Recovery Services vault if no longer required.
7. Delete the source VM if no longer required.

> [!WARNING]
> Azure Site Recovery can incur charges for protected instances,
> replica storage, transactions, network data transfer, and
> recovery virtual machines. A Site Recovery trial does not
> necessarily cover these associated infrastructure costs.

---

## Key Takeaways

- Azure Site Recovery provides disaster recovery and business continuity.
- ASR continuously replicates workloads to a recovery location.
- Recovery Services vault manages replication and recovery operations.
- Replication policies define recovery point settings.
- RPO defines acceptable data loss.
- RTO defines acceptable recovery time.
- Test Failover validates disaster recovery without affecting production.
- Failover recovers workloads in the secondary location.
- Re-protect enables reverse replication.
- Failback returns workloads to the original location.
- Recovery Plans automate multi-VM recovery.
- Azure Backup protects data, while Azure Site Recovery protects workload availability.

---

## References

- [Azure Site Recovery Overview](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview)
- [Azure-to-Azure Site Recovery Architecture](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-architecture)
- [Azure VM Disaster Recovery](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-enable-replication)
- [Test Failover](https://learn.microsoft.com/en-us/azure/site-recovery/azure-to-azure-tutorial-dr-drill)
- [Recovery Plans](https://learn.microsoft.com/en-us/azure/site-recovery/recovery-plan-overview)
- [Azure Site Recovery Pricing](https://azure.microsoft.com/en-us/pricing/details/site-recovery/)
