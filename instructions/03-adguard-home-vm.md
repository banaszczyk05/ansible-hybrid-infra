# 03. Maszyna AdGuard Home

## Cel

Przygotować Debian 13 `AGH_Banaszczyk` jako serwer DNS z AdGuard Home. Maszyna ma mieć stałą osiągalność w vmnet8, dostęp administracyjny SSH i dwa dodatkowe dyski 20 GB przeznaczone na LVM RAID1.

## Przygotowanie systemu

1. Utwórz VM z zasobami z README, podłącz ją do NAT `vmnet8` i zainstaluj Debian 13 minimal.
2. Ustaw hostname `AGH_Banaszczyk`, adres statyczny/rezerwację DHCP, bramę vmnet8 oraz tymczasowy DNS umożliwiający instalację.
3. Zainstaluj aktualizacje i OpenSSH Server. Utwórz nieuprzywilejowane konto automatyzacji, dodaj klucz publiczny kontrolera i skonfiguruj sudo wymagane przez Ansible.
4. Dodaj dwa osobne dyski wirtualne po 20 GB. Potwierdź ich identyfikatory przez `lsblk`; nie zakładaj stałych nazw `/dev/sdX`.
5. Zapisz identyfikatory urządzeń, MAC, IP i wersję systemu w dokumentacji.

## Założenia wdrożenia

Playbook instalacyjny powinien identyfikować dyski po stabilnych właściwościach (np. UUID/by-id lub jawnie zatwierdzone urządzenia), tworzyć PV/VG `adg_vg` oraz lustrzany LV `adg_lv`, formatować go i montować pod `/adguardhome`. Sprawdź, czy VG raportuje dwie kopie danych i czy montowanie przetrwa restart. Nie inicjalizuj dysku zawierającego system operacyjny.

AdGuard Home ma być zainstalowany pod `/adguardhome` i uruchamiany jako usługa systemd. Wybierz stabilne wydanie i sprawdzaj sumę kontrolną pobieranego archiwum. UFW powinien domyślnie blokować ruch przychodzący, dopuszczając SSH oraz porty DNS (TCP/UDP 53) i panel/serwis AdGuard wymagany w danej konfiguracji. Panelu administracyjnego nie wystawiaj do niezaufanych sieci. Reguły muszą być idempotentne i utrzymywać dostęp SSH podczas wdrożenia.

## Weryfikacja

- `pvs`, `vgs`, `lvs -a -o +devices` potwierdzają mirror na obu dyskach.
- `findmnt /adguardhome` pokazuje właściwy LV i wpis w `/etc/fstab`.
- Usługa AdGuard działa po restarcie; panel konfiguracji jest dostępny z sieci zarządzającej.
- `ufw status verbose` pokazuje tylko wymagane reguły.
- Klient Windows 11 używa serwera jako DNS i poprawnie rozwiązuje nazwy.

Udokumentuj adres panelu, adres DNS, otwarte porty i wykonane testy. Nie wpisuj haseł DNS admina do repozytorium.
