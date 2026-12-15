# 07. Playbook: AdGuard Home, LVM RAID1 i firewall

## Zakres

Playbook konfiguruje `AGH_Banaszczyk`: LVM mirror z dwóch dodatkowych dysków, montowanie `/adguardhome`, usługę AdGuard Home i UFW. Uruchamiaj jako konto automatyzacji z `become: true`.

## Implementacja

1. Zdefiniuj oczekiwane urządzenia w zmiennych hosta. Przed zmianami potwierdź model/rozmiar i wyklucz dysk systemowy. Zatrzymaj playbook przez `assert`, jeśli urządzenia nie pasują lub istnieje nieoczekiwany VG/LV.
2. Użyj modułów `community.general.parted`, `community.general.lvm_pv`, `community.general.lvg` i `community.general.lvol` (w tym RAID1/`raid_mirror` odpowiednio do wersji kolekcji). LV powinien wykorzystać dostępną przestrzeń. Instaluj wymagane kolekcje z pliku dependencies.
3. Sformatuj LV jako ext4 tylko wtedy, gdy jest nowy lub jawnie zatwierdzono operację. Zamontuj przez `ansible.posix.mount` z trwałym wpisem fstab. Nie formatuj istniejącego woluminu przy kolejnym uruchomieniu.
4. Pobierz wybrane stabilne wydanie AdGuard Home, sprawdź sumę kontrolną, rozpakuj do katalogu na woluminie i skonfiguruj usługę systemd. Użyj handlerów dla restartu usługi.
5. Zainstaluj UFW, ustaw domyślnie `deny incoming` i `allow outgoing`, dodaj SSH oraz porty wymagane przez AdGuard (DNS TCP/UDP 53 i uzasadniony port panelu). Panel ogranicz do sieci administracyjnej. Włącz usługę na starcie po dodaniu reguły SSH.

Przykładowe zmienne do uzupełnienia w inventory, a nie w kodzie playbooka: nazwy stabilnych urządzeń, zakres LAN, wersja AdGuard, adres panelu i lista portów. Sekretów nie umieszczaj w repozytorium.

## Kolejność i bezpieczeństwo

Przygotuj wszystkie reguły firewall zanim aktywujesz UFW. Wykonaj kopię wymaganych danych przed konwersją istniejącego magazynu. Operacje tworzenia RAID/LVM są zmianami destrukcyjnymi dla wskazanych dysków; dopuszczaj je tylko po jednoznacznej walidacji urządzeń.

## Kryteria weryfikacji

- Drugie uruchomienie nie zmienia konfiguracji (brak nieoczekiwanych `changed`).
- LV raportuje mirror na obu dyskach, ext4 jest zamontowany w `/adguardhome`.
- AdGuard Home i UFW są aktywne po restarcie.
- DNS działa z Windows 11; próby do niedozwolonych portów są blokowane.
- Semaphore pokazuje czytelny wynik zadania i wersję kodu.
