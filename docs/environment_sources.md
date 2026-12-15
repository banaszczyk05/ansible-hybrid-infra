# Źródła środowiska, obrazy ISO i oprogramowanie (`docs/environment_sources.md`)

Dokument zawiera zestawienie oficjalnych źródeł pobrania oprogramowania wirtualizacyjnego, obrazów ISO systemów operacyjnych oraz narzędzi wykorzystywanych podczas realizacji projektu.

---

## 1. Oprogramowanie wirtualizacyjne (Hypervisor)

* **VMware Workstation Pro** (host dla wszystkich czterech maszyn wirtualnych) – [Broadcom / VMware Desktop Hypervisor](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion)

---

## 2. Obrazy ISO systemów operacyjnych

* **Debian 13 (`trixie`, `amd64`)** – maszyny `Ansible_Banaszczyk` oraz `AGH_Banaszczyk`:
  * [Oficjalna strona pobierania Debian](https://www.debian.org/download)
  * [Archiwum obrazów ISO Debian (`cdimage.debian.org`)](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/)
* **Windows Server 2025 (Evaluation, 180 dni)** – maszyna `WINSRV_Banaszczyk`:
  * [Microsoft Evaluation Center – Windows Server 2025](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2025)
* **Windows 11 (`x64`)** – maszyna testowa `Win11_Banaszczyk`:
  * [Pobierz system Windows 11 – Microsoft](https://www.microsoft.com/pl-pl/software-download/windows11)

---

## 3. Narzędzia i oprogramowanie pobierane z Internetu w ramach projektu

### Węzeł kontrolny i serwer Linux (`Ansible_Banaszczyk`, `AGH_Banaszczyk`)
* **Ansible** (węzeł kontrolny na `Ansible_Banaszczyk`) – [Dokumentacja instalacji Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)
* **Semaphore UI** (panel webowy do zarządzania playbookami i harmonogramami) – [Oficjalna dokumentacja i wydania Semaphore UI](https://docs.semui.co/) / [GitHub Semaphore UI](https://github.com/semaphoreui/semaphore/releases)
* **AdGuard Home** (instalowany przez Playbook 1 w katalogu `/adguardhome`) – [Dokumentacja AdGuard Home – Getting Started](https://adguard-dns.io/kb/adguard-home/getting-started/) | [Wydania AdGuard Home (GitHub)](https://github.com/AdguardTeam/AdGuardHome/releases)

### Serwer Windows (`WINSRV_Banaszczyk` – instalowane w Playbooku 4)
* **7-Zip** – [Oficjalna strona 7-Zip](https://www.7-zip.org/) (instalacja przez `winget` / `chocolatey`)
* **ISC BIND (`dig` – narzędzie diagnostyczne DNS)** – [ISC BIND Downloads](https://www.isc.org/download/) (instalacja przez `winget` / `chocolatey`)
* **Mozilla Firefox** – [Pobierz Mozilla Firefox](https://www.mozilla.org/pl/firefox/new/) (instalacja przez `winget` / `chocolatey`)