# Ćwiczenie 3. Komputer

Czas: **90 minut i 45 minut** (dwa spotkania).

## Cel

Uruchomić program na maszynie W i zostawić w repozytorium ślad, który da się obejrzeć bez symulatora: treść programu oraz zrzut ekranu po uruchomieniu.

Symulator: **symulator wskazany przez prowadzącego**.

Adres zastępczy, do podmiany na zajęciach: <https://example.com/maszyna-w>

Nie szukaj na własną rękę „oficjalnej maszyny W” i nie wklejaj rozkazów z innego modelu. Liczy się maszyna z zajęć. Jeśli symulator pozwala na komentarze, zostaw w programie krótką notatkę, co jest wejściem i co ma wyjść. Jeśli nie pozwala — notatka zostaje w pliku [`program.txt`](program.txt) w repozytorium, a do okna symulatora wklejasz sam program.

## Poziomy

| Poziom | Co robisz |
| --- | --- |
| 0 | Wklejasz program wskazany na zajęciach, uruchamiasz go i wgrywasz zrzut. |
| 1 | Piszesz własny krótki program, który daje wynik umiesz sprawdzić ręcznie. |
| 2 | Skracasz program (mniej rozkazów albo krótszy ślad) i piszesz, co udało się usunąć bez zmiany wyniku. |

Na krótszym spotkaniu wystarczy domknąć poziom 0: program w pliku i zrzut. Poziom 1 albo 2 jest na dłuższe spotkanie.

## Kroki w przeglądarce

1. Otwórz symulator z linku od prowadzącego.
2. Wklej program z zajęć (poziom 0) albo swój (poziom 1).
3. Uruchom go na jednym, konkretnym wejściu. Wynik porównaj z tym, co wychodzi na kartce albo z przykładem z zajęć.
4. Zrób zrzut okna symulatora po zakończeniu przebiegu. Ma być widać program albo wynik, nie pasek z Twoim kontem.
5. W repozytorium wejdź do [`screenshots`](screenshots/) → **Add file** → **Upload files**. Nazwij plik `uruchomienie.png` (albo `.jpg`).
6. Uzupełnij [`program.txt`](program.txt): sam program i cztery linie na dole (wejście, wyjście, skąd wiesz, nazwa pliku zrzutu).
7. Zapisz commit, na przykład: `Ćwiczenie 3: uruchamiam program na maszynie W`.
8. Jeśli przy pisaniu programu korzystałeś z AI, dodaj wiersz w [`../AI_LOG.md`](../AI_LOG.md). Wynik `OK` tylko wtedy, gdy symulator pokazał to, co sprawdziłeś ręcznie.

### Poziom 2

Skopiuj działający program do sekcji „wersja krótsza”. Usuń tylko to, bez czego wynik na tym samym wejściu zostaje ten sam. W pliku napisz jednym zdaniem, co zniknęło. Drugi zrzut możesz nazwać `krocej.png`.

## Co commitować

- `cw3-komputer/program.txt`,
- `cw3-komputer/screenshots/` — co najmniej jeden zrzut poniżej 5 MB,
- `AI_LOG.md` — gdy korzystałeś z AI albo wiersz „nie korzystałem”.

## Lista zaliczenia

- [ ] W `program.txt` jest program, który naprawdę wkleiłem do symulatora z zajęć
- [ ] Jest wejście, wyjście i zdanie, skąd wiem, że wynik jest dobry
- [ ] W folderze `screenshots` jest zrzut z symulatora, bez danych osobowych
- [ ] Poziom 1 (jeśli robiony): program jest mój, a nie tylko kopia przykładu z zajęć
- [ ] Poziom 2 (jeśli robiony): jest krótsza wersja i zdanie, co usunąłem
- [ ] Wpis w `AI_LOG.md` jest uzupełniony, jeśli AI podpowiadała rozkazy
