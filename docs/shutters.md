# Rolety - ustalenia i pilotaż warsztatowy

## Zakres

Pierwsze uruchomienie obejmuje jedną roletę w warsztacie (`H.01-09`, lokalne id `main`). Domena projektu to `Shutters`, sterownik to `FB_Shutter`. Home Assistant używa swojej technicznej domeny `cover` z `device_class: shutter`. Rolety bez przycisków korzystają z tej samej logiki.

Oferta 031931/02/2026/DOF z 25.02.2026 wymienia Somfy ILMO 3 50 WT 6/17, 10/17 i 15/17. Nie przypisuje pozycji oferty do warsztatu i nie jest potwierdzeniem faktycznie zainstalowanych napędów.

Użytkownik wskazał dwa przekaźniki WAGO 857-304 na każdy napęd, sterowane z DO PLC. Przewody przycisków i napędów nie są jeszcze podłączone do PLC i przekaźników. Ten dokument nie jest schematem elektrycznym ani zgodą na podłączenie.

## Zatwierdzone zachowanie

| Stan | Naciśnięcie góra | Naciśnięcie dół |
| --- | --- | --- |
| Postój | Otwieranie do końca | Zamykanie do końca |
| Otwieranie | STOP | STOP |
| Zamykanie | STOP | STOP |

- Przyciski są monostabilne. Puszczenie nie zatrzymuje ruchu; trzymanie nie powtarza poleceń.
- Aby odwrócić ruch przyciskiem, trzeba zatrzymać, puścić i nacisnąć wybrany kierunek ponownie.
- Oba przyciski jednocześnie zatrzymują i blokują ruch do puszczenia obu.
- Przyciski mogą zatrzymać ruch rozpoczęty przez HA i działają bez brokera.
- Przycisk zastany jako wciśnięty przy starcie nie rozpoczyna ruchu.
- STOP oraz blokady mają pierwszeństwo, następnie lokalny przycisk, następnie polecenie HA.
- Żaden stan sterownika nie może załączyć dwóch kierunków równocześnie. Przed nawrotem obowiązuje przerwa, również po wcześniejszym STOP.

## Pozycja i kalibracja

- 0% oznacza całkowite zamknięcie, 100% całkowite otwarcie.
- 50% oznacza odsłonięcie połowy wysokości otworu, a nie połowę czasu ruchu.
- Każda roleta ma osobny czas pełnego otwierania i zamykania.
- Opcjonalne punkty pośrednie tworzą osobne monotoniczne krzywe dla obu kierunków; pomiędzy nimi stosowana jest interpolacja.
- Punkty otwierania zapisuje się rosnąco według procentu otwarcia, a zamykania malejąco. Czas w obu tabelach rośnie od rozpoczęcia pełnego przejazdu, odpowiednio od zamknięcia lub od otwarcia. Przykład zamykania: `75% / 4 s`, `50% / 9 s`, `25% / 15 s`.
- Pierwszy pilotaż służy sprawdzeniu samych czasów. Punkty pośrednie należy zmierzyć i dodać, jeśli poprawią dokładność.
- HA udostępnia ustawienia czasów i osobną operację zapisu. Kalibracja ma być przechowywana po stronie PLC, a nie odtwarzana z retained poleceń MQTT.
- Zmiana kalibracji odbywa się na postoju. Zmiana modelu pozycji unieważnia dotychczasowe odniesienie.

Bez sprzężenia zwrotnego pozycja jest estymacją czasową. Przeciążenie, przeszkoda, zadziałanie zabezpieczenia termicznego lub brak zasilania napędu mogą spowodować błąd niewidoczny dla PLC. Zabezpieczenie przeciążeniowe silnika nie jest odczytem jego położenia.

## Restart

Po restarcie nie ma samoczynnego ruchu ani wznowienia starego celu. Pozycja jest nieznana. Dostępne pozostają otwórz, zamknij i STOP; polecenie procentowe jest odrzucane do ukończenia przejazdu referencyjnego.

Przejazd referencyjny jest wywoływany świadomie poleceniem pełnego otwarcia lub zamknięcia. Bez czujnika ukończenie jest wnioskowane z czasu pełnego przejazdu z marginesem, nie potwierdzane pomiarem. Przerwany przejazd nie przywraca znajomości pozycji.

