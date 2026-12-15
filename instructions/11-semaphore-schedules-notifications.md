# 11. Semaphore: zadania cykliczne i powiadomienia

## Zasoby projektu

W Semaphore utwórz projekt dla repozytorium Ansible i skonfiguruj klucz Git, inventory, zmienne oraz klucze SSH/poświadczenia. Sekrety przechowuj w zasobach Semaphore albo zaszyfruj Ansible Vault; ogranicz dostęp użytkowników do minimalnego wymaganego poziomu. Nie commituj plików z hasłami, tokenami ani kluczami prywatnymi.

## Szablony zadań

Utwórz osobny template dla:

- instalacji/konfiguracji AdGuard (uruchamiany ręcznie po zatwierdzeniu zmian),
- aktualizacji pakietów Linux (harmonogram dzienny),
- kopii AdGuard na kontroler (harmonogram dzienny),
- konfiguracji Windows Storage/SMB (uruchamiany ręcznie i kontrolowanie).

Każdy template powinien wskazywać właściwy playbook, inventory, branch/wersję repozytorium, środowisko i poświadczenia. Używaj limitu hostów do testów na `Linux_Test` przed uruchomieniem na serwerach właściwych.

## Harmonogramy i alarmy

Ustaw oba zadania dzienne na godziny, gdy hosty są dostępne, z czytelną strefą czasową. Skonfiguruj notyfikacje o niepowodzeniu przez dostępny kanał (e-mail lub webhook). Odbiorcę i sekrety konektora trzymaj poza repozytorium. Przetestuj dostarczenie powiadomienia kontrolowanym, osobnym zadaniem, a potem sprawdź w logach, że zadania produkcyjne kończą się prawidłowo.

## Operacje i audyt

Włącz zachowanie logów/metryk wykonania zgodnie z konfiguracją Semaphore. Opisz, kto może uruchamiać zadania destrukcyjne, i przed takim uruchomieniem stosuj `--check`/taski walidacyjne tam, gdzie moduły to wspierają. Nie traktuj trybu check jako gwarancji bezpieczeństwa dla formatowania dysków. Zrzuty ekranu powinny pokazywać harmonogram, wynik zadania i test alarmu bez ujawniania sekretów.
