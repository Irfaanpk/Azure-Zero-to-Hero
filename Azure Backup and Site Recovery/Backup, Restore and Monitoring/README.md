# Backup, Restore and Monitoring

## Azure Backup and Restore

Azure Backup protects workloads by creating recovery points that can be used to restore data after accidental deletion, corruption, or infrastructure failures.

```mermaid
flowchart LR
    A[Azure VM] --> B[Azure Backup]
    C[Backup Policy] -. Configures .-> B
    B --> D[Recovery Services Vault]
    D --> E[Recovery Points]
    E --> F[Restore Operation]
    F --> G[Recovered VM or Data]
```

---

## Backup Operations

Azure Backup supports two main backup operations.

| Backup Operation | Description |
|---|---|
| Scheduled Backup | Automatically performed according to the backup policy |
| On-demand Backup | Manually triggered whenever required |

On-demand backups are useful before:

- Operating system upgrades
- Application deployments
- Configuration changes
- Infrastructure maintenance

---

## Azure VM Backup Process

```mermaid
flowchart TD
    A[Azure Virtual Machine] --> B[Backup Triggered]
    B --> C[Snapshot Created]
    C --> D[Recovery Point]
    D --> E[Transfer Data to Vault]
    E --> F[Backup Completed]
```

Azure VM Backup generally performs an initial full backup followed by incremental backups.

---

## Azure VM Restore Options

Azure Backup provides multiple recovery options for protected virtual machines.

| Restore Option | Description |
|---|---|
| Create New VM | Creates a new VM from a recovery point |
| Restore Disks | Restores VM disks for manual recovery |
| Replace Existing | Replaces the disks of an existing VM |
| File Recovery | Recovers individual files and folders |
| Cross Region Restore | Restores supported workloads in a secondary region |
| Cross Subscription Restore | Restores supported workloads into another subscription |

Restore options depend on the VM configuration, vault settings, and workload support.

---

## Instant Restore vs Vault Restore

| Feature | Instant Restore | Vault Restore |
|---|---|---|
| Data Source | Snapshot tier | Vault tier |
| Recovery Speed | Generally faster | Generally slower |
| Retention | Short-term | Long-term |
| Purpose | Quick recovery | Long-term data protection |

```mermaid
flowchart TD
    A[Azure VM Backup] --> B[Snapshot Tier]
    A --> C[Vault Tier]
    B --> D[Fast Recovery]
    C --> E[Long-term Recovery]
```

---

## Backup Monitoring

Azure Backup provides centralized monitoring capabilities through Azure Business Continuity Center and individual vaults.

Administrators can monitor:

- Protected resources
- Backup health
- Backup jobs
- Restore jobs
- Failed backups
- Recovery points
- Backup alerts

---

## Backup Jobs

Backup Jobs provide information about backup and restore operations.

| Status | Description |
|---|---|
| In Progress | Operation is currently running |
| Completed | Operation completed successfully |
| Failed | Operation failed |
| Cancelled | Operation was cancelled |
| Completed with Warnings | Operation completed with reported issues |

```mermaid
flowchart LR
    A[Backup Operation] --> B[Backup Job]
    B --> C[Monitor Status]
    C --> D[Success]
    C --> E[Failure]
    E --> F[Troubleshoot]
```

---

## Backup Alerts

Azure Backup integrates with Azure Monitor to generate alerts for backup-related issues.

Common alert scenarios:

- Backup failure
- Restore failure
- Backup health issues
- Critical backup security operations

```mermaid
flowchart LR
    A[Backup Failure] --> B[Azure Monitor Alert]
    B --> C[Action Group]
    C --> D[Email Notification]
```

Action Groups and Alert Processing Rules can be used to manage supported backup alert notifications.

---

## Backup Reports

Backup Reports provide historical information about backup operations and protected workloads.

### Reporting Capabilities

- Backup success and failure trends
- Backup storage consumption
- Protected instances
- Backup policy information
- Backup job history

Backup Reports use diagnostic settings and Log Analytics for supported reporting scenarios.

```mermaid
flowchart LR
    A[Recovery Services Vault] --> B[Diagnostic Settings]
    B --> C[Log Analytics Workspace]
    C --> D[Backup Reports]
```

---

## Practical Lab

### Objective