## Architektura i granice

- Core zawiera logikę napędu oraz adapter lokalizacji Workshop, bez zależności od I/O fizycznych.
- LOCAL zawiera symulowane przyciski, wyjścia, napęd i testy TcUnit.
- Kalibracja pilota jest persistent w aplikacji LOCAL, a zapis jest żądany jawnie. Trwałość po restarcie runtime, zaniku zasilania i zmianie programu wymaga osobnego sprawdzenia na danym środowisku. Nie zapisuje się pozycji ani stanu ruchu.
- PROD zachowuje dotychczasowe mapowania. Pilot nie jest automatycznie podłączony do rzeczywistych wyjść.
- MQTT korzysta z istniejącego klienta. Discovery rolet musi być oddzielone od obszaru, w którym dotychczasowy katalog świateł usuwa nieaktualne wpisy.
- Utrata MQTT nie powoduje nowego ruchu. Rozpoczęty ruch pozostaje pod kontrolą lokalnego sterownika i jego ograniczeń czasowych.

## MQTT i obsługa w HA

Pilot LOCAL używa prefiksu `s85/test/locations/H.01-09/shutters/main`.

| Sufiks | Kierunek | Zawartość |
| --- | --- | --- |
| brak | HA do PLC | `OPEN`, `CLOSE`, `STOP` |
| `/set_position` | HA do PLC | całkowity procent `0` do `100` |
| `/open_seconds` | HA do PLC | zmierzony czas otwierania w sekundach |
| `/close_seconds` | HA do PLC | zmierzony czas zamykania w sekundach |
| `/save_calibration` | HA do PLC | `PRESS` |
| `/state` | PLC do HA | JSON stanu i kalibracji |

Polecenia nie są retained. Discovery i stan są retained, QoS 1. Subskrypcje poleceń tłumią retained replay przy subskrybowaniu; nie jest to dowód, że broker odrzuci błędnie opublikowane retained polecenie podczas aktywnej subskrypcji.

Czasy z HA mają zakres 1 do 120 sekund i maksymalnie trzy cyfry po kropce, np. `18.425`. Nie są akceptowane znaki, spacje, notacja wykładnicza ani niepełne liczby. Sterownik operuje czasem w milisekundach, ale rzeczywista rozdzielczość sterowania zależy od cyklu tasku, w LOCAL 10 ms. Dokładność wpisanego czasu nie jest gwarancją dokładności położenia.

Zapis wymaga postoju i poprawnej konfiguracji. Edycja czasu w HA przygotowuje wartość, a dopiero przycisk zapisu zatwierdza konfigurację. Po zapisie trzeba ponownie wykonać odniesienie pozycji. Błąd trwałego zapisu nie może być traktowany jako potwierdzenie zachowania ustawień po zaniku zasilania.

Discovery pilota obejmuje roletę, dwa ustawienia czasu i przycisk zapisu. Używa tematów komponentów `homeassistant/cover/s85_test/...`, `homeassistant/number/s85_test/...`, `homeassistant/button/s85_test/...`, poza obszarem usuwania discovery świateł `homeassistant/device/s85_test/...`. Aktualizacja i odtwarzanie odbywają się na połączeniu i komunikacie birth HA. Publikacja discovery rolet jest potwierdzana tylko lokalnym wynikiem biblioteki, nie obserwacją zwrotną brokera. Pilot nie usuwa automatycznie starych encji po zmianie id ani wyłączeniu katalogu.

Przy nieznanej pozycji konfiguracja discovery nie udostępnia sterowania procentowego. Po ukończeniu odniesienia aktualizuje tę samą encję o pozycję i suwak. Sam pusty lub `null` payload pozycji nie jest w HA wiarygodnym sposobem wyczyszczenia starego procentu. Ten cykl aktualizacji discovery wymaga sprawdzenia na używanej wersji HA.

Rozszerzenie ACL należy zatwierdzić osobno. LOCAL potrzebuje odczytu pięciu powyższych tematów poleceń, publikacji dokładnego tematu stanu oraz czterech dokładnych tematów discovery. Nie rozszerzać uprawnień do całego `homeassistant/#`. Dotychczasowe uprawnienia świateł, availability i birth pozostają wymagane. Warianty produkcyjne prefiksów istnieją w protokole, ale pilot nie jest włączony w PROD.

