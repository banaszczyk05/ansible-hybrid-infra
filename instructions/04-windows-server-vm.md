# 04. Windows Server 2025

## Cel

Przygotować `WINSRV_Banaszczyk` (Windows Server 2025 Server Core) jako cel automatyzacji oraz serwer udziału SMB. Dołącz cztery dodatkowe dyski: dwa SSD i dwa HDD, każdy 20 GB.

## Instalacja i dostęp z Ansible

1. Utwórz VM w vmnet8, nadaj nazwę `WINSRV_Banaszczyk`, ustaw adres stały lub rezerwację DHCP i poprawny DNS/bramę.
2. Zainstaluj Server Core, aktualizacje systemu i sterowniki VMware Tools.
3. Skonfiguruj OpenSSH Server jako usługę automatyczną, zezwól na port SSH tylko z sieci administracyjnej i dodaj klucz publiczny konta automatyzacji. Użyj PowerShell jako powłoki dla połączeń Ansible.
4. Utwórz lokalne konto automatyzacji z wymaganymi uprawnieniami administracyjnymi. Przechowuj poświadczenia w zaszyfrowanym magazynie Semaphore/Ansible Vault.
5. Dodaj cztery dyski 20 GB w ustawieniach VM. Oznacz je typem SSD/HDD w konfiguracji VMware, jeśli hypervisor to wspiera.
6. Zweryfikuj przez PowerShell, że system widzi wszystkie dyski i ich media type. Nie inicjalizuj dysku systemowego jako części puli.

## Ważne ograniczenia

Funkcje Storage Spaces, Storage Tiers i ReFS zależą od edycji Windows Server, sterowników i tego, jak hypervisor prezentuje dyski. Przed automatyzacją potwierdź, że dyski są widoczne jako możliwe do użycia w puli, oraz że system udostępnia SSD/HDD jako różne typy nośników. Jeżeli VMware przedstawia każdy dysk jako ten sam typ, popraw konfigurację kontrolera/dysków przed uruchomieniem playbooka.

## Weryfikacja

- Z kontrolera wykonaj połączenie SSH i `ansible.windows.win_ping`.
- W PowerShell sprawdź hostname, IP, usługę `sshd`, port firewall oraz listę dysków.
- Po konfiguracji magazynu potwierdź stan puli, tiers, wirtualnego dysku, ReFS i litery F:.
- Sprawdź członkostwo grupy, ACL udziału SMB i dostęp odczytu/zapisu z klienta Windows 11.

Zapisz edycję i kompilację Windows, sposób prezentacji dysków i zrzuty wyników. Nie zapisuj haseł użytkowników w jawnym tekście w repozytorium.
