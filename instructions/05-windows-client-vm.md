# 05. Windows 11 – klient weryfikacyjny

## Cel

`Win11_Banaszczyk` sprawdza, czy AdGuard Home obsługuje zapytania DNS oraz czy udział `Projekty_Banaszczyk` zapewnia członkom grupy dostęp do odczytu i zapisu.

## Konfiguracja

1. Utwórz VM z Windows 11 Enterprise LTSC 2024, podłącz ją do vmnet8, ustaw hostname i adres w planie adresacji.
2. Zainstaluj VMware Tools i aktualizacje systemu. Potwierdź dostęp do Internetu.
3. Po wdrożeniu AdGuard ustaw adres `AGH_Banaszczyk` jako preferowany DNS karty sieciowej. Nie ustawiaj publicznego DNS jako alternatywnego podczas testu blokowania, bo klient może ominąć AdGuard.
4. Utwórz poświadczenia użytkownika należącego do `Kierownicy_Banaszczyk` dla testu udziału. Hasło wprowadzaj interaktywnie lub korzystaj z bezpiecznego magazynu.

## Testy DNS

W PowerShell sprawdź `ipconfig /all`, opróżnij cache (`ipconfig /flushdns`) i odpytaj nazwę domenową przez `nslookup` z adresem serwera AdGuard. Zweryfikuj, że zapytanie pojawia się w logu AdGuard. Sprawdź jedną domenę testową blokowania zgodnie z konfiguracją list filtrów i jedną zwykłą domenę. Zapisz wynik i czas testu.

## Test udziału SMB

Po utworzeniu udziału na Windows Server, podłącz `\\WINSRV_Banaszczyk\Projekty_Banaszczyk` z kontem członka grupy. Utwórz plik, odczytaj go i usuń w ramach sprawdzenia praw. Potwierdź dostępność po ponownym połączeniu. Jeżeli testujesz odmowę dostępu, użyj konta niebędącego członkiem grupy i zanotuj rezultat.

Do dokumentacji dołącz zrzuty ustawień DNS, `nslookup`, wpisu logu AdGuard oraz testu pliku na udziale. Zasłoń wrażliwe dane logowania.
