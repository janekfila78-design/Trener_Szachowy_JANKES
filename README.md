# Trener Szachowy JANKES

Oryginalna, statyczna aplikacja PWA do nauki gry w szachy po polsku. Działa na telefonie i komputerze, bez backendu i bez kosztów. Po pierwszym otwarciu działa offline.

## Funkcje
- Pełna legalna szachownica: roszada, bicie w przelocie, promocja, szach, mat i pat (chess.js).
- Gra przeciw lokalnemu silnikowi na 4 poziomach, białymi lub czarnymi.
- Zegary bullet/blitz/rapid z przyrostem, analiza, ocena pozycji i podpowiedź.
- Taktyka: maty, widełki, związania, obrona, promocja, zeszyt błędów i powtórki.
- Debiuty i własny repertuar, końcówki, koordynaty i wizualizacja.
- Import/eksport PGN i FEN, historia partii, statystyki, XP, misje i seria dni.
- Pełny kurs od zera do zaawansowanego: 24 lekcje w 4 poziomach, ćwiczenia na planszy, quizy i zapis postępu.
- Trener podczas gry: podpowiedź od razu, po 10/20/30 sekundach, tylko na przycisk albo wyłączona; pokazuje sugerowany ruch, kandydatury i zagrożenia bez wykonywania ruchu za gracza.
- Ocena ruchu gracza przeciw komputerowi: dobry ruch / niedokładność / błąd / poważny błąd na podstawie oceny silnika przed i po ruchu, przyczyna prostym językiem (oddana figura, mata, utrata piona, odsłonięty król, przeoczony lepszy ruch), lepsza alternatywa i konsekwencja oraz wybór: cofnij i spróbuj jeszcze raz albo graj dalej mimo błędu. Ustawienia: każdy ruch / tylko niedokładności i błędy / wyłączona.
- Motywy planszy, dźwięki, instalacja jako aplikacja i tryb offline.

## Poprawki mobilne
- Plansza przyjmuje ruchy tylko w aktywnym trybie: partia z komputerem, ćwiczenie lekcji, zadanie taktyczne albo linia debiutowa; po zaliczeniu ćwiczenia jest zablokowana.
- Zegar działa wyłącznie w aktywnej partii w zakładce Graj i dopiero po pierwszym ruchu.
- Podświetlenia, trener i analiza czyszczą się po nowej partii, cofnięciu, obrocie planszy i zmianie zakładki.
- Poprawiona ocena pozycji i ranking podpowiedzi (tabele pozycyjne, przeszukiwanie bić, bonusy debiutowe).
- Nawigacja zakładek przewija się poziomo na telefonie, aktywna zakładka jest dosuwana do widoku.

## Uruchomienie
Otwórz `index.html` przez GitHub Pages albo dowolny statyczny serwer.

## Ograniczenia
Silnik działa lokalnie w przeglądarce i nie jest Stockfishem. Gra online z ludźmi wymagałaby osobnego serwera/konta.
