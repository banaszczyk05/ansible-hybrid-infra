# Architektura środowiska, adresacja IP i dyski

Dokument opisuje topologię czterech maszyn wirtualnych uruchomionych w środowisku **VMware Workstation Pro** w jednej wspólnej sieci lokalnej (`192.168.0.0/24`) z dostępem do Internetu.

---

## 1. Zestawienie maszyn wirtualnych

| Nazwa maszyny | System operacyjny | Rola w projekcie | Adres IP | Zasoby (zalecane) |
| :--- | :--- | :--- | :--- | :--- |
| `Ansible_Banaszczyk` | Debian 13 (`trixie`) | Węzeł kontrolny Ansible, Semaphore UI, magazyn kopii zapasowych | `192.168.0.102` *(lub inny wolny w podsieci)* | 2 vCPU, 2 GB RAM, 20 GB dysk |
| `AGH_Banaszczyk` | Debian 13 (`trixie`) | Serwer DNS i filtrowania ruchu (AdGuard Home) | `192.168.0.100` | 2 vCPU, 2 GB RAM, 20 GB OS + 2x 20 GB |
| `WINSRV_Banaszczyk` | Windows Server 2025 | Serwer plików (Storage Spaces + ReFS), udział sieciowy, aplikacje | `192.168.0.101` | 2–4 vCPU, 4 GB RAM, 40 GB OS + 4x 20 GB |
| `Win11_Banaszczyk` | Windows 11 | Stacja kliencka do testów DNS (AdGuard Home) oraz udziału SMB | `192.168.0.103` *(lub DHCP)* | 2 vCPU, 4 GB RAM, 40 GB dysk |

---

## 2. Konfiguracja sieciowa

* **Podsieć:** `192.168.0.0/24` (tryb NAT lub VMnet w VMware z dostępem do Internetu).
* **Brama domyślna:** `192.168.0.1` *(dostosować do ustawień wirtualnego przełącznika VMware)*.
* **Komunikacja Ansible:** wszystkie połączenia z `Ansible_Banaszczyk` do `AGH_Banaszczyk` oraz `WINSRV_Banaszczyk` realizowane są po protokole **SSH** (port `22/tcp`).
* **Testy klienckie (`Win11_Banaszczyk`):**
  * Serwer DNS ustawiony na `192.168.0.100` (`AGH_Banaszczyk`).
  * Udział sieciowy mapowany ze ścieżki `\\192.168.0.101\Projekty_Banaszczyk`.

---

## 3. Mapa dysków wirtualnych

### `AGH_Banaszczyk` (Debian 13)
* **Dysk 1 (`/dev/sda`, 20 GB):** system operacyjny Debian 13.
* **Dysk 2 (`/dev/sdb`, 20 GB):** wolumin fizyczny LVM (`PV`).
* **Dysk 3 (`/dev/sdc`, 20 GB):** wolumin fizyczny LVM (`PV`).
* **Konfiguracja docelowa (Playbook 1):** grupa woluminów `adg_vg`, wolumin logiczny `adg_lv` w trybie **RAID1** (100% wolnej przestrzeni), system plików `ext4`, punkt montowania `/adguardhome`.

### `WINSRV_Banaszczyk` (Windows Server 2025)
* **Dysk 0 (40 GB):** system operacyjny Windows Server 2025.
* **Dyski 1 i 2 (2x 20 GB, typ SSD):** szybka warstwa (*Storage Tier* `Tier_SSD`) w puli dyskowej.
* **Dyski 3 i 4 (2x 20 GB, typ HDD):** standardowa warstwa (*Storage Tier* `Tier_HDD`) w puli dyskowej.
* **Konfiguracja docelowa (Playbook 4):** pula dyskowa łącząca 4 dyski, wirtualny dysk z dublowaniem (*Mirror*) obejmujący całą przestrzeń puli, system plików **ReFS**, litera dysku `F:`, udostępniony katalog `F:\Projekty` jako `Projekty_Banaszczyk`.