# 09. Kopia zapasowa i odtworzenie AdGuard Home

## Cel

Codzienna kopia danych i konfiguracji AdGuard Home z `AGH_Banaszczyk` na `Ansible_Banaszczyk`, a następnie sprawdzone odtworzenie na `Linux_Test`. Archiwum powinno umożliwić odtworzenie usługi, nie tylko samej listy plików.

## Zakres kopii

Ustal ścieżki z faktycznej instalacji AdGuard. Uwzględnij katalog konfiguracyjny i dane niezbędne do odtworzenia, np. `AdGuardHome.yaml`, dane filtrów i lokalne ustawienia. Zatrzymaj usługę na krótko lub wykonaj kopię spójną z jej stanem; po archiwizacji przywróć usługę także przy błędzie (handler/block-rescue). Nie kopiuj zbędnych logów ani sekretów poza uzgodnionym zakresem.

## Transfer, integralność i retencja

1. Utwórz unikalne archiwum z datą/czasem, zachowując właścicieli i uprawnienia.
2. Prześlij je bezpiecznie przez SSH/SFTP do katalogu backupów na kontrolerze; konto docelowe powinno mieć minimalne uprawnienia.
3. Zapisz sumę SHA-256 obok archiwum i sprawdź ją po transferze.
4. Ustaw rotację (np. ostatnie 14 kopii dziennych) tak, by nie usuwać kopii przed potwierdzeniem nowej. Monitoruj wolne miejsce.
5. Semaphore uruchamia zadanie codziennie i wysyła powiadomienie o błędzie. Harmonogram, strefę czasową i odbiorcę udokumentuj.

## Odtwarzanie próbne

Odtwarzaj kopię na `Linux_Test`, w odseparowanym katalogu i bez konfliktu z produkcyjnym DNS. Zweryfikuj checksumę przed rozpakowaniem, przywróć uprawnienia i wersję oprogramowania, uruchom usługę na bezpiecznej konfiguracji testowej oraz sprawdź pliki konfiguracyjne i zapytania DNS. Zmierz czas odtworzenia i zapisz ewentualne ręczne kroki. Nigdy nie nadpisuj katalogu produkcyjnego podczas ćwiczenia.

## Dowody

Zachowaj log udanej kopii, checksumę, listę plików archiwum, wynik retencji, konfigurację harmonogramu, log powiadomienia testowego oraz zrzuty działania na Linux_Test. Sekrety i pełne konfiguracje zawierające hasła ukryj.
