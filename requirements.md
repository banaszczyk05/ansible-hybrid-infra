# Założenia projektu końcowego praktycznego

## Cel Główny Projektu

Celem projektu jest zdobycie praktycznych umiejętności z zakresu automatyzacji zarządzania konfiguracją i wdrażania oprogramowania (*Infrastructure as Code*) przy użyciu narzędzi **Ansible** oraz webowego interfejsu **Semaphore UI**. Studenci zaprojektują i zaimplementują zestaw zautomatyzowanych zadań (playbooków) do konfiguracji serwerów Linux i Windows, instalacji aplikacji oraz zarządzania ich cyklem życia.

Istotne jest, aby tak trochę jak pracując w firmie, wyciągnąć z poniższych informacji intencję tego, co mamy finalnie uzyskać.

## Kontekst Technologiczny

Projekt wpisuje się w nowoczesne podejście do zarządzania infrastrukturą IT, znane jako **DevOps**. Umiejętność automatyzacji zadań administracyjnych jest jedną z najbardziej pożądanych kompetencji na rynku pracy. Ansible, dzięki swojej prostocie i bezagentowej architekturze, jest jednym z wiodących narzędzi w tej dziedzinie, a Semaphore UI ułatwia zarządzanie zadaniami, współpracę w zespole i audytowanie wprowadzanych zmian.

## Wymagania Wstępne

Oczekuje się, że każdy student stworzy z wykorzystaniem oprogramowania wirtualizacyjnego (dowolnie wybranego) topologię, która obejmuje:

* Maszynę wirtualną z **Windows Server 2025** (której należy nadać nazwę: `WINSRV_{nazwisko}`).
* Maszynę wirtualną z systemem **Linux**, która będzie pełnić rolę serwera, na którym będzie działać aplikacja AdGuard Home (np. Debian lub Ubuntu Server, której należy nadać nazwę: `AGH_{nazwisko}`).
* Maszynę wirtualną z systemem **Linux**, która będzie pełnić rolę węzła kontrolnego Ansible (np. Debian lub Ubuntu Server, której należy nadać nazwę: `Ansible_{nazwisko}`).
* Maszynę wirtualną z systemem **Windows 11** (należy jej nadać nazwę: `Win11_{nazwisko}`), która będzie służyć do testowania działania wdrożonych rozwiązań.
* Poprawnie skonfigurowaną komunikację sieciową i dostęp do Internetu dla wszystkich maszyn.

---

## Główne Zadania do Zrealizowania

Projekt podzielony jest na trzy główne części, obejmujące przygotowanie środowiska automatyzacji, konfigurację serwera Linux oraz konfigurację serwera Windows.

### Część 1: Przygotowanie Środowiska Automatyzacji

W ramach przygotowania infrastruktury środowiska automatyzacji należy najpierw:

* w systemie `Ansible_{nazwisko}` zainstalować i skonfigurować najnowszą stabilną wersję Ansible;
* skonfigurować możliwość realizacji zdalnego wykonywania playbooków/scenariuszy Ansible bezpośrednio z wiersza poleceń systemu `Ansible_{nazwisko}` do serwera `AGH_{nazwisko}` oraz serwera `WINSRV_{nazwisko}`;
* upewnić się, że z tegoż systemu `Ansible_{nazwisko}` istnieje możliwość realizacji z wykorzystaniem połączenia SSH do serwera `AGH_{nazwisko}` oraz serwera `WINSRV_{nazwisko}` prawidłowego połączenia w ramach narzędzia Ansible z wykorzystaniem polecenia ad-hoc: `ping`;
* zainstalować i uruchomić w systemie `Ansible_{nazwisko}` oprogramowanie **Semaphore UI**, które będzie graficznym interfejsem do zarządzania playbookami Ansible.

### Część 2: Automatyzacja instalacji serwera Linux – AdGuard Home

W tej części należy przygotować trzy niezależne playbooki Ansible, które mają być finalnie zarządzane i uruchamiane z poziomu Semaphore UI, aczkolwiek przygotowanie ich (z testowaniem na bieżąco w trakcie tworzenia działania) można realizować z wykorzystaniem Ansible zainstalowanego bezpośrednio w systemie Linux.

**Przed rozpoczęciem zadań:**