Configure Azure VM Backup, create an on-demand recovery point, recover deleted files, and monitor backup operations.

### Lab Architecture

```mermaid
flowchart LR
    A[Ubuntu VM] --> B[Azure Backup]
    C[Backup Policy] -. Configures .-> B
    B --> D[Recovery Services Vault]
    D --> E[Recovery Point]
    E --> F[File Recovery]
    D --> G[Backup Jobs and Alerts]
```

### Step 1: Create or Select a Virtual Machine

Use the Recovery Services vault and backup policy created in
**Section 16.1 — Azure Backup and Policies**.

Create or select an Ubuntu virtual machine.

| Configuration | Value |
|---|---|
| Resource Group | rg-backup-demo |
| Virtual Machine | backup-demo-vm |
| Operating System | Ubuntu |
| Recovery Services Vault | rsv-backup-demo |
| Backup Policy | daily-vm-backup |

Ensure the VM and Recovery Services vault are in the same region.

---

### Step 2: Create Sample Data

Connect to the VM using SSH.

Create a directory:

```bash
sudo mkdir -p /backup-demo
```

Create sample files:

```bash
echo "Employee Data" | sudo tee /backup-demo/employees.txt
```

```bash
echo "Application Configuration" | sudo tee /backup-demo/config.txt
```

Verify the files:

```bash
ls -l /backup-demo
```

Expected output:

```text
employees.txt
config.txt
```

---

### Step 3: Enable Azure VM Backup

Navigate to:

```text
Azure Portal
    └── Virtual Machines
          └── backup-demo-vm
                └── Backup
```

Configure:

| Configuration | Value |
|---|---|
| Recovery Services Vault | rsv-backup-demo |
| Backup Policy | daily-vm-backup |

Select **Enable Backup**.

Azure will register the virtual machine for backup protection.

---

### Step 4: Trigger an On-demand Backup

Navigate to:

```text
Virtual Machine
    └── Backup
          └── Backup Now
```

Select the retention date and trigger the backup.

Monitor the backup operation under:

```text
Recovery Services Vault
    └── Backup Jobs
```

Wait until the backup job is completed.

> [!NOTE]
> The initial backup may take considerable time depending on
> disk size, used storage, and backup processing.

---

### Step 5: Verify Recovery Points

Navigate to:

```text
Recovery Services Vault
    └── Backup Items
          └── Azure Virtual Machine
                └── backup-demo-vm
```

Verify:

- Backup status
- Last successful backup
- Backup policy
- Available recovery points

Ensure a successful recovery point is available before deleting
the sample files.

---

### Step 6: Simulate Accidental Data Deletion

Connect to the test VM.

Delete the sample files:

```bash
sudo rm /backup-demo/employees.txt
sudo rm /backup-demo/config.txt
```

Verify:

```bash
ls -l /backup-demo
```

Expected output:

```text
total 0
```

---

### Step 7: Perform File Recovery

Navigate to:

```text
Virtual Machine
    └── Backup
          └── File Recovery
```

1. Select an available recovery point.
2. Download the generated recovery script.
3. Copy the script to a compatible Linux recovery machine.
4. Copy the recovery password provided by Azure.
5. Execute the downloaded script.

Example:

```bash
chmod +x recovery-script.sh
```

```bash
sudo ./recovery-script.sh
```

Replace `recovery-script.sh` with the actual downloaded filename.

Enter the recovery password when prompted.

The script mounts the recovery point disks on the machine.

> [!NOTE]
> File Recovery requires a supported Linux environment, required
> dependencies, and connectivity to Azure recovery endpoints.
> Some disk and LVM configurations require a separate recovery VM.

---

### Step 8: Restore Deleted Files

Identify the mounted recovery volumes:

```bash
lsblk
```

```bash
df -h
```

Locate the backed-up files:

```bash
sudo find / -name employees.txt 2>/dev/null
```

Copy the files from the recovery mount to the original directory.

Example:

```bash
sudo cp /<recovery-mount>/backup-demo/employees.txt /backup-demo/
```

```bash
sudo cp /<recovery-mount>/backup-demo/config.txt /backup-demo/
```

Replace `<recovery-mount>` with the actual recovery volume path.

Verify the restored files:

```bash
ls -l /backup-demo
```

```bash
cat /backup-demo/employees.txt
```

Expected output:

```text
Employee Data
```

After completing the recovery, select **Unmount Disks** in the
Azure Portal File Recovery page.

---

### Step 9: Explore Full VM Restore

Navigate to:

```text
Recovery Services Vault
    └── Backup Items
          └── Azure Virtual Machine
                └── backup-demo-vm
                      └── Restore VM
```

Select a recovery point and review the available restore options:

- Create new virtual machine
- Restore disks
- Replace existing disks

For this lab, exploring the restore configuration is sufficient.
Creating another VM is optional and may incur additional charges.

---

### Step 10: Monitor Backup Jobs

Navigate to:

```text
Recovery Services Vault
    └── Backup Jobs
```

Review:

- Backup operation
- Start time
- Duration
- Job status
- Error details
- Restore operations

For centralized monitoring, use:

```text
Azure Business Continuity Center
    ├── Protected Items
    ├── Jobs
    └── Alerts
```

---

### Step 11: Configure Backup Alerts

Navigate to:

```text
Azure Monitor
    └── Alerts
          └── Alert Processing Rules
```

Create an Alert Processing Rule to apply an existing Action Group
to matching Azure Backup alerts.

Example configuration:

| Configuration | Value |
|---|---|
| Scope | Recovery Services Vault |
| Filter | Azure Backup alerts |
| Rule Type | Apply Action Group |
| Action Group | Administrator Email |

The Action Group configuration is covered in
**Section 15.6 — Azure Monitor Alerts and Action Groups**.

---

### Step 12: Configure Backup Reports

Navigate to:

```text
Recovery Services Vault
    └── Diagnostic Settings
          └── Add Diagnostic Setting
```

Configure:

| Configuration | Value |
|---|---|
| Setting Name | backup-diagnostics |
| Log Categories | Supported backup reporting categories |
| Destination | Log Analytics Workspace |
| Workspace | law-ama-demo |

Save the diagnostic settings.

Open Backup Reports from the vault or Azure Business Continuity
Center and select the configured workspace.

Review:

- Backup jobs
- Backup success rate
- Backup storage consumption
- Protected workloads

Example KQL queries for resource-specific diagnostic tables:

```kql
AddonAzureBackupJobs
| take 10
```

```kql
AddonAzureBackupJobs
| summarize TotalJobs = count() by JobStatus
```

```kql
AddonAzureBackupJobs
| where JobStatus =~ "Failed"
| sort by TimeGenerated desc
```

> [!NOTE]
> Backup Reports are not real-time. Initial reporting data
> may take up to 24 hours to become available.
> Tables depend on the selected diagnostic categories and
> destination table configuration.

---

### Step 13: Clean Up Resources

To avoid unnecessary Azure charges:

1. Unmount any mounted recovery disks.
2. Stop backup protection for the test VM.
3. Delete backup data if it is no longer required.
4. Delete unnecessary restored disks or virtual machines.
5. Delete the test Recovery Services vault if no longer required.

> [!IMPORTANT]
> Soft delete, immutability, and other vault security settings
> may prevent immediate deletion of backup data.
> Stopping backup while retaining recovery points can continue
> to incur backup charges.

---

## Backup vs Restore

| Backup | Restore |
|---|---|
| Protects data | Recovers data |
| Creates recovery points | Uses existing recovery points |
| Scheduled or on-demand | Triggered when recovery is required |
| Preventive operation | Recovery operation |

---

## Key Takeaways

- Azure Backup supports scheduled and on-demand backups.
- Recovery points represent protected data at specific times.
- Azure VM Backup supports VM, disk, and individual file recovery.
- Instant Restore provides faster recovery using snapshots.
- Backup Jobs track backup and restore operations.
- Azure Monitor provides backup alerts and notifications.
- Backup Reports provide historical backup analytics.
- Azure Business Continuity Center provides centralized monitoring.
- Backup and restore operations should be tested regularly.

---

## References

- [Azure VM Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-introduction)
- [Restore Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms)
- [Recover Files from Azure VM Backup](https://learn.microsoft.com/en-us/azure/backup/backup-azure-restore-files-from-vm)
- [Azure Backup Reports](https://learn.microsoft.com/en-us/azure/backup/configure-reports)
- [Azure Backup Monitoring and Alerts](https://learn.microsoft.com/en-us/azure/backup/monitoring-and-alerts-overview)
