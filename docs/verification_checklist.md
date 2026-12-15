# Lista weryfikacji działania i zrzutów ekranowych do dokumentacji PDF

Zrzuty ekranu zapisuj w katalogu `docs/screenshots/` zgodnie z poniższą numeracją, aby łatwo połączyć je w końcowy plik **PDF** do oddania w archiwum `.zip`.

---

## Część 1: Środowisko automatyzacji (`Ansible_Banaszczyk`)
- [ ] `01_topology_vms.png` – widok wszystkich 4 maszyn wirtualnych w VMware Workstation (`Ansible_Banaszczyk`, `AGH_Banaszczyk`, `WINSRV_Banaszczyk`, `Win11_Banaszczyk`).
- [ ] `02_ansible_version_ping.png` – wynik `ansible --version` oraz udane polecenia ad-hoc `ping` i `win_ping` do obu serwerów.
- [ ] `03_semaphore_ui.png` – panel Semaphore UI z widocznymi szablonami zadań (Playbook 1–4), inwentarzem oraz harmonogramami.

## Część 2: Serwer Linux i AdGuard Home (`AGH_Banaszczyk`)
- [ ] `04_playbook1_execution.png` – wynik uruchomienia Playbooka 1 w Semaphore UI (status `Success`).
- [ ] `05_agh_lvm_ufw.png` – wynik `lsblk`, `lvs`, `df -h /adguardhome` oraz `ufw status verbose` (widoczny wolumin RAID1 `adg_vg-adg_lv` i reguły zapory).
- [ ] `06_agh_web_and_win11_dns.png` – panel WWW AdGuard Home oraz test rozwiązywania nazw DNS na `Win11_Banaszczyk` (`ipconfig /all` + `nslookup`).
- [ ] `07_playbook2_update_and_alert.png` – uruchomienie Playbooka 2 (aktualizacja pakietów) oraz symulacja błędu i otrzymane powiadomienie.
- [ ] `08_playbook3_backup_and_restore.png` – uruchomienie Playbooka 3, widoczny plik kopii w `/opt/backups/adguardhome` na `Ansible_Banaszczyk` oraz dowód odtworzenia i działania AdGuard Home na testowym systemie Linux.

## Część 3: Serwer Windows i udział sieciowy (`WINSRV_Banaszczyk` + `Win11_Banaszczyk`)
- [ ] `09_playbook4_execution.png` – wynik uruchomienia Playbooka 4 w Semaphore UI (status `Success`).
- [ ] `10_winsrv_storage_refs.png` – widok puli dyskowej, warstw SSD/HDD (Storage Tiers), dysku wirtualnego Mirror oraz woluminu `F:` sformatowanego w **ReFS**.
- [ ] `11_winsrv_users_apps_registry.png` – utworzeni użytkownicy (`Marek Romanek`, `Jacek Gula`) w grupie `Kierownicy_Banaszczyk`, zainstalowane aplikacje (7-Zip, `dig`, Firefox) oraz wpis w rejestrze blokujący usuwanie drukarek dla użytkowników niebędących administratorami.
- [ ] `12_win11_share_read_write.png` – podłączenie udziału sieciowego `\\192.168.0.101\Projekty_Banaszczyk` na `Win11_Banaszczyk` i test utworzenia/odczytu pliku.

## Weryfikacja końcowa przed wysłaniem `.zip`
- [ ] `13_idempotency_check.png` – ponowne uruchomienie wszystkich 4 playbooków potwierdzające brak błędów i idempotentność (`changed=0` lub brak niepożądanych zmian).
- [ ] Sprawdzenie zawartości archiwum `.zip`: wszystkie pliki Ansible (`ansible.cfg`, `inventory/`, `group_vars/`, `playbooks/`) + kompletny plik `.pdf` ze zrzutami ekranu.