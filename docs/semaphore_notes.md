# Konfiguracja Playbooka 2 w Semaphore UI

## Codzienna aktualizacja systemu

Utwórz Task Template wskazujący `playbooks/linux_update.yml`, inventory
`inventory/hosts.yml` i grupę `agh_linux`. W ustawieniach harmonogramu dodaj
wykonanie raz dziennie (np. `0 3 * * *`, według strefy czasowej ustawionej
w Semaphore).

## Powiadomienia o błędzie

W Semaphore skonfiguruj integrację powiadomień (np. e-mail lub webhook) z
danymi kontaktowymi wskazanej osoby. Następnie przypisz tę integrację do
Task Template Playbooka 2 i ustaw wysyłanie powiadomienia dla nieudanego
uruchomienia. Błąd zadania Ansible powoduje nieudany status zadania w
Semaphore, więc alert obejmuje również błędy połączenia, apt i restartu.

Nie zapisuj haseł SMTP ani tokenów webhooka w repozytorium. Przechowuj je
w konfiguracji integracji Semaphore.

## Playbook 3: kopia zapasowa AdGuard Home

Utwórz osobny Task Template wskazujący `playbooks/adguard_backup.yml`,
inventory `inventory/hosts.yml` i grupę `agh_linux`. Ustaw harmonogram raz
dziennie (np. `30 3 * * *`) oraz przypisz integrację Semaphore, aby wysyłała
alert po nieudanym uruchomieniu. Archiwa trafiają do
`/opt/backups/adguardhome` na kontrolerze Ansible; playbook ustawia katalog
na `0700`, a pliki kopii na `0600`. Zapewnij wystarczająco dużo wolnego
miejsca na kontrolerze i okresowo przenoś kopie na inne urządzenie.

### Odtworzenie na testowym systemie Linux

Skopiuj wybrane archiwum na testowy system, a następnie jako administrator
rozpakuj je do katalogu głównego, aby odtworzyć ścieżkę `/adguardhome`:

```bash
sudo tar -xzf adguardhome-AGH_Banaszczyk-<data>.tar.gz -C /
sudo /adguardhome/AdGuardHome/AdGuardHome -s install
sudo systemctl enable --now AdGuardHome
```

Jeśli usługa już istnieje, zatrzymaj ją przed rozpakowaniem. Po odtworzeniu
sprawdź status `AdGuardHome`, panel WWW oraz odpowiedź DNS. Archiwum zawiera
pełny katalog instalacyjny wraz z konfiguracją i danymi aplikacji.