### Ograniczenie dostępności przy zatrzymanym PLC

MQTT Last Will wykrywa utratę połączenia, nie gwarantuje wykrycia Stop aplikacji PLC: SDK może zachować sesję TCP. Główna encja MQTT cover może wtedy pozostać dostępna ze starym stanem. Poprawne powiązanie jej dostępności ze świeżością cyklu PLC pozostaje osobnym zadaniem; pakiet nie publikuje sztucznego availability z HA z powrotem do MQTT.

Sensor panelu serwisowego wygasa po 5 s bez wiadomości. Skrypt START niezależnie od widoczności formularza odrzuca snapshot starszy niż 1,5 s. To zabezpiecza panel RAW, ale nie jest naprawą availability głównej encji cover. Wskazanie HA „kilka godzin temu” opisuje ostatnią zmianę stanu encji, a niekoniecznie ostatnią wiadomość.

## Obsługa pilota LOCAL

- Discovery i kalibracja są zarejestrowane w LOCAL niezależnie od blokady ruchu.
- `GVL_WorkshopSimulation.bShutterEnabled` domyślnie jest `FALSE`. Włączenie ruchu symulowanego wymaga osobnej autoryzacji operacji online.
- Przyciski symulowane: `bShutterButtonUp`, `bShutterButtonDown`, opcjonalność przez `bHasShutterButtons`.
- `fShutterEstimatedPosition` jest estymacją Core. `fShutterSimulatedActualPosition` pochodzi z niezależnego liniowego modelu napędu i nie jest sprzężeniem zwrotnym do Core.
- `bShutterObstructed` zatrzymuje model napędu bez informowania Core, co pozwala pokazać ograniczenie estymacji czasowej.
- Model liniowy nie odtwarza charakterystyki rzeczywistego pancerza i nie dowodzi poprawności punktów pośrednich na fizycznej rolecie.
- Status trwałego zapisu jest również atrybutem `save_state` encji HA: `not_saved`, `saving`, `saved`, `error` lub `restored`. `restored` oznacza odczyt konfiguracji persistent, nie dowód odporności na zanik zasilania.
- Surowe błędy zapisu są widoczne w `nShutterPersistenceError`; kody 1/2/3 pomocnika oznaczają odpowiednio niepoprawną konfigurację, zajęty zapis i brak postoju. Błąd biblioteki ADS jest przekazywany jako jej `ERRID`.
- Domyślne parametry serwisowe pilota to przerwa 500 ms, margines końca 1 s i limit 130 s. To ustawienia do symulacji, nie potwierdzone wymagania Somfy. Przed podłączeniem fizycznym należy je zatwierdzić na podstawie instrukcji napędu.
- Punkty pośrednie są obecnie dostępne w kontrakcie konfiguracji PLC; HA udostępnia czasy pełnych przejazdów, nie edytor punktów.

## Ruch serwisowy i pomiar pełnego przejazdu

Panel serwisowy jest osobny od normalnej encji rolety:

