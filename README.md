# MyRaspberryPI — centrum projektów Raspberry Pi

Centralny katalog projektów związanych z platformą **Raspberry Pi**, sprzętem, oprogramowaniem, integracjami i eksperymentami. Dokumentacja i kod projektów posiadających własne repozytoria pozostają w ich repozytoriach źródłowych. **Projekty bez osobnego repozytorium rozwijamy bezpośrednio tutaj**, w `projects/`.

> Stan inwentaryzacji: 2026-12-26. Przegląd 100 repozytoriów właściciela na GitHub; potwierdzono przypisanie sprzętu na podstawie README tam, gdzie to możliwe. Inwentarz nie oznacza, że urządzenia lub usługi są aktywne.

## Nawigacja

- [Katalog projektów i powiązanych repozytoriów](docs/PROJECT_CATALOG.md)
- [Sprzęt i modele Raspberry Pi](docs/HARDWARE.md)
- [Architektura i granice odpowiedzialności](docs/ARCHITECTURE.md)
- [Backlog i następne kroki](docs/ROADMAP.md)
- [Zasady współpracy i bezpieczeństwa](PROJECT_RULES.md)
- [Bieżący stan](CURRENT_WORK.md)
- [Projekty bez osobnego repozytorium](projects/README.md)
- [Szablon nowego projektu](templates/PROJECT_TEMPLATE.md)

## Model pracy

| Typ | Miejsce kodu | Miejsce informacji zbiorczej |
| --- | --- | --- |
| Projekt Raspberry Pi z własnym repozytorium | Jego repozytorium na GitHub | `docs/PROJECT_CATALOG.md` oraz odnośniki |
| Projekt Raspberry Pi bez własnego repozytorium | `projects/<slug>/` | `projects/README.md` i katalog |
| Infrastruktura lub biblioteka wspierająca Raspberry Pi | Jej repozytorium | Sekcja „Powiązane” katalogu |
| Projekt ESP32 / RP2040 / Jetson niezależny od Raspberry Pi | Własne repozytorium | Poza głównym katalogiem; ewentualnie sekcja sąsiednia |

**Źródło prawdy:** implementacja, raporty testów i wdrożenia projektu zewnętrznego pozostają w jego repozytorium. MyRaspberryPI jest indeksem i miejscem dla nowych, samodzielnych podprojektów. Nie kopiuje kodu innych repozytoriów.

## Projekty sprzętowe z potwierdzonym Raspberry Pi

- [PcDog](https://github.com/KrzysztofOle/pcdog) — Raspberry Pi Zero 2 W jako watchdog i kontroler PC; linie POWER/RESET wymagają rygorystycznego zatwierdzenia.
- [CNC Control](https://github.com/KrzysztofOle/cnc-control) — Raspberry Pi Zero W / Zero 2 W do integracji z RichAuto A11E, tryb SHADOW.
- [PiStorms](https://github.com/KrzysztofOle/PiStorms) — historyczny pomysł LEGO / Raspberry Pi; repozytorium puste, bez potwierdzonego runtime.

Zobacz [pełny katalog](docs/PROJECT_CATALOG.md), w tym projekty wymagające weryfikacji związku z Raspberry Pi.

## Zakres zmian pierwszej inicjalizacji

Wyłącznie pliki dokumentacji i szkielet podprojeków w tym repozytorium. Nie modyfikowano obcych repozytoriów, konfiguracji Raspberry Pi, sieci, hostów ani usług.

## Licencje i dane

Brak automatycznego przyznania licencji kodowi przez samo umieszczenie go tutaj. Przed dodaniem zależności sprawdź licencję oryginału. Nie commituj haseł, tokenów, kluczy SSH, danych uwierzytelniających, prywatnych adresów ani pełnych zrzutów konfiguracji.
