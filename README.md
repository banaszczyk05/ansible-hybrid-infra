# ansible-hybrid-infra

Infrastructure as Code (IaC) lab automating Linux (AdGuard Home, LVM, backups) and Windows Server 2025 (Storage Spaces, SMB, packages) using Ansible and Semaphore UI.

## Host Environment

* **Host OS:** Ubuntu 24.04.5 LTS (`x86_64`)
* **CPU:** 12th Gen Intel Core i7-12650H (16 threads, Intel VT-x enabled)
* **RAM:** 16 GB (15 GiB usable)
* **Storage:** 512 GB NVMe SSD (Micron 3400)
* **Hypervisor:** VMware Workstation *(thin-provisioned virtual disks, shared NAT network)*
* **Development Tools:** Visual Studio Code, Git

## Lab Topology & Virtual Machines

| VM Name | Role | Operating System | Allocated Resources | Extra Storage |
| :--- | :--- | :--- | :--- | :--- |
| `Ansible_{surname}` | Control node (Ansible + Semaphore UI) | Debian 13 / Ubuntu Server | 2 vCPU, 1.5 GB RAM, 20 GB | — |
| `AGH_{surname}` | DNS / Ad-blocking server | Debian 13 / Ubuntu Server | 2 vCPU, 1 GB RAM, 15 GB | 2× 20 GB (LVM RAID1) |
| `WINSRV_{surname}` | File & storage server | Windows Server 2025 (Desktop Experience) | 2 vCPU, 3.5 GB RAM, 40 GB | 2× 20 GB SSD + 2× 20 GB HDD |
| `Win11_{surname}` | Verification client | Windows 11 | 2 vCPU, 4 GB RAM, 45 GB | — |
| `Linux_Test` | Update & backup restore testing | Debian 13 / Ubuntu Server (Linked Clone) | 1 vCPU, 1 GB RAM | — |

## Software Stack

* **Automation & Orchestration:** Ansible (latest stable), Semaphore UI (scheduling & failure notifications)
* **Transport & Remote Access:** OpenSSH (key-based / SSH authentication for both Linux and Windows Server targets)
* **Linux Target Stack (`AGH`):** AdGuard Home, LVM (`adg_vg` / `adg_lv`, RAID1, `ext4` mounted at `/adguardhome`), host firewall (`ufw` / `nftables`), `apt`
* **Windows Target Stack (`WINSRV`):** Storage Spaces with Storage Tiers (SSD/HDD mirrored virtual disk formatted as ReFS `F:`), SMB file sharing, Windows Registry policy, package management via `winget` / `Chocolatey` (7-Zip, `dig`, Firefox)
* **Networking:** Shared VMware NAT subnet (`vmnet8`) providing Internet access and static inter-VM connectivity