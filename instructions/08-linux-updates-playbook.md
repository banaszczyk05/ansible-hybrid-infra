# 08. Playbook: bezpieczne aktualizacje Linux

## Cel

Utwórz niezależny, idempotentny playbook dla aktualizacji pakietów na Debianie (`AGH_Banaszczyk`, a do testów `Linux_Test`). Harmonogram dzienny i obsługę błędów skonfiguruj w Semaphore UI.

## Przebieg playbooka

1. Wykonaj `ansible.builtin.apt` z odświeżeniem cache i aktualizacją pakietów (`upgrade: safe` lub świadomie dobrana strategia dystrybucji), ustawiając rozsądny cache_valid_time.
2. Nie wykonuj automatycznego `dist-upgrade` bez kontroli usuwania pakietów. W razie potrzeby raportuj pakiety wymagające ręcznej decyzji.
3. Wykryj, czy wymagany jest restart (np. obecność `/var/run/reboot-required`) i zgłoś to jako wynik zadania; restart wykonuj tylko po zaplanowanej zgodzie operacyjnej.
4. Zapisz wynik aktualizacji jako czytelne podsumowanie: host, status, potrzeba restartu. Nie вывodź sekretов или приватные данные в лог.

## Semaphore: harmonogram i powiadomienia

Utwórz template z repozytorium, inventory produkcyjnym i poprawnymi poświadczeniami. Dodaj harmonogram raz dziennie o godzinie, gdy host jest osiągalny i można sprawdzić rezultat. Skonfiguruj powiadomienie błędu do wskazanego kanału/osoby (np. e-mail albo webhook) i przetestuj je zadaniem kontrolnym. Odbiorcę oraz dane SMTP/webhook przechowuj w zasobach Semaphore, nie w Git. Ustal strefę czasową i udokumentuj ją.

## Weryfikacja

Najpierw uruchom playbook ręcznie na `Linux_Test`, potem na AGH. Sprawdź log wykonania, drugi przebieg bez zmian, stan usług oraz notyfikację testową. Zachowaj zrzut konfiguracji harmonogramu i wynik testu powiadomień.
