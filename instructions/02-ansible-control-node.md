# 02. Węzeł kontrolny Ansible i Semaphore

## Cel i założenia

Maszyna `Ansible_Banaszczyk` z Debianem 13 pełni rolę kontrolera. Playbooki uruchamiane są z niej wobec `AGH_Banaszczyk` przez SSH oraz wobec `WINSRV_Banaszczyk` przez WinRM po SSH, zgodnie z przyjętym układem projektu. Utrzymuj repozytorium w katalogu roboczym kontrolera i zarządzaj sekretami przez Ansible Vault lub Semaphore Key Store.

## Przygotowanie Ansible

1. Zainstaluj aktualizacje systemu, Python 3, pip/venv, OpenSSH client i Git z repozytoriów Debiana.
2. Utwórz dedykowane środowisko Python i zainstaluj w nim stabilne wydanie Ansible. Zapisz wersję w dokumentacji i przypnij ją w pliku zależności projektu, by powtarzalnie odtwarzać środowisko.
3. Zainstaluj kolekcje wymagane przez playbooki, między innymi `ansible.windows` i `community.windows`. Zależności umieść w `collections/requirements.yml`.
4. Wygeneruj klucz SSH dla konta automatyzacji. Umieść klucz publiczny na celach; klucz prywatny przechowuj wyłącznie na kontrolerze z ograniczonymi uprawnieniami.
5. Skonfiguruj `ansible.cfg` z inventory projektu, host key checking włączonym, rozsądnym timeoutem i bez haseł w jawnym tekście.

Przykładowy układ inventory (dostosuj adresy i użytkowników):

```ini
[linux]
agh ansible_host=192.168.XXX.20 ansible_user=ansible
linux_test ansible_host=192.168.XXX.50 ansible_user=ansible

[windows]
winsrv ansible_host=192.168.XXX.30 ansible_user=ansible
winsrv ansible_connection=ssh ansible_shell_type=powershell
```

Właściwe parametry połączenia Windows zależą od skonfigurowanego OpenSSH i wersji Ansible. Przetestuj je poleceniem `ansible -m ansible.builtin.ping` dla grupy Linux i `ansible.windows.win_ping` dla grupy Windows. Moduł Linux `ping` zwraca `pong`; Windows wymaga modułu `win_ping`.

## Semaphore UI

Zainstaluj Semaphore UI na kontrolerze zgodnie z aktualną dokumentacją projektu Semaphore. Skonfiguruj trwałą bazę danych, konto administratora i usługę systemd uruchamianą przy starcie. Ogranicz dostęp do interfejsu do zaufanej sieci administracyjnej i używaj silnego, unikalnego hasła. Dodaj repozytorium Git, inventory, pliki kluczy oraz zmienne szyfrowane jako zasoby projektu Semaphore. Nie zapisuj sekretów w historii Git.

## Kryteria gotowości

- `ansible --version` wskazuje oczekiwaną wersję i właściwy interpreter.
- Kontroler rozwiązuje nazwy lub dociera do adresów IP wszystkich celów.
- `ping` Ansible działa dla Linuxów, a `win_ping` dla Windows Server.
- Semaphore uruchamia się po restarcie i może wykonać zadanie z repozytorium.

Zanotuj wersje Ansible, Semaphore i kolekcji oraz wykonaj zrzuty ekranowe testów połączeń.