- [Pakiet HA](../config/home-assistant-shutter-service.yaml.example) definiuje lokalne pomocniki, sensor stanu i skrypty START/STOP.
- [Karta HA](../config/home-assistant-shutter-service-card.yaml.example) używa standardowych elementów Lovelace, bez dodatkowych kart.
- Instalacja jest ręczna w HA. Nie dodawać drugiego bloku `homeassistant:` do istniejącej konfiguracji - włączyć `packages` we właściwym miejscu i sprawdzić konfigurację przed jej przeładowaniem. Jeżeli HA nada inne identyfikatory encjom wskutek istniejących wpisów rejestru, należy odpowiednio poprawić odwołania w przykładach.
- Selektor LOCAL zawiera wyłącznie `Warsztat - roleta`. Skrypt START sprawdza wybór i adresuje stały temat testowy. STOP pozostaje przypisany do testowego pilota. Dodawanie kolejnych urządzeń wymaga jawnego rozszerzenia katalogu i mapowania, nie wpisania dowolnego tematu MQTT.
- [Konfiguracja dashboardów](../config/home-assistant-shutter-dashboards.yaml.example) definiuje osobne panele LOCAL i PROD, tylko dla administratorów, z `show_in_sidebar: false`. Są dostępne przez URL `/s85-shutter-test/warsztat` i `/s85-shutter-prod/warsztat`. Ukrycie w menu nie zastępuje kontroli uprawnień.
- W menu administratora jest jeden dashboard [Narzędzia serwisowe](../config/s85-service-tools.yaml.example), pod `/s85-service-tools/tools`, z linkami do obu paneli. Plik należy umieścić w `/config/dashboards/` bez końcówki `.example`.
- Pliki [dashboardu LOCAL](../config/s85-shutter-test.yaml.example) i [dashboardu PROD](../config/s85-shutter-prod.yaml.example) oraz karty należy umieścić w `/config/dashboards/` bez końcówki `.example`. [Karta z linkami](../config/home-assistant-shutter-tools-card.yaml.example) może zostać dodana na wybranym pulpicie.
- Panel PROD jest wyłącznie nieaktywnym formularzem z osobnymi pomocnikami i selektorem `Warsztat - roleta (nieuruchomiona)`. Nie ma skryptów poleceń PROD ani publikacji MQTT z przycisków START/STOP. Uruchomienie wymaga potwierdzenia okablowania i zabezpieczeń oraz osobnej zgody na zmiany PLC i wdrożenie.
- Panel wymaga tylko kierunku i czasu 0,1-60 s oraz potwierdzenia START. Skrypt automatycznie wybiera `jog` dla czasu do 3 s, a `measure` dla dłuższego ruchu. PLC niezależnie sprawdza tryb i limit. Nie ma osobnego wyboru trybu ani odblokowania w HA.
- Zmiana pól nie powoduje ruchu ani nie zmienia trwającego przejazdu. START przekazuje zamrożony zestaw wartości jednym komunikatem. W trakcie ruchu panel ukrywa kolejny START. STOP pozostaje widoczny i adresuje roletę testowego pilota.
- Ruch serwisowy działa bez zapisanej kalibracji, ale tylko po jawnym włączeniu pilota LOCAL. Nie omija blokady kierunków, przerwy przed nawrotem ani blokad STOP/disable.
- Serwis jest domyślnie zabroniony w Core i nie jest włączony przez PROD. Temat serwisowy jest przyjmowany i subskrybowany wyłącznie w przestrzeni testowej.
- Serwis zatrzymuje się po utracie gotowości transportu MQTT, wyłączeniu pilota, STOP, restarcie i upływie limitu. Brak wiadomości z przeglądarki nie jest sygnałem STOP; niezależny limit PLC pozostaje obowiązkowy.
- Każdy ruch serwisowy unieważnia estymowaną pozycję. Nie kasuje zapisanych czasów ani checkpointów. Sterowanie procentowe wymaga ponownego zwykłego przejazdu referencyjnego.

### Czas i sposób pomiaru

PLC mierzy czas od faktycznego załączenia logicznego wyjścia, z pominięciem przerwy przed nawrotem. W stanie MQTT publikuje `service_elapsed_ms`, `service_remaining_ms`, `service_last_elapsed_ms` i `service_finish_reason`. Ostatni pomiar pozostaje dostępny po zatrzymaniu, ale nie jest persistent.

Wyłączenie następuje w pierwszym cyklu PLC po osiągnięciu terminu. Wynik może więc przekroczyć zadany czas o opóźnienie obsługi tasku. Jest to czas logicznego polecenia przekaźnika, nie potwierdzony czas pracy silnika.

Bez czujnika położenia albo pomiaru prądu PLC nie zna chwili zatrzymania na krańcówce. Do dokładnego pomiaru należy nagrać roletę i zarejestrować początek zasilania napędu; sam ekran HA i kliknięcie STOP zawierają opóźnienie komunikacji oraz reakcji człowieka. Długi ruch próbny nie zapisuje automatycznie czasu kalibracji.

Model napędu LOCAL ma niezależne czasy `tShutterPlantOpenTime` i `tShutterPlantCloseTime` (domyślnie 10/12 s). Zmiana wpisanej kalibracji nie zmienia fizyki modelu. Pozwala to zobaczyć błąd kalibracji, zamiast zawsze uzyskiwać zgodność estymacji z modelem.

