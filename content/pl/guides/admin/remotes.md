# Sesje pilotów

Użytkownik może mieć dowolną liczbę pilotów na jednej centralce. Każdy ma **dwa**
niezależne stany. Ich pomieszanie to najczęstszy powód, dla którego operator klubu nie
rozumie, czemu pilot jest offline, a nadal sparowany.

| Stan | Gdzie żyje | Co oznacza |
|------|------------|------------|
| **Obecność** | Daemon `dcc-bus` tej centralki | Pilot ma stan **Online** |
| **Parowanie** | Redis (`bigfred:remote:active:…`) | Użytkownik może wrócić **bez nowego kodu / PIN-u** |

Pilot WiThrottle może się rozłączyć i wrócić bez ponownego parowania.
Pilot Z21 (ustawienia domyślne) nie: po minucie ciszy znika jego parowanie,
a z nim wiersz na liście.

Ta strona dotyczy **życia sesji**. Lease jazdy (kto może ruszyć który adres)
to osobna warstwa — zobacz [Sloty](slots.md).

---

## Trzy zegary

Każdy sparowany pilot podlega trzem timeoutom. Nie dzielą jednego ustawienia.

| Zegar | Domyślnie | Co się dzieje |
|-------|-----------|---------------|
| **Hamulec bezczynności** (`handsetBrakeSecs`, 6–60 s, domyślnie **6 s**) | Ustawiany przy parowaniu | Lokomotywy tego pilota są hamowane. Sesja zostaje. Wiersz dostaje znacznik **Zahamowano (bezczynność)**. |
| **Obecność** | Zależnie od protokołu (niżej) | Pilot przechodzi w stan **Offline** |
| **Parowanie** | Zależnie od protokołu (niżej) | Sesja w Redisie jest kasowana; trzeba parować od nowa |

Każdy ruch UDP albo TCP liczy się jako aktywność, w tym keepalive’e, które
aplikacja Z21 wysyła w tle. „Cisza” znaczy **zero pakietów**, a nie „operator
nie rusza manetki”.

---

## Per protokół

### Aplikacja Z21 / WlanMaus — przypisanie do IP **wyłączone** (domyślnie)