* Dodaj do maszyny wirtualnej `AGH_{nazwisko}` nowe 2 dyski wirtualne o wielkości 20 GB każdy.
* Dodaj do maszyny wirtualnej `WINSRV_{nazwisko}` dwa dyski wirtualne typu SSD o wielkości 20 GB każdy oraz dwa dyski wirtualne typu HDD o wielkości 20 GB każdy.

A następnie utwórz playbooki/scenariusze Ansible:

#### Playbook 1: Instalacja i Konfiguracja AdGuard Home

Ten playbook ma za zadanie w pełni zautomatyzować proces instalacji narzędzia AdGuard Home na serwerze Linux `AGH_{nazwisko}` i realizować następujące zadania:

1. **Konfiguracja LVM:**
   * Playbook powinien na tym dysku utworzyć wolumin fizyczny (PV), grupę woluminów (VG) o nazwie `adg_vg` oraz wolumin logiczny (LV) o nazwie `adg_lv`, który zajmie całą możliwą przestrzeń w grupie i będzie pracować w logice RAID1.
   * Sformatować wolumin `adg_lv` systemem plików (np. `ext4`) i zamontować go w katalogu `/adguardhome`.
2. **Instalacja Oprogramowania AdGuard Home:**
   * Zainstalować oprogramowanie AdGuard Home bezpośrednio w systemie Linux `AGH_{nazwisko}` w katalogu `/adguardhome`, zgodnie z instrukcją instalacyjną: [https://adguard-dns.io/kb/adguard-home/getting-started/](https://adguard-dns.io/kb/adguard-home/getting-started/).
3. **Instalacja i konfiguracja zapory ogniowej:**
   * Zainstalować wybrane oprogramowanie realizujące funkcjonalność zapory ogniowej.
   * Skonfigurować tę zaporę ogniową w taki sposób, aby zablokowany był jakikolwiek dostęp z sieci do tego serwera, za wyjątkiem dostępu do usług:
     * SSH
     * AdGuard Home
   * Upewnić się, że zapora ogniowa uruchamia się wraz ze startem systemu operacyjnego.

#### Playbook 2: Aktualizacja Systemu Operacyjnego

Osobny playbook realizujący bezpieczną aktualizację wszystkich pakietów na serwerze Linux. Powinien on wykorzystywać odpowiedni menedżer pakietów (np. `apt`). Ponadto powinien on być skonfigurowany z wykorzystaniem oprogramowania Semaphore UI tak, aby codziennie realizował tę aktualizację, a w razie niepowodzenia wysyłał do wskazanej osoby powiadomienie (pomysłowość sposobu realizacji tegoż dowolna).

#### Playbook 3: Kopia zapasowa AdGuard Home

Playbook odpowiedzialny za proces realizacji kopii zapasowej danych aplikacji AdGuard Home, którego celem jest umożliwienie przywrócenia tejże aplikacji do działania na innym systemie w razie awarii.

Powinien on być skonfigurowany z wykorzystaniem oprogramowania Semaphore UI tak, aby codziennie realizował tę kopię zapasową do systemu `Ansible_{nazwisko}`, a w razie niepowodzenia wysyłał do wskazanej osoby powiadomienie (pomysłowość sposobu realizacji tegoż dowolna).

### Część 3: Automatyzacja Serwera Windows – Magazyn Danych i Udział Sieciowy

W tej części należy przygotować jeden playbook Ansible do konfiguracji funkcji przechowywania danych na maszynie `WINSRV_{nazwisko}`.

#### Playbook 4: Konfiguracja Puli Dyskowej i Udziału Sieciowego

1. **Pula Dyskowa i Tiering:**
   * Playbook ma za zadanie utworzyć pulę dyskową (*Storage Pool*) zawierającą wszystkie cztery dodane dyski.
   * Pula powinna być skonfigurowana tak, aby automatycznie wykorzystywała dyski SSD jako szybszą warstwę (*tier*) dla najczęściej używanych danych (*Storage Tiers*).
2. **Wirtualny Dysk i System Plików:**
   * W ramach puli należy utworzyć wirtualny dysk, skonfigurowany z dublowaniem (*mirroring*) w celu zapewnienia redundancji danych.
   * Dysk wirtualny ma obejmować całą dostępną przestrzeń w puli.
   * Dysk ten należy sformatować za pomocą systemu plików **ReFS** (*Resilient File System*) i przypisać mu literę `F:`.
3. **Zarządzanie Użytkownikami i Udziałem Sieciowym:**
   * Utworzyć dwóch użytkowników: `Marek Romanek` i `Jacek Gula` (z dowolnie wybranym hasłem).
   * Utworzyć grupę zabezpieczeń o nazwie `Kierownicy_{Nazwisko}`.
   * Dodać obydwu użytkowników do nowo utworzonej grupy.
   * Na dysku `F:` utworzyć katalog `Projekty`.
   * Udostępnić ten katalog w sieci pod nazwą `Projekty_{Nazwisko}`.
   * Skonfigurować uprawnienia do utworzonego udziału sieciowego tak, aby pełny dostęp do niego mieli wyłącznie członkowie grupy `Kierownicy_{Nazwisko}` (oraz administrator systemu oczywiście).
4. **Zainstalować z wykorzystaniem narzędzia `winget` lub `chocolatey` aplikacje:**
   * 7zip
   * `dig` (narzędzie diagnostyczne do rozwiązywania nazw DNS)
   * przeglądarkę internetową Firefox
5. **Dodać wpis do rejestru:**
   * który ma aktywować zapobieganie usuwaniu drukarek przez użytkowników, przy czym co istotne, ma być to ustawione tylko wszystkim użytkownikom nieposiadającym uprawnień administracyjnych w systemie.

---

## Kryteria Oceny Projektu

* **Dokumentacja:** Student powinien przygotować dokumentację projektu, umieszczając w spakowanym pliku `.zip`:
  * stworzone w Ansible pliki, tj. pliki inwentarza, playbooki/scenariusze;
  * plik PDF ze zrzutami ekranowymi kolejnych kroków realizowanej konfiguracji środowiska, jak również zrzutów ekranowych ukazujących proces weryfikacji prawidłowego działania istotnych elementów projektu, gdzie:
    * system Windows 11 należy skonfigurować do pracy z AdGuard Home, po czym zweryfikować prawidłowość rozwiązywania nazw w tym systemie z wykorzystaniem tegoż AdGuard Home;
    * zweryfikować prawidłowe działanie kopii zapasowej poprzez symulację odtworzenia na testowym systemie Linux oraz sprawdzić, czy po odtworzeniu na tym testowym systemie Linux działa wszystko w sposób prawidłowy;
    * zweryfikować prawidłowe działanie automatycznej aktualizacji (oraz systemu powiadomień) poprzez uruchomienie playbooka/scenariusza na testowym systemie Linux i weryfikację, czy działa wszystko w sposób prawidłowy;
    * zweryfikować prawidłowe działanie w systemie Windows Server utworzonej puli magazynowej, zainstalowanych aplikacji oraz podłączyć w systemie Windows 11 udostępniony przez sieć katalog z weryfikacją możliwości w nim odczytu/zapisu.
  * Dokumentację należy wysłać tutaj: `[https://platforma.polsl.pl/rms/mod/assign/view.p](https://platforma.polsl.pl/rms/mod/assign/view.php?id=80999)`.
  * Dokumentacja przysyłana na konto e-mail nie będzie przyjmowana – musi być wysłana pod powyższym linkiem.
* **Poprawność działania playbooków:** Wszystkie playbooki muszą działać bezbłędnie i być **idempotentne** (tzn. że wielokrotne uruchomienie nie powoduje błędów ani nieprzewidzianych zmian).
* **Samodzielność realizacji projektu:** Końcowa ilość przydzielonych punktów będzie również brać pod uwagę, jak wygląda samodzielność realizacji projektu. To oznacza, że jeżeli będzie widać ewidentne kombinowane kopiowanie bez zrozumienia nawet tego, co się kopiuje, od innych osób elementów czy nawet całości projektu, wykładowca może obniżyć wg własnego osądu ilość przydzielonych punktów (w zależności od oceny skali takiego naruszenia). Z narzędziami AI jak najbardziej można tu współpracować, natomiast chodzi o to, że jeżeli będzie widać sytuację, gdzie ktoś stworzył na przykład któryś playbook i reszta roku bierze teraz taki gotowy playbook i wykorzystuje jako swój, aby nie musieć siedzieć i tego już czasem robić, to takie sytuacje będą premiowane do obniżenia ilości przyznanych punktów.

Wszelkie pomysły własne dodatkowe są mile widziane :-)

---
*Ostatnia modyfikacja: czwartek, 15 stycznia 2026, 17:16*
