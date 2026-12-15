# 01. Topologia sieci maszyn wirtualnych

## Cel

Połączyć w jednej prywatnej sieci VMware host kontrolny Ansible, serwer AdGuard Home, Windows Server, Windows 11 oraz maszynę testową Linux. Każda maszyna musi mieć dostęp do Internetu, a jednocześnie hosty muszą osiągać się po adresach z sieci labowej.

## Ustalenia adresacji

Użyj sieci NAT `vmnet8` w VMware Workstation. Sprawdź jej podsieć i bramę w **Virtual Network Editor**; nie zakładaj, że adresacja w przykładzie odpowiada konfiguracji hosta. Zarezerwuj adresy poza pulą DHCP albo ustaw DHCP reservation. Przykładowy plan do dostosowania:

| Host | Nazwa | Adres |
|---|---|---|
| Kontroler | `Ansible_Banaszczyk` | `192.168.XXX.10` |
| DNS | `AGH_Banaszczyk` | `192.168.XXX.20` |
| Windows Server | `WINSRV_Banaszczyk` | `192.168.XXX.30` |
| Windows 11 | `Win11_Banaszczyk` | `192.168.XXX.40` |
| Linux testowy | `Linux_Test` | `192.168.XXX.50` |

`XXX` zastąp rzeczywistym trzecim oktetem sieci vmnet8. Brama i serwery DNS na etapie instalacji powinny pochodzić z DHCP lub konfiguracji VMware. Po uruchomieniu AdGuard można ustawić jego adres jako DNS klientów.

## Konfiguracja VMware

1. W Virtual Network Editor sprawdź, czy `VMnet8` ma typ NAT, włączony DHCP oraz jaki ma zakres adresów i bramę.
2. Podłącz kartę sieciową każdej maszyny do **NAT (VMnet8)**. Nie mieszaj trybów NAT, bridged i host-only.
3. Ustaw stałe adresy poza pulą DHCP lub zarezerwuj adresy w DHCP. Nie używaj przykładowych adresów bez sprawdzenia konfliktów.
4. Nadaj systemom unikalne nazwy zgodne z tabelą i projektem.
5. Pozostaw włączoną bramę NAT dla dostępu do Internetu.

## Weryfikacja

Na każdym gościu sprawdź adres, maskę, bramę i DNS. Z kontrolera sprawdź łączność IP do hostów, a następnie połączenie SSH do Linuxów i port SSH Windows Server. Zweryfikuj dostęp do Internetu niezależnie od łączności wewnątrz labu. Po konfiguracji AdGuard ustaw go jako DNS w Windows 11 i potwierdź odpowiedzi DNS w jego panelu.

Zapisz w dokumentacji używaną podsieć, bramę, adresy hostów i sposób ich rezerwacji. Nie umieszczaj haseł ani kluczy prywatnych w repozytorium.