Zgodnie z [Z21 LAN §1.1](../../specs/bigfred/protos/z21.md#11-communication):
klient, który nie wysyła UDP przez **60 sekund**, znika z listy uczestników.
BigFred w tej samej chwili **odparowuje**.

Klucz sesji to `IP:port`. Reconnect ze zmienionym portem źródłowym UDP
wygląda jak **nowy** pilot.

| Zdarzenie | Obecność | Parowanie | Co widzi użytkownik |
|-----------|----------|-----------|---------------------|
| Cisza **poniżej 6 s** | Zostaje | Zostaje | Normalna jazda |
| Cisza **6 s – 60 s** | Zostaje | Zostaje | Składy zahamowane; wiersz **Zahamowano (bezczynność)** |
| Cisza **ponad 60 s** | Znika | **Znika** | Trzeba parować od nowa |
| Aplikacja zamknięta / zanik Wi-Fi, powrót **w 60 s na tym samym IP:port** | Odświeżona | Zostaje | Kontynuacja |
| Reconnect z **nowym portem UDP** | Nowy wiersz | Stare parowanie zostaje do wygaśnięcia (~60 s) | Trzeba parować od nowa; stary wiersz w tym nie przeszkadza |
| Restart `dcc-bus` | Lista pusta, potem odtworzona z Redisa | Zostaje, jeśli pilot odezwie się w ciągu minuty od startu | Kontynuacja albo ponowne parowanie |

### Aplikacja Z21 / WlanMaus — przypisanie do IP **włączone**

**Admin → Centralki** → *Przypisanie sesji do IP (IP stickiness)*.

Ta sama flaga robi **dwie** rzeczy naraz (nie da się ich rozdzielić w
konfiguracji):

1. Klucz sesji to samo **IP**, więc nowy port UDP na tym adresie to nadal
   ten sam pilot.
2. Obecność **i** parowanie trwają **72 godziny** ciszy zamiast 60 s.

| Zdarzenie | Obecność | Parowanie |
|-----------|----------|-----------|
| Cisza **ponad 60 s** | Zostaje (do 72 h) | Zostaje |
| Reconnect, **to samo IP, nowy port** | Ten sam wiersz | Zostaje |
| Reconnect, **inne IP** | Nowy wiersz | Stare parowanie zostaje do odparowania albo 72 h; nowe działa obok niego |
| Dwa piloty za **tym samym IP NAT** | **Jedna** sesja | Drugie urządzenie dziedziczy parowanie pierwszego użytkownika |

Włączaj to tylko wtedy, gdy router klubu trzyma stabilne IP per pilot
(rezerwacja DHCP albo stickiness źródłowego IP na NAT). W przeciwnym razie
kolejny gość może dostać adres, na którym wciąż wisi cudze parowanie.

### WiThrottle / LongFred / Engine Driver / WiFred

Obecność i parowanie są **rozdzielone**. Zamknięcie gniazda TCP (albo idle
sweep po **120 s** ciszy na zawieszonym gnieździe) zmienia stan na **Offline**.
Parowanie w Redisie żyje aż do **72 godzin** bez aktywności, aż pilot wyśle `Q`,
albo aż ktoś go odparuje.

| Zdarzenie | Obecność | Parowanie | Co widzi użytkownik |
|-----------|----------|-----------|---------------------|
| Cisza **poniżej 6 s** | Zostaje | Zostaje | Normalna jazda |
| Cisza **6 s+** przy otwartym gnieździe | Zostaje | Zostaje | Składy zahamowane; wiersz **Zahamowano (bezczynność)** |
| Aplikacja zamknięta / rozłączenie TCP | Znika | **Zostaje** (72 h) | Ponowne otwarcie aplikacji w tej samej sieci Wi-Fi — **bez nowego kodu** |
| Cisza **ponad ~15 s** przy włączonym heartbeat (`*+`) | Znika (e-stop, potem zrzut obecności) | Zostaje | Jak przy rozłączeniu |
| Bezczynność **72 h** bez powrotu | Znika | **Znika** | Trzeba parować od nowa |
| Restart `dcc-bus` | Lista pusta | Zostaje | Reconnect bez parowania |

**Sesja wygasa** w szczegółach to termin ważności parowania (ostatnio widziany +
72 h), a nie żywotność gniazda TCP.

**LongFred** z zapisanym loginem i PIN-em nigdy nie potrzebuje kodu: gdy nie ma sesji,
rejestruje się ponownie sam.

---

## Co widać

Użytkownik ma swoje piloty w **Menu → Moje → Piloty**. Administrator ma wszystkie piloty
makiety w **Menu → Administracja → Piloty**, także połączone, których nikt nie sparował.
Obie strony odświeżają się same.

| Kolumna | Znaczenie |
|---------|-----------|
| **Właściciel**, **Pilot**, **Centralka** | Kto, co i gdzie sparował |
| **Stan** | **Online**, **Offline** (sparowany, niepołączony), **Zahamowano (bezczynność)**, **Niesparowany** |
| **Zasięg**, **Bateria** | LongFred zgłasza je co minutę. Inne piloty ich nie zgłaszają; w komórce jest „—” |
| **Ping** | Mierzy go hub (BigFred OS). Wiele telefonów nie odpowiada; w komórce jest „—” |
| **Odłącz** | Odparowuje pilota; prowadzone przez niego lokomotywy zatrzymują się awaryjnie. Trafia do dziennika audytu |

**Odłączenie nie jest blokadą.** LongFred z zapisanym loginem sparuje się ponownie, gdy
jego operator ruszy manetką albo połączy się od nowa. Trwale odcina dopiero dezaktywacja
konta.

---

## Diagnostyka

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|-------|-------------------------|-----------|
| Użytkownik Z21 musi parować od nowa po minucie w tunelu / na chwiejnym Wi-Fi | Domyślny Z21 idzie za LAN §1.1 (60 s bez UDP) | Oczekiwane. Jeśli klub ma stabilne IP per pilot, rozważ przypisanie do IP — i przeczytaj koszt wyżej |
| Użytkownik Z21 musi parować od nowa po każdym zablokowaniu ekranu, nawet po kilku sekundach | Zmienił się źródłowy port UDP, więc to dla BigFreda nowy pilot | Włącz przypisanie do IP, jeśli adresy są zarezerwowane |
| WiThrottle jest offline, a po otwarciu aplikacji dalej jedzie | Obecność spadła; parowanie przeżyło | Oczekiwane |
| LongFred pokazuje „Zaktualizuj BigFred” | BigFred jest starszy niż oprogramowanie pilota | Zaktualizuj BigFreda |
| Duch Z21 na liście, którego nikt nie trzyma | Sticky Z21 bez niedawnego UDP | **Odłącz** albo poczekaj na 72 h TTL parowania |
| Dwa WlanMausy walczą o te same loki po włączeniu stickiness | Dzielą jedno publiczne/NAT IP, więc dzielą jedną sesję | Wyłącz stickiness albo daj każdemu pilotowi zarezerwowany adres DHCP |

---

## Powiązane

- Instrukcja użytkownika: [Piloty](../user/remotes.md)
- Parowanie, API pilotów i zasady zatrzymywania: [`docs/handsets.md`](https://github.com/dcc-bigfred/bigfred/blob/master/docs/handsets.md) w repozytorium BigFreda (po angielsku)
- Reguła bezczynności Z21 LAN: [Protokół §1.1](../../specs/bigfred/protos/z21.md#11-communication)
- Lease jazdy (kto może ruszyć który adres): [Sloty](slots.md)
