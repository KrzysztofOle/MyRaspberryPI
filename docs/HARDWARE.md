# Sprzęt Raspberry Pi

## Modele znalezione w dokumentacji projektów

| Model | Repozytorium | Rola | Pewność |
| --- | --- | --- | --- |
| Raspberry Pi Zero 2 W | [pcdog](https://github.com/KrzysztofOle/pcdog) | GPIO, watchdog, USB SSH | Potwierdzony w README |
| Raspberry Pi Zero W | [cnc-control](https://github.com/KrzysztofOle/cnc-control) | Docelowy kontroler pomocniczy RichAuto | Potwierdzony w README |
| Raspberry Pi Zero 2 W | [cnc-control](https://github.com/KrzysztofOle/cnc-control) | Platforma testowa | Potwierdzony w README |
| Nieustalony | [PiStorms](https://github.com/KrzysztofOle/PiStorms) | Eksperyment LEGO | Tylko opis repozytorium |

To nie jest spis faktycznie posiadanych urządzeń. Nie przechowujemy tutaj haseł, numerów seryjnych, MAC, tokenów, kluczy prywatnych ani wewnętrznych IP.

## Karta urządzenia

Tworzymy w przyszłości jedną kartę na instalację w `devices/`. Minimalne pola: lokalny alias nieujawniający danych wrażliwych, model, rola, projekt, OS, repozytorium źródłowe, sposób dostępu (bez sekretów), metoda odtworzenia, poziom weryfikacji i data ostatniego potwierdzenia. Rozdzielać sprzęt rzeczywisty od planowanego.
