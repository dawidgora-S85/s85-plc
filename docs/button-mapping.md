# Raport konfiguracji przycisków

Ten dokument opisuje konfigurację pięciu par przycisków oraz wymagane potwierdzenia podczas uruchomienia. Nie opisuje historii zdarzeń ani wyników testów. Lewa i prawa strona w tabeli oznaczają oczekiwane funkcje, a nie potwierdzone strony fizycznych przycisków.

## Kanały fizyczne

Numery DO i oznaczenia przewodów pozostają bez zmian. Numery kanałów wskazują kanały modułów, a nie adresy. Oznaczenia GN, WHGN, BU i WHBU nie potwierdzają stron przycisków. Nie wolno ustalać strony na podstawie koloru przewodu.

| Zestaw | Oczekiwana funkcja po lewej | Oczekiwana funkcja po prawej | Potwierdzenie strony |
|---|---|---|---|
| P02e | Jadalnia: DO1-7+8 | Salon: DO1-6 | DI2-6/7, orientacja nieznana |
| P09d | Jadalnia | Salon | DI2-1/2, orientacja nieznana |
| P01e | Wyspa: DO1-9+10 | Spoty: DO1-11+12 | DI2-4/5, orientacja nieznana |
| Schody, góra, pojedynczy przycisk | Przycisk Hol: DO1-2+3 | - | DI1-8 |
| Schody, środek | Jadalnia | Salon | DI1-9/10, orientacja nieznana |
| Schody, dół | Spoty | Wyspa | DI1-6/7, orientacja nieznana |

## Domyślne przypisania tymczasowe

Poniższe przypisania są wartościami domyślnymi, a nie potwierdzonymi stronami. Należy je sprawdzić na miejscu przed zatwierdzeniem konfiguracji.

| Kanały | Domyślne znaczenie |
|---|---|
| DI2-4 | Wyspa; DI2-5 spoty |
| DI2-6 | Jadalnia; DI2-7 salon |
| DI2-1 | Jadalnia; DI2-2 salon |
| DI1-9 | Jadalnia; DI1-10 salon |
| DI1-6 | Spoty; DI1-7 wyspa |

Kanał DI2-3 pozostaje odroczony. Nie należy używać go zamiast DI2-1 lub DI2-2. Istniejące semantyczne nazwy GVL mogą pozostać bez zmian; sama nazwa nie potwierdza funkcji ani strony przycisku.

## Konfiguracja Core

`FB_ButtonMapping` przyjmuje `stChannels : ST_ButtonChannels` oraz `stMapping : ST_ButtonMapping`. Każda flaga `bSwap...` ma wartość domyślną `FALSE`. Ustawienie flagi na `TRUE` odwraca odpowiednią parę kanałów:

| Para | Flaga |
|---|---|
| P01e | `bSwapP01e` |
| P02e | `bSwapP02e` |
| P09d | `bSwapP09d` |
| Schody, środek | `bSwapStairsMiddle` |
| Schody, dół | `bSwapStairsBottom` |

Przed wdrożeniem trzeba potwierdzić stronę każdego z pięciu zestawów: P01e, P02e, P09d, schody środek i schody dół. Nie zmieniaj flag na podstawie kolorów przewodów.

Kanały DI2-1/2 są udostępnione przez `GVL_LivingRoomIO.bTerraceChannel1` i `GVL_LivingRoomIO.bTerraceChannel2` w PROD oraz przez odpowiadające im zmienne w LOCAL. Są to nowe nazwy surowych kanałów. Legacy semantyczne nazwy GVL nie potwierdzają funkcji ani strony przycisku.

`MAIN.stButtonMapping` znajduje się w obu aplikacjach. Każdy `MAIN` przekazuje tę wartość do wejścia `stMapping` swojego adaptera: `FB_SimulationInputs` w LOCAL lub `FB_HardwareInputs` w PROD. Każdy adapter przekazuje ją do wspólnego bloku funkcyjnego `FB_ButtonMapping`. Zmieniaj ją tylko offline, gdy wejścia są zwolnione, a następnie uruchom ponownie aplikację. Nie zmieniaj mapowania dynamicznie przy wciśniętym przycisku, ponieważ zmiana może wygenerować nową krawędź wejścia.

## Oznaczenia przewodów i pojemność

Zachowaj identyfikatory przewodów W.0071/W.0072 dla górnego zestawu oraz W.0073/W.0074 dla dolnego zestawu. Dla schodów zachowaj W.0057-W.0061. Identyfikatory przewodów P09d pozostają nieznane i nie należy ich dopisywać.

Konfiguracja obejmuje 19 wejść DI i 14 wyjść DO, łącznie 33 łącza. MQTT udostępnia 14 indywidualnych świateł i 4 grupy. Każdy stan grupy jest ON, gdy dowolny członek jest ON. Przycisk grupy wyłącza oba światła, gdy dowolne jest ON; w przeciwnym razie włącza oba. Katalog i discovery obejmują 18 encji. Limit katalogu/discovery wynosi 32 pozycje. Ta konfiguracja nie dodaje nowych identyfikatorów świateł.

## Procedura uruchomienia

1. Potwierdź fizycznie lewą i prawą stronę każdego z pięciu zestawów względem oczekiwanych funkcji.
2. Sprawdź działanie każdego przycisku i odpowiadających mu świateł.
3. Jeśli potwierdzona orientacja różni się od wartości domyślnej, ustaw odpowiednią flagę `bSwap...` na `TRUE`.
4. Powtórz sprawdzenie działania po zmianie konfiguracji.
5. Zapisz wynik potwierdzenia w dokumentacji odbiorowej, nie w tym opisie konfiguracji.

Testy offline nie potwierdzają stron przycisków ani okablowania fizycznego. Nie wykonuj operacji online bez osobnej zgody dla wskazanego celu i działania.
