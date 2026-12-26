# Zasady MyRaspberryPI

1. Dokumentacja i komentarze projektu domyślnie po polsku.
2. Repozytorium to **centralny indeks + miejsce rozwoju projektów bez własnego repozytorium**, nie duplikat istniejących repozytoriów.
3. Na `main` pracujemy bezpośrednio; każda zakończona zmiana jest od razu publikowana. Nie uruchamiać GitHub Actions automatycznie.
4. Nie zgaduj modeli płyt, stanu urządzeń, wersji OS ani wdrożeń. Każdy status oznacz jako: REPO_CONFIRMED, LIVE_CONFIRMED, PLANNED, HISTORICAL lub UNKNOWN, dodając źródło i datę.
5. Bez wyraźnego zlecenia nie modyfikuj innych repozytoriów i nie uruchamiaj usług lub poleceń na hostach.
6. Zasada minimalnych uprawnień, brak sekretów w Git; bez prywatnych kluczy, tokenów, credentiali i adresów identyfikujących sieci prywatne.
7. Dla GPIO, zasilania PC, USB gadget, frezarek i innych urządzeń fizycznych nie wnioskuj bezpieczeństwa z samego kodu — wymagaj osobnego planu testów i zgody na działania live.
8. Dokumenty w repozytoriach źródłowych mają pierwszeństwo wobec skrótów z katalogu.
9. Testy proporcjonalne do zmiany; zmiany wyłącznie dokumentacyjne wymagają przeglądu linków, ścieżek i spójności.
10. Utrzymuj `CURRENT_WORK.md`, `docs/PROJECT_CATALOG.md` oraz spójne linki z README.
