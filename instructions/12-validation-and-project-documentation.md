# 12. Walidacja i dokumentacja projektu

## Plan walidacji

Wykonuj testy stopniowo i zachowuj wynik każdego etapu:

1. **Sieć:** adresy, brama, Internet i łączność pomiędzy VM.
2. **Ansible:** wersja, inventory, SSH do Linuxów i `win_ping` do Windows Server.
3. **AdGuard:** LVM mirror, trwałe montowanie, usługa po restarcie, reguły firewall, zapytanie DNS z Win11 i wpis w logu.
4. **Aktualizacje:** ręczne uruchomienie na `Linux_Test`, ponowny przebieg idempotentności, wykrycie restartu i test powiadomienia Semaphore.
5. **Backup:** utworzenie archiwum i checksumy, sprawdzenie retencji oraz próbne odtworzenie na `Linux_Test` z testem DNS.
6. **Windows:** pula i media tiers, mirror, wolumin ReFS F:, aplikacje, konta/grupa, ACL udziału i wpis rejestru dla użytkowników standardowych.
7. **Win11:** test DNS przez AdGuard, podłączenie udziału SMB, odczyt/zapis pliku i kontrola dostępu.

Przed wdrożeniem playbooków dyskowych zweryfikuj cele i wykonaj kopię danych. Uruchom każdy playbook drugi raz; sprawdź, czy nie wprowadza nieoczekiwanych zmian. Dla destrukcyjnych operacji zachowaj walidację, potwierdzenie urządzeń i wynik przed/po.

## Zawartość dokumentacji

Przygotuj archiwum `.zip` zawierające:

- pliki inventory bez sekretów, playbooki, role, `ansible.cfg` i pliki zależności;
- README z wymaganiami uruchomienia, wersjami, topologią, adresacją i kolejnością wdrożenia;
- PDF ze zrzutami kolejnych kroków konfiguracji i weryfikacji każdego wymaganego elementu;
- przykładowy, zanonimizowany wynik wykonania zadań i procedurę odtworzenia.

Nie dołączaj jawnych haseł, kluczy prywatnych, tokenów, pełnych sekretów AdGuard ani niezamaskowanych danych osobowych. Przed spakowaniem przejrzyj zawartość archiwum i status Git.

## Wysyłka

Po ukończeniu dokumentację należy przesłać przez platformę wskazaną w wymaganiach projektu: `https://platforma.polsl.pl/rms/mod/assign/view.php?id=80999`. Zachowaj potwierdzenie wysłania. E-mail nie zastępuje oddania na platformie.

## Checklista końcowa

- [ ] Wszystkie VM mają udokumentowane nazwy i adresy.
- [ ] Ansible osiąga cele, a Semaphore uruchamia właściwe szablony.
- [ ] Playbooki są powtarzalne, a test backup/restore wykonano na Linux_Test.
- [ ] DNS, SMB i politykę Windows sprawdzono z Win11.
- [ ] Harmonogramy i niepowodzenia generują oczekiwane powiadomienia.
- [ ] ZIP i PDF nie zawierają sekretów i zostały przesłane na platformę.
