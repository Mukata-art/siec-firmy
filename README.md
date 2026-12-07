# Sieć firmy w Packet Tracerze

Projekt małej sieci firmowej zrobiony w Cisco Packet Tracer. Firma ma trzy działy: biuro, IT i sieć dla gości. Każdy dział jest w osobnym VLAN-ie, router R1 zapewnia komunikację między nimi i rozdaje adresy przez DHCP, a goście nie mają dostępu do sieci biura i IT.

![Topologia](topologia.png)

## Sprzęt

| Urządzenie | Model | Do czego służy |
|---|---|---|
| R1 | Cisco ISR 4331 | routing między VLAN-ami, serwer DHCP, ACL |
| SW1 | Cisco Catalyst 2960 | podłączenie komputerów, VLAN-y, trunk do routera |
| PC0-PC5 | komputery | po dwa w każdym dziale |

## Adresacja

| VLAN | Nazwa | Sieć | Brama | Adresy z DHCP | Porty na SW1 | Komputery |
|---|---|---|---|---|---|---|
| 10 | BIURO | 192.168.10.0/24 | 192.168.10.1 | .11 - .254 | Fa0/1-2 | PC0, PC1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | .11 - .254 | Fa0/3-4 | PC2, PC3 |
| 30 | GOSCIE | 192.168.30.0/24 | 192.168.30.1 | .11 - .254 | Fa0/5-6 | PC4, PC5 |

SW1 jest połączony z R1 jednym kablem: Gi0/1 na switchu i G0/0/0 na routerze. Ten link działa jako trunk 802.1Q.

## Konfiguracja

### Switch SW1

Utworzyłem trzy VLAN-y (10 BIURO, 20 IT, 30 GOSCIE) i przypisałem do nich porty, do których są podpięte komputery. Porty te są w trybie access, więc każdy komputer należy tylko do jednego VLAN-u. Port Gi0/1 w stronę routera jest trunkiem i przepuszcza tylko VLAN-y 10, 20 i 30, żeby nie puszczać niepotrzebnego ruchu. Interfejs Vlan1 jest wyłączony, bo nie jest używany.

### Router R1

Routing między VLAN-ami jest zrobiony metodą router-on-a-stick. Fizyczny interfejs G0/0/0 jest włączony, ale nie ma adresu IP. Zamiast tego ma trzy podinterfejsy (G0/0/0.10, .20 i .30), każdy z enkapsulacją dot1Q dla swojego VLAN-u i z adresem .1, który jest bramą dla komputerów w tej sieci.

Router jest też serwerem DHCP. Ma trzy pule (BIURO, IT, GOSCIE), które dają komputerom adres, maskę, bramę i DNS (8.8.8.8). Adresy od .1 do .10 w każdej sieci są wyłączone z puli, żeby zostawić miejsce na bramę i urządzenia ze stałym adresem, np. drukarki albo serwery.

### Izolacja sieci gości (ACL)

Na routerze jest rozszerzona lista dostępu GOSCIE-BLOKADA:

```
deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
permit ip any any
```

Lista jest ustawiona na wejściu podinterfejsu G0/0/0.30, czyli sprawdza ruch, który przychodzi z sieci gości. Pierwsze dwie linie blokują ruch do biura i IT, a ostatnia przepuszcza resztę. Bez niej ACL zablokowałaby wszystko, bo na końcu każdej listy jest niejawne `deny any`.

## Sprawdzenie działania

Po skonfigurowaniu ustawiłem na komputerach DHCP i wszystkie dostały poprawne adresy z właściwej puli. Potem sprawdziłem łączność pingiem. Komputery w tym samym VLAN-ie widzą się nawzajem, a biuro i IT mogą się komunikować przez router. Z sieci gości ping do biura i IT nie przechodzi, ale do własnej bramy 192.168.30.1 już tak, więc ACL działa tak, jak powinna.

Przydatne komendy przy sprawdzaniu: `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip dhcp binding`, `show access-lists`.

## Czego się nauczyłem

Przy tym projekcie zrozumiałem, czym różni się port access od trunka i jak router rozpoznaje VLAN po tagu 802.1Q. Nauczyłem się konfigurować DHCP na routerze i pisać rozszerzone ACL, w tym to, że liczy się kolejność reguł i kierunek, w którym lista jest ustawiona na interfejsie.

## Pliki

- `siec-firmy.pkt` - projekt Packet Tracera
- `topologia.png` - schemat sieci
- `SW1-config.txt` - konfiguracja switcha
- `R1-config.txt` - konfiguracja routera

## Co dalej

- SSH zamiast telnetu, hasła na urządzeniach i port security na switchu
- serwer (np. WWW albo DNS) w osobnym VLAN-ie
- NAT i dostęp do internetu
- drugi oddział firmy połączony przez OSPF
- podobna sieć zbudowana w Microsoft Azure
