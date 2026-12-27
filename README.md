# Wyciągi bankowe do Comarch ERP Optima – wydania

To repozytorium zawiera **tylko gotowe instalatory** programu „Wyciągi bankowe” (import wyciągów MT940 i PDF do Comarch ERP Optima) – na potrzeby automatycznych aktualizacji u użytkowników. Kodu programu ani żadnych danych klientów tu nie ma.

- `wersja.json` – numer najnowszej wersji, opis zmian i suma SHA256 instalatora,
- `OptimaWyciagi-Instalator.exe` – instalator najnowszej wersji,
- `HISTORIA.md` – lista wydań.

## Jak działa aktualizacja

Program przy starcie sprawdza `wersja.json`. Gdy jest nowsza wersja, pyta użytkownika. Po zgodzie pobiera instalator, **sprawdza sumę SHA256** (plik niezgodny jest odrzucany), zamyka się, aktualizuje sam program (ustawienia firm, hasło i skróty zostają) i uruchamia się ponownie. Wynik aktualizacji: `logi\aktualizacja-*.txt` w folderze programu.

Wyłączenie aktualizacji na danym komputerze: pusty plik `bez-aktualizacji.txt` obok `OptimaWyciagi.exe`.

Kontakt: ERP SYSTEM sp. z o.o., pj@erpsystem.pl
