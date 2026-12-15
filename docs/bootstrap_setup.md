# Przygotowanie wstępne środowiska (Bootstrap) przed uruchomieniem Ansible

Poniższa lista opisuje jednorazowe czynności konfiguracyjne wykonywane po instalacji czystych systemów operacyjnych, niezbędne do nawiązania połączenia SSH z węzła kontrolnego `Ansible_Banaszczyk` i uruchomienia playbooków.

---

## 1. Węzeł kontrolny `Ansible_Banaszczyk` (Debian 13)

1. **Aktualizacja systemu i instalacja narzędzi bazowych:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y ansible sshpass git curl python3-pip
   ```

2. **Instalacja wymaganych kolekcji Ansible:**
   ```bash
   ansible-galaxy collection install community.general community.windows ansible.posix ansible.windows chocolatey.chocolatey
   ```

3. **Przygotowanie katalogu na kopie zapasowe AdGuard Home (dla Playbooka 3):**
   ```bash
   sudo mkdir -p /opt/backups/adguardhome
   sudo chown -R "$USER:$USER" /opt/backups/adguardhome
   ```

4. **Instalacja i uruchomienie Semaphore UI:**
   * Pobrać najnowsze wydanie `semaphore` dla `linux_amd64` z GitHub Releases lub skonfigurować jako usługę `systemd`.
   * Uruchomić interfejs webowy (domyślnie port `3000`) i zalogować się w przeglądarce.
   * Skonfigurować w Semaphore UI:
     * **Key Store:** poświadczenia SSH (`zaq12wsx` lub klucz prywatny SSH).
     * **Inventory:** wskazać `inventory/hosts.yml`.
     * **Repositories:** wskazać repozytorium z projektem.
     * **Task Templates:** utworzyć szablony dla Playbooków 1–4 oraz harmonogramy dzienne dla Playbooka 2 i Playbooka 3.

---

## 2. Serwer Linux `AGH_Banaszczyk` (Debian 13)

1. **Upewnienie się, że działa serwer OpenSSH oraz dostęp dla konta zarządzającego:**
   ```bash
   sudo apt update && sudo apt install -y openssh-server sudo python3
   sudo systemctl enable --now ssh
   ```
2. **Weryfikacja widoczności dodatkowych dysków 20 GB:**
   ```bash
   lsblk
   ```
   *(Oczekiwane urządzenia `/dev/sdb` oraz `/dev/sdc` o rozmiarze 20G bez partycji).*

---

## 3. Serwer Windows `WINSRV_Banaszczyk` (Windows Server 2025)

1. **Instalacja i uruchomienie OpenSSH Server (w PowerShell jako Administrator):**
   ```powershell
   Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
   Start-Service sshd
   Set-Service -Name sshd -StartupType 'Automatic'
   ```

2. **Otwarcie portu 22 w Zaporze systemu Windows (jeśli reguła nie utworzyła się automatycznie):**
   ```powershell
   if (!(Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -ErrorAction SilentlyContinue)) {
       New-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
   }
   ```

3. **Weryfikacja dysków fizycznych przed uruchomieniem Playbooka 4:**
   ```powershell
   Get-PhysicalDisk | Select-Object FriendlyName, MediaType, OperationalStatus, CanPool, Size
   ```

---

## 4. Test komunikacji z węzła `Ansible_Banaszczyk`

Wykonaj z katalogu głównego repozytorium:

```bash
ansible agh_linux -m ping
ansible winsrv_windows -m win_ping
```

Oba polecenia powinny zwrócić wynik `SUCCESS` wraz z odpowiedzią `"ping": "pong"`.
