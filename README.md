# Hi there 👋 — SysAdmin, Virtualization & Backup Automation Tools

I build lightweight Windows & Linux helper utilities, PowerShell (`.ps1`) and Bash (`.sh`) automation scripts for system administrators working with virtualization migrations, backup, disaster recovery, and archive workflows.

## 🛠️ Open-Source Helper Utilities

| Tool | Target Software | Primary Purpose | Download |
| :--- | :--- | :--- | :--- |
| **[VMware-to-Proxmox-Migration-Helper](https://github.com/nyomisellers/VMware-to-Proxmox-Migration-Helper)** | VMware ESXi & Proxmox VE | Pre-migration Windows prep, VMware Tools cleanup, VirtIO network restore & `qm importdisk` helpers | [![Release](https://shields.io)](https://github.com/nyomisellers/VMware-to-Proxmox-Migration-Helper/releases) |
| **[Veeam-Backup-Helper](https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication)** | Veeam Agent & B&R | Pre-job checks, service diagnostics, and Windows backup automation | [![Release](https://shields.io)](https://github.com/nyomisellers/Veeam-Agent-Veeam-Backup-Replication/releases) |
| **[StarWind-V2V-Helper](https://github.com/nyomisellers/StarWind-V2V-Converter)** | StarWind V2V Converter | Batch VM disk conversions (`VMDK`, `VHDX`, `QCOW2`) & P2V prep | [![Release](https://shields.io)](https://github.com/nyomisellers/StarWind-V2V-Converter/releases) |
| **[VMware-Converter-Helper](https://github.com/nyomisellers/VMware-vCenter-Converter)** | VMware vCenter Converter | Pre-migration OS readiness, VSS checks, and post-P2V cleanup | [![Release](https://shields.io)](https://github.com/nyomisellers/VMware-vCenter-Converter/releases) |
| **[Clonezilla-Rescuezilla-Helper](https://github.com/nyomisellers/Clonezilla-Rescuezilla)** | Clonezilla & Rescuezilla | Disk imaging prep, partition checks, and Windows deployment helpers | [![Release](https://shields.io)](https://github.com/nyomisellers/Clonezilla-Rescuezilla/releases) |
| **[BackupChain-Helper](https://github.com/nyomisellers/BackupChain-Tools)** | BackupChain | Hyper-V/Windows Server pre-backup verification and log reporting | [![Release](https://shields.io)](https://github.com/nyomisellers/BackupChain-Tools/releases) |
| **[WinRAR-Archive-Fix-Helper](https://github.com/nyomisellers/WinRAR-Archive-Fix-Helper-v2.0.1)** | WinRAR | Extraction hang fixes, `Rar$*` temp folder cleanup, and `MAX_PATH` handling | [![Release](https://shields.io)](https://github.com/nyomisellers/WinRAR-Archive-Fix-Helper-v2.0.1/releases) |

## ⚙️ Tech Stack & Focus
* **OS & Platforms:** Windows 10/11, Windows Server (2016–2022), Linux, Proxmox VE, VMware ESXi, Hyper-V
* **Scripting & Packaging:** PowerShell (`.ps1`), Bash (`.sh`), Windows Installer (`.msi`)

## 🔒 Security & Transparency
* **100% Open Source (MIT License):** Every repository includes plain, readable source scripts so administrators can audit every line before execution.
* **Verified Releases:** Packaged `.msi` and `.exe` builds include SHA-256 checksums in the Releases section.

> 💡 **Note:** All utilities in this collection are independent community tools created to automate repetitive administrative tasks and streamline infrastructure workflows.
