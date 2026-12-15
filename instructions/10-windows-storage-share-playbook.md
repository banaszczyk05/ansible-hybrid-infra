# 10. Playbook: Storage Spaces, SMB i oprogramowanie Windows

## Cel

Skonfigurować `WINSRV_Banaszczyk`: pulę z dwoma SSD i dwoma HDD, storage tiers, mirror, ReFS `F:`, zabezpieczony udział SMB, aplikacje oraz politykę rejestru dla użytkowników nieadministracyjnych.

## Walidacja dysków i Storage Spaces

Zainstaluj niezbędne kolekcje `ansible.windows` i `community.windows`. Przed zmianami pobierz dane `Get-PhysicalDisk`, typy mediów, stan i rozmiar. Przerwij, jeśli liczba/typ dysków nie odpowiada oczekiwaniom lub wskazano dysk systemowy. Zbuduj pulę z czterech zatwierdzonych dysków. Utwórz SSD/HDD tiers, a następnie wirtualny dysk z mirror layout i maksymalnym rozmiarem obsługiwanym przez topologię. Zastosuj tiering w sposób wspierany przez wersję Windows Server. Przy dwóch dyskach każdego typu mirror może ograniczyć pojemność do pojemności najmniejszej warstwy; „cała przestrzeń” oznacza maksymalną prawidłową pojemność mirror, nie sumę surowych pojemności.

Zainicjalizuj nowy dysk, utwórz partycję, sformatuj jako ReFS i przypisz `F:` tylko wtedy, gdy dysk jest nowy. Moduły `community.windows` mogą wymagać PowerShellowych poleceń Storage Spaces; jeżeli używasz `win_powershell`, dodaj jawne kontrole stanu przed wykonaniem, by zachować idempotencję. Nie formatuj dysku już zawierającego dane.

## Użytkownicy, ACL i udział

Wymaganie wskazuje lokalnych użytkowników `Marek Romanek` i `Jacek Gula`; Windowsowe nazwy logowania nie przyjmują spacji. Zdefiniuj zgodne nazwy kont (np. `marek.romanek`, `jacek.gula`) i opisz mapowanie w dokumentacji. Hasła podaj jako zmienne szyfrowane. Utwórz lokalną grupę `Kierownicy_Banaszczyk`, dodaj konta, katalog `F:\Projekty` i udział `Projekty_Banaszczyk`.

Nadaj udziałowi i NTFS pełny dostęp tylko grupie kierowników, administratorom i SYSTEM. Usuń szerokie wpisy typu `Everyone`/`Users`, uwzględniając dziedziczenie ACL. Zachowaj administratorom możliwość odzyskania dostępu. Sprawdź ACL udziału i katalogu osobno.

## Pakiety i rejestr

Zainstaluj 7-Zip, narzędzie `dig` i Firefox przez wybrany menedżer. Zweryfikuj poprawność identyfikatorów pakietów dla winget/Chocolatey i obecność binariów po instalacji. Wpis rejestru dla usuwania drukarek zastosuj jako politykę użytkownika nieadministracyjnego (np. HKCU przez GPO dla użytkowników standardowych), a nie globalną zmianę obejmującą administratorów. Udokumentuj klucz, wartość i sposób ograniczenia zakresu. Zweryfikuj wynik na koncie standardowym i administratorze.

## Kryteria akceptacji

- Powtórne uruchomienie nie przebudowuje puli ani nie formatuje woluminu.
- Cztery dyski należą do właściwej puli; SSD/HDD tiers i mirror są widoczne.
- Wolumin ReFS ma literę F:, a udział i ACL odpowiadają wymaganiom.
- Członek grupy może czytać i zapisywać; konto spoza grupy nie ma dostępu.
- 7-Zip, dig i Firefox działają; polityka drukarek dotyczy tylko kont standardowych.

Zapisz wersję Windows, wyniki poleceń Storage Spaces oraz testy z Win11.
