# Katalog projektów i repozytoriów

**Audyt:** 2026-12-26. Przejrzano nazwy 100 repozytoriów właściciela `KrzysztofOle`; dla kandydatów sprawdzono opisy, katalogi i wybrane README. Statusy dotyczą **dowodów repozytoryjnych**, nie bieżącego stanu urządzeń. Brak przypisania nie oznacza, że projekt nigdy nie używa Raspberry Pi.

## A. Potwierdzony związek z Raspberry Pi

| Repozytorium | Rola | Platforma i dowód | Uwagi |
| --- | --- | --- | --- |
| [pcdog](https://github.com/KrzysztofOle/pcdog) | Nadzór nad komputerem, GPIO, USB i SSH | README: **Raspberry Pi Zero 2 W**, GPIO17/18/19/20 | Linia POWER/RESET nie jest dopuszczona do niekontrolowanego użycia na PC; szczegóły w źródle |
| [cnc-control](https://github.com/KrzysztofOle/cnc-control) | Integracja z RichAuto A11E | README: docelowo **Pi Zero W**, testowo **Zero 2 W** | Tylko SHADOW, nie przejmować sterowania CNC |
| [PiStorms](https://github.com/KrzysztofOle/PiStorms) | LEGO / Raspberry Pi | Opis: „Lego raspberry PiStorm” | Repozytorium puste; historyczny pomysł, zakres niepotwierdzony |

## B. Repozytoria powiązane potencjalnie — platformę trzeba potwierdzić

| Repozytorium | Dlaczego uwzględniono | Stan kwalifikacji |
| --- | --- | --- |
| [OpenVisionSystem](https://github.com/KrzysztofOle/OpenVisionSystem) | Wizja komputerowa może pracować na Pi | README: historyczny szkic Python, sprzęt nieokreślony |
| [focus-sensor](https://github.com/KrzysztofOle/focus-sensor) | Kamera / analiza obrazu | Opisuje przykładowy sensor MIPI OV9281; użycie RPi niepotwierdzone |
| [server-network-tools](https://github.com/KrzysztofOle/server-network-tools) | Sieć, SSH, diagnostyka Linuksa — możliwy komponent na Pi | Obecny profil dotyczy HP T630; **nie** kwalifikować jako projekt Pi bez portu |
| [server-monitor](https://github.com/KrzysztofOle/server-monitor) | Monitoring Linux / Windows, możliwy agent na Pi | Główne środowiska T630/VPS, brak potwierdzonego wdrożenia na Pi |
| [linux-admin-mcp](https://github.com/KrzysztofOle/linux-admin-mcp) | Administracja hostami Linux, możliwy adapter Pi | Dokumentowane T630, nie Raspberry Pi |
| [remote-dev-mcp](https://github.com/KrzysztofOle/remote-dev-mcp) | Zdalne środowisko developerskie Linux | Projekt ogólnolinuksowy, nie sprzęt Pi |
| [system-task-monitor](https://github.com/KrzysztofOle/system-task-monitor) | Obserwacja zadań na wielu hostach | Koncepcja wieloplatformowa; T630 jako początkowy panel |
| [fastapi-frame-stream](https://github.com/KrzysztofOle/fastapi-frame-stream) | Transmisja MJPEG z aplikacji Python | Biblioteka ogólna; bez przypisania do Pi |
| [micropython-waveshare-epaper](https://github.com/KrzysztofOle/micropython-waveshare-epaper) | Sterowniki e-paper oparte na przykładach Waveshare dla Pi | README dotyczy MicroPython; nie zakładać działania na Raspberry Pi OS |
| [local-ai-dev-lab](https://github.com/KrzysztofOle/local-ai-dev-lab) | Potencjalny development edge AI | Niewystarczająca dokumentacja do przypisania |

Po potwierdzeniu konkretnego modelu RPi i sposobu użycia przenieść pozycję do A; w przeciwnym razie pozostawić jako powiązanie narzędziowe lub wykluczyć.

## C. Sąsiednie platformy — nie zaliczamy automatycznie do Raspberry Pi

| Repozytorium | Udokumentowana platforma |
| --- | --- |
| [follow-me-robot](https://github.com/KrzysztofOle/follow-me-robot) | STM32 + NVIDIA Jetson Nano (nie Raspberry Pi) |
| [PawTrack](https://github.com/KrzysztofOle/PawTrack) | Zephyr / XIAO MG24 |
| [SpoolSense](https://github.com/KrzysztofOle/SpoolSense) | M5Stack Core ESP32 |
| [esp32-weather-epd](https://github.com/KrzysztofOle/esp32-weather-epd) | ESP32 |
| [Forest-In-The-Jar](https://github.com/KrzysztofOle/Forest-In-The-Jar) | Arduino Nano |
| [roadrunner-filament-sensor](https://github.com/KrzysztofOle/roadrunner-filament-sensor) | RP2040-Zero; chip Raspberry Pi, ale **nie komputer Raspberry Pi** |
| [Arduino](https://github.com/KrzysztofOle/Arduino) | Archiwum szkiców Arduino |

Repozytoria te mogą kiedyś współpracować z RPi przez UART, I2C, SPI, sieć lub USB, ale sama możliwość integracji nie wystarcza do włączenia ich do głównego katalogu.

## Metoda i zakres kolejnego audytu

1. Zweryfikować pełne repozytoria z grupy B: README, pliki konfiguracyjne, wymagania sprzętowe i diagramy.
2. Dla każdej pozycji zapisać rolę Pi (host, kontroler GPIO, gateway, klient, tylko testy), model płytki i status (ACTIVE / LAB / CONCEPT / HISTORICAL / UNKNOWN).
3. Zweryfikować stan fizycznych urządzeń osobno; same README nie dowodzą aktywności.
4. Odnosić się do oryginalnego repozytorium, nie utrzymywać kopii kodu.

To inwentaryzacja GitHub właściciela, nie wszystkich możliwych forków, organizacji czy prywatnych lokalnych katalogów.
