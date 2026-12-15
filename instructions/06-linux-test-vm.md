# 06. Linux_Test – odtwarzanie i aktualizacje

## Cel

Maszyna `Linux_Test` jest odizolowanym od produkcyjnego serwera celem sprawdzenia kopii AdGuard Home i playbooka aktualizacyjnego. Można ją utworzyć jako linked clone Debiana 13, ale nadaj jej unikalny hostname, MAC i adres IP.

## Przygotowanie

1. Utwórz linked clone z aktualnego obrazu Debian 13 minimal. Podłącz do vmnet8 i ustaw co najmniej 512 MB RAM.
2. Zmień hostname na `Linux_Test`, odśwież klucze hosta SSH i ustaw unikalny adres/rezerwację DHCP.
3. Dodaj klucz publiczny kontrolera do konta automatyzacji i upewnij się, że kontroler rozpoznaje hosta pod oddzielnym wpisem inventory.
4. Nie instaluj i nie uruchamiaj testów na właściwej VM `AGH_Banaszczyk` podczas ćwiczeń odtworzeniowych.

## Test odtworzenia

Playbook odtwarzający ma najpierw sprawdzić archiwum, jego sumę kontrolną i wymagania miejsca. Przywracaj dane w odrębnym katalogu/montowaniu na maszynie testowej, odtwarzaj właścicieli, uprawnienia i konfigurację usługi, a następnie uruchom AdGuard na porcie testowym lub z odizolowaną siecią, by uniknąć konfliktu z serwerem głównym. Zweryfikuj konfigurację i działanie zapytań DNS. Test nie może zmienić danych serwera źródłowego.

## Test aktualizacji

Uruchom aktualizacyjny playbook jawnie na `Linux_Test`, zanotuj pakiety zmienione i kod zakończenia. Potwierdź, że system pozostaje osiągalny przez SSH oraz że ewentualna potrzeba restartu jest wykrywana i raportowana. Sprawdź powiadomienie Semaphore przez kontrolowany test awarii w bezpiecznym zadaniu (np. celowe niepowodzenie testowego taska), a nie przez uszkadzanie repozytoriów pakietów.

Do dokumentacji dodaj inventory bez sekretów, przebieg przywracania, test DNS i wynik aktualizacji/powiadomienia.