Panel pokazuje dodatkowo `simulation_position` jako pozycję modelu w procentach. To osobna diagnostyka dostępna wyłącznie w LOCAL, nie sprzężenie zwrotne do sterownika. Do wirtualnego pomiaru pełnego przejazdu najpierw należy doprowadzić model do widocznego końca zakresu, dopiero potem mierzyć cały przejazd w drugą stronę.

### Protokół serwisowy

Dokładny temat LOCAL to `s85/test/locations/H.01-09/shutters/main/service`. Payload ma postać:

```text
session|sequence|mode|direction|duration_ms|deadline_ms
```

`mode` to `jog` albo `measure`, a `direction` to `up` albo `down`. Sesję, następny numer i zegar monotoniczny publikuje PLC w atrybutach `service_session`, `service_next_sequence`, `service_clock_ms`. Skrypt HA korzysta z jednego snapshotu, odrzuca stan starszy niż 1,5 s i wyznacza termin ważności z zegara PLC, nie z zegara HA. Stan serwisowy jest odświeżany przy działającym PLC nie częściej niż co 250 ms.

Polecenia są QoS 1, bez retain. Duplikat numeru nie wykonuje ruchu ponownie. Poprawne, lecz odrzucone z powodu zajętości polecenie zużywa numer, zamiast czekać na późniejsze wykonanie. Termin ważności wynosi najwyżej 2 s. Restart/reconnect tworzy nową sesję opartą na niezerowym znaczniku systemowym PLC; wymaga poprawnie działającego zegara systemowego i nie jest mechanizmem uwierzytelniania.

STOP, przejścia ruch/postój oraz kolejka SDK wymagająca więcej niż jednego skanu opróżniania unieważniają wcześniejszą sesję serwisową. Termin ważności jest ponownie sprawdzany przed pierwszym załączeniem, także po oczekiwaniu na przerwę nawrotu. Brak postępu zegara podczas aktywnego serwisu zatrzymuje ruch; nowy start wymaga ponownie rosnącego zegara.

STOP używa istniejącego tematu poleceń rolety z payloadem `STOP`, bez oczekiwania na sesję formularza. Zmiana uprawnień brokera nie jest automatyczna: jeśli ACL są ścisłe, należy osobno zatwierdzić dostęp do dokładnego nowego tematu `/service`. Nie rozszerzać ACL do tematów produkcyjnych.

## Warunki przed uruchomieniem fizycznym

1. Potwierdzić faktyczny model i pozycję rolety warsztatowej w ofercie.
2. Sprawdzić instrukcję Somfy: sterowanie, krańcówki, czas nawrotu i dopuszczalny cykl pracy.
3. Zweryfikować WAGO 857-304 dla obciążenia silnikowego i prądu rozruchowego. Znamionowe 6 A prądu ciągłego nie wystarcza do takiej oceny.
4. Zatwierdzić schemat z blokadą sprzętową kierunków. Dwa niezależne przekaźniki i blokada programowa nie stanowią same w sobie potwierdzenia odporności na sklejenie styku.
5. Zatwierdzić kanały DI/DO oraz bezpieczne zachowanie wyjść przy zatrzymaniu PLC i utracie komunikacji EtherCAT.
6. Zweryfikować uprawnienia MQTT tylko dla właściwej przestrzeni. Polecenia nie mogą być retained.
7. Oddzielnie autoryzować każdą operację online i uruchomienie.

## Kolejność odbioru

1. Offline: kompilacja zmienionych systemów i przegląd testów.
2. Autoryzowany LOCAL: testy sterownika, przycisków, interpolacji, restartu, konfiguracji i adapterów.
3. Autoryzowany LOCAL z brokerem: discovery, sterowanie, kalibracja, ponowne połączenie, brak wykonania starych poleceń i regresji oświetlenia.
4. Sprawdzenie trwałego zapisu oraz poprawnego zgłaszania błędu zapisu.
5. Warsztat: sprawdzenie kierunków i STOP, pomiary pełnych przejazdów, testy 25/50/75% z obu kierunków oraz powtarzalności po częściowych przejazdach.
6. Uzgodnienie tolerancji błędu i dopiero potem dodawanie kolejnych rolet.

Instrukcja budowania i uprawnień online: [TwinCAT XAE](twincat-xae.md). Wyniki konkretnego uruchomienia należy zapisywać w PR, nie traktować tej listy jako dowodu wykonania testów.
