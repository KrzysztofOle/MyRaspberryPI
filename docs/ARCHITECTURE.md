# Architektura centrum MyRaspberryPI

## Podział własności

- **MyRaspberryPI**: indeks, mapa zależności, karty urządzeń, projekty bez własnych repozytoriów, szablony i decyzje przekrojowe.
- **Repozytoria projektowe**: kod źródłowy, konfiguracje runtime, lokalne testy, raporty kwalifikacyjne, dokumentacja wdrożenia.
- **Infrastruktura hostów** (np. [T630](https://github.com/KrzysztofOle/T630)): jej własne repozytorium jest źródłem prawdy o danym hoście; nie przenosić automatycznie do MyRaspberryPI.

## Reguła klasyfikacji

Do katalogu podstawowego trafia projekt, w którym Raspberry Pi jest **jawnie udokumentowaną** platformą docelową lub testową. Integracje oparte wyłącznie na ESP32, RP2040, Jetson, STM32 i ogólnym Linuxie nie stają się automatycznie projektami Raspberry Pi. Sekcja kandydatów służy wyjaśnianiu niepewności.

## Granice działań

- Dokumentacja w centrum nie stanowi zgody na uruchamianie kodu, sterowanie GPIO, włączanie maszyn, zmiany USB-gadget, rozłączanie SSH lub zmiany sieci.
- Pierwszeństwo mają reguły bezpieczeństwa repozytorium aplikacji i udokumentowane uprawnienia operatora.
- Weryfikacja historycznego stanu repozytorium to nie pomiar live.

## Rozwój projektów bez repozytorium

`projects/<slug>/README.md` opisuje cel, sprzęt, zakres, wymagania, zagrożenia, status i sposób uruchomienia. Kod i testy danego mini-projektu mieszkają obok README. Przy wzroście skali można wydzielić osobne repo i zastąpić lokalny folder odnośnikiem i notą migracyjną; bez automatycznych submodule i subtrees.
