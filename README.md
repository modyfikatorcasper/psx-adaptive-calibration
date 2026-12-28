# Modi PSX RAW — adaptacyjna kalibracja kontrolerów PS1 i PS2

[Tester RAW](https://modyfikatorcasper.github.io/psx-adaptive-calibration/tester/) · [Pełny raport](docs/ADAPTIVE_CALIBRATION_PL.md) · [English](README_EN.md)

Badanie zakończone 11 października 2026 r. Sprawdziliśmy, czy historia ruchów i wymiana analogów wpływają na pozycję środka raportowaną przez DualShock i DualShock 2.

## Co zmierzyliśmy?

Na badanym DualShock 2, po wymianie modułów:

- **Prawa gałka:** rozrzut kolejnych powrotów X/Y zmienił się z **27/27 do 2/0 RAW** między dwiema seriami pełnych wychyleń.
- **Lewa gałka:** po wcześniejszym obrocie powroty mieściły się w zakresie **126–127/125**.
- W tej serii odczytano **26 330 raportów** bez wykrytych luk lub błędów; wartości były zgodne z ramkami kontrolera.

## Nasz wniosek

Wyniki pokazują, że historia ruchów i poznany zakres mają znaczenie dla powtarzalności raportowanego środka. Nie oznacza to idealnego 128/128 ani odtworzenia dokładnego algorytmu Sony. Nie wykluczamy inicjalizacji podczas podłączenia. Wyniki odnoszą się do badanych egzemplarzy; kontroler PS1 był niezłożony, a warunki montażu i ruchów różniły się. Charakterystyka zamienników oznaczonych jako 60° nie została niezależnie zmierzona.

## Narzędzie badawcze

Modi PSX Adapter (RP2040-Zero) przekazuje raportowane przez kontroler wartości protokołu 0–255. Modi PSX Lab pozwala je obserwować i eksportować sesje. To bajty po wewnętrznym przetwarzaniu przez pad, nie surowe próbki ADC. Tor RAW nie dodaje martwych stref, wygładzania, skalowania ani korekcji środka. „Zapisz środek” jest lokalnym odniesieniem. Publiczny tester jest odczytowy; interfejs developerski pozostaje lokalny.

Odczyt nacisku sprawdzono na badanym DS2. **Wibracje nie zostały sprawdzone; schemat nie zasila silników.**

## Materiały

- [Raport: metodologia, przebieg, wyniki i ograniczenia](docs/ADAPTIVE_CALIBRATION_PL.md)
- [Krótki tekst do publikacji](docs/ADAPTIVE_CALIBRATION_POST_PL.md)
- [Pakiet dowodowy i skróty SHA-256](docs/research/center-2026-10-11/evidence.json)
- [Zachowane dane badawcze, również przerwane próby](data/README.md)
- [Dokumentacja adaptera](docs/DIY_PL.md)
- [Firmware 2.1: UF2, źródła, zależności i licencje](firmware/README.md)
- [Odczyt pressure](docs/HARDWARE_BASELINE_PL.md) · [Poprawka ANALOG](docs/ANALOG_BUTTON_FIX_PL.md)
- [Przegląd dokumentacji i hipotez](docs/RESEARCH_PL.md)

---

**Badania i pomiary: Kacper Lewandowski — Modi / modyfikator89 / Modyfikatorcasper**

Adapter korzysta z kodu Joypad OS, Pico SDK i TinyUSB. Autorzy, pochodzenie oraz warunki licencyjne: [NOTICE](NOTICE). Nazwy Sony i PlayStation identyfikują badane urządzenia; projekt jest niezależny.
