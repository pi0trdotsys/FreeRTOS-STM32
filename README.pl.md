<div align="center">

# FreeRTOS STM32

**Pierwsze kroki z FreeRTOS na płytce STM32F411 Discovery: zadania, priorytety, flagi zdarzeń i śledzenie na żywo.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/FreeRTOS-STM32/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/FreeRTOS-STM32/actions/workflows/ci.yml)
![STM32F411 Discovery](https://img.shields.io/badge/STM32-F411%20Discovery-03234B?logo=stmicroelectronics&logoColor=white)
[![Licencja](https://img.shields.io/github/license/pi0trdotsys/FreeRTOS-STM32)](LICENSE)

[Zgłoś problem](https://github.com/pi0trdotsys/FreeRTOS-STM32/issues)

</div>

Dwa małe projekty STM32CubeIDE i dziennik postępów z nauki FreeRTOS. Odpowiadają na pytania, które pojawiają się na samym początku: dlaczego zadanie o niskim priorytecie nigdy nie działa, jak uruchomić zadanie przyciskiem i jak podglądać zadania bez zatrzymywania programu. Każdy projekt jest kompletny, więc możesz go otworzyć, wgrać i zmieniać.

## Funkcje

- **Zadania z różnymi priorytetami (`proj1/`):** trzy zadania mają wspólną diodę i widać na niej, które z nich ma procesor.
- **Zadanie uruchamiane przyciskiem:** niebieski przycisk ustawia flagę zdarzenia, a czekające zadanie budzi się i szybko miga.
- **Podgląd zadań na żywo:** ich stany trafiają do konsoli ITM w STM32CubeIDE, gdy program działa.
- **Producent i konsument (`proj_2/`):** początek kolejnego ćwiczenia, z dwoma zadaniami i kolejką, której nic jeszcze nie używa.
- **Wszystko w komplecie:** konfiguracja CubeMX (`.ioc`), skrypty linkera, ustawienia debugowania i źródła FreeRTOS, a do tego instrukcja płytki w [PDF](um1842-discovery-kit-with-stm32f411ve-mcu-stmicroelectronics.pdf).

## Jak zacząć

Potrzebujesz płytki STM32F411 Discovery, kabla USB i programu [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html).

1. Pobierz kod:

   ```bash
   git clone https://github.com/pi0trdotsys/FreeRTOS-STM32.git
   ```

2. W STM32CubeIDE wybierz File > Import > Existing Projects into Workspace i wskaż `proj1` albo `proj_2`.
3. Skompiluj projekt i uruchom debugowanie. Gotowe ustawienia są w `proj1/proj1 Debug.launch` i `proj_2/proj_2 Debug.launch`.
4. Żeby zobaczyć komunikaty, otwórz widok SWV ITM Data Console, włącz port 0 i uruchom śledzenie. Śledzenie wymaga właściwej częstotliwości rdzenia, która jest już wpisana w ustawieniach: 16 MHz w `proj1` i 84 MHz w `proj_2`.

## Jak to działa

### proj1: trzy zadania, jedna dioda

Wszystkie trzy zadania sterują zieloną diodą na pinie PA9 (LD7, przy złączu micro USB). Niebieski przycisk jest na pinie PA0.

| Zadanie | Priorytet | Co robi |
|---|---|---|
| `MyTask01` | normalny | czeka na przycisk, a potem 10 razy zmienia stan diody, co 50 ms |
| `myTask02` | normalny | 5 razy zmienia stan diody, co 300 ms |
| `myTask03` | niski | przez 1,25 s trzyma diodę zgaszoną |

W tym projekcie wywłaszczanie jest wyłączone (`configUSE_PREEMPTION` ma wartość 0), więc zadanie oddaje procesor tylko wtedy, gdy na coś czeka. Dlatego każde zadanie po swojej pracy wywołuje `osDelay()`: bez tego zadanie o niskim priorytecie nigdy nie dostałoby swojej kolejki. `HAL_Delay()` nie daje tego efektu, bo cały czas zajmuje procesor.

Każde zadanie wypisuje też stany wszystkich trzech, odczytane funkcją `osThreadGetState()`. Zmienna `task01State` jest przygotowana dla wykresu Data Trace Timeline Graph, który rysuje jej zmiany w czasie.

### proj_2: producent i konsument

`ProducerTask` (priorytet niski) i `ConsumerTask` (priorytet normalny) wypisują po jednym komunikacie na sekundę. Kolejka `adcQueue01` na 16 wartości już istnieje, ale nic z niej jeszcze nie korzysta.

## Dziennik postępów

| Dzień | Temat | Stan |
|---|---|---|
| 10.03 | Priorytety zadań, programowe „odgłodzenie” diody: każde zadanie po pracy wywołuje `osDelay`, więc zadanie o niskim priorytecie też dostaje procesor | ✅ |
| 17.03 | Konfiguracja konsoli ITM i wykresu Data Trace Timeline Graph, zadanie na żądanie (z użyciem flag) | ✅ |
| 01.04 | Zadania i kolejki, producent + konsument | ❯❯❯❯ Loading...⏳ |

Do zrobienia: przekazywanie wartości przez kolejkę, prosty licznik, EventFlag, ADC, histereza.

## Technologie

- płytka STM32F411 Discovery (STM32F411VET6)
- C, STM32 HAL, FreeRTOS z nakładką CMSIS-RTOS V2 (`cmsis_os2`)
- STM32CubeIDE i STM32CubeMX

## Dla deweloperów

Kod zadań jest w `proj1/Core/Src/main.c` i `proj_2/Core/Src/main.c`, a przerwanie od przycisku w `proj1/Core/Src/stm32f4xx_it.c`. Przy każdym pull requeście GitHub Actions kompiluje oba projekty za pomocą `arm-none-eabi-gcc`.

## Status projektu

Projekt do nauki, zmienia się rzadko. `proj1` jest ukończony, a `proj_2` zatrzymał się na początku ćwiczenia z kolejką.

## Licencja

Mój własny kod jest udostępniony na [licencji MIT](LICENSE). Cudzy kod w `Drivers/` i `Middlewares/` (CMSIS, sterownik STM32 HAL, jądro FreeRTOS) zachowuje swoje licencje, dołączone obok źródeł, a pliki wygenerowane przez STM32CubeMX zachowują nagłówki STMicroelectronics. Instrukcja płytki Discovery (PDF) jest własnością STMicroelectronics i nie obejmuje jej licencja MIT.
