# Ćwiczenie 6. Wszystko naraz

Czas: **90 minut i 45 minut** (dwa spotkania).

Dłuższe spotkanie: rozbiór aplikacji, publikacja strony, przygotowanie obrony.
Krótsze spotkanie: recenzja w trójkach i pull request grupy do repozytorium `muzeum-bledow-ai`.

## Cel

Złożyć atlas w całość. Mini-projekt to rozbiór (teardown) jednej aplikacji, której naprawdę używasz, opublikowana strona GitHub Pages i obowiązkowa obrona ustna (około 3 minut).

Szkic prowadzisz w [`teardown.md`](teardown.md). Gotowy tekst wklejasz do sekcji **Mój teardown** w [`../README.md`](../README.md). Opisu ćwiczeń w README nie usuwaj.

Wybierz aplikację na telefonie albo w przeglądarce: komunikator, mapę, sklep, pocztę, dziennik, stronę uczelni. W treści pisz o rodzajach danych (hasło, zdjęcie, lokalizacja, lista zakupów), nie wklejaj prawdziwych wiadomości, haseł ani swojego adresu.

Odpowiedź AI nie jest źródłem, dopóki jej nie sprawdzisz. Trzy błędy AI mogą pochodzić z dowolnego ćwiczenia albo z pytań o wybraną aplikację. Każdy błąd ma być też wierszem w [`../AI_LOG.md`](../AI_LOG.md).

## Poziomy

| Poziom | Co robisz |
| --- | --- |
| 0 | Wypełniasz sekcje szkicu tak, żeby dało się powiedzieć, co aplikacja robi i które warstwy widzisz, oraz włączasz GitHub Pages. |
| 1 | Domknięty rozbiór w głównym README: pięć warstw, przepływ, ryzyka, trzy sprawdzone błędy AI, źródła. Obrona na zajęciach. |
| 2 | Recenzja w grupie trzyosobowej według [listy](../docs/recenzja-checklista.md) i jeden pull request grupy do `muzeum-bledow-ai`. |

Poziom 1 jest mini-projektem. Obrona jest obowiązkowa. Poziom 2 dzieje się na zajęciach i nie zastępuje własnego rozbioru.

## Ramka obrony (około 3 minut)

- pół minuty: jaka aplikacja i do czego Ci służy,
- minuta: jedna warstwa, którą umiesz pokazać (ekran, ustawienie, żądanie, dokumentacja),
- pół minuty: jedno ryzyko albo jedna sprawa prywatności — i czy to sprawdziłeś, czy stawiasz hipotezę,
- minuta: jeden błąd AI, razem ze sposobem sprawdzenia.

## Kroki w przeglądarce

1. Wybierz aplikację i wpisz jej nazwę w [`teardown.md`](teardown.md).
2. Uzupełnij warstwy. Przy tym, czego nie da się zobaczyć z zewnątrz, napisz wprost: „tego nie sprawdziłem”.
3. Poproś AI o opis architektury albo zagrożeń. Zestaw odpowiedź z tym, co sam widzisz (ustawienia prywatności, zakładka sieci z ćwiczenia 4, oficjalna dokumentacja, własny eksperyment). Rozjazd trafia do sekcji trzech błędów i do `AI_LOG.md`.
4. Wklej gotowy rozbiór do [`../README.md`](../README.md).
5. Włącz Pages, jeśli jeszcze ich nie ma: **Settings → Pages → Deploy from a branch → main → / (root)**. Adres wpisz w README przy sekcji **Mój atlas**.
6. Otwórz stronę główną i kliknij każde ćwiczenie. Popraw link tylko wtedy, gdy sam go zepsułeś.
7. Przygotuj obronę według ramki powyżej.

### Recenzja i muzeum błędów (krótsze spotkanie)

1. Grupa ma trzy osoby. Każda czyta atlas jednej osoby z grupy — na stronie GitHub, bez dopisywania się do cudzego repozytorium.
2. Wypełnijcie [listę kontrolną](../docs/recenzja-checklista.md) na zajęciach (notatka, kopia pliku u siebie albo sposób wskazany przez prowadzącego).
3. Wybierzcie **jeden** błąd AI: wyglądał wiarygodnie, jest błędny, grupa umie pokazać sprawdzenie.
4. Otwórzcie repozytorium `muzeum-bledow-ai` (adres poda prowadzący). Jeśli nie macie uprawnień do zapisu, użyjcie **Fork**.
5. Dodajcie jeden plik Markdown. Gdy muzeum ma własną instrukcję nazw, trzymajcie się jej. Gdy nie ma, nazwijcie plik `blad-pseudonim-grupy.md` i włóżcie go do katalogu wskazanego przez prowadzącego.
6. W pliku napiszcie: ćwiczenie, narzędzie, prompt, skrót błędnej odpowiedzi, dlaczego to błąd, jak grupa to sprawdziła, pseudonimy. Bez danych osobowych i bez całego czatu.
7. Otwórzcie pull request i wypełnijcie deklarację użycia AI.
8. Ten sam link do pull requestu może wkleić każda osoba z grupy na końcu swojego `teardown.md`.

## Co commitować

- `cw6-teardown/teardown.md` — szkic albo aktualna kopia,
- `README.md` w katalogu głównym — sekcja **Mój teardown** wypełniona przed obroną,
- `AI_LOG.md` — trzy błędy i pozostałe pytania z tego ćwiczenia,
- link do PR grupy (w szkicu), gdy muzeum jest już oddane.

## Lista zaliczenia

- [ ] Strona Pages się otwiera, a adres jest wpisany w głównym README
- [ ] W README są: aplikacja, warstwy (UI, logika, API, dane, infrastruktura), przepływ danych, ryzyka i prywatność, trzy błędy AI, źródła
- [ ] Przy każdym błędzie AI widać, jak został sprawdzony; te same trzy błędy są w `AI_LOG.md`
- [ ] Jest rozdzielone to, co sprawdziłem, od hipotezy
- [ ] Nie ma haseł, kluczy, tokenów, prywatnych wiadomości ani adresu domu; pliki są poniżej 5 MB
- [ ] Obrona ustna odbyła się albo umiem powiedzieć ramkę z tej karty
- [ ] Poziom 2 (na zajęciach): grupa wysłała jeden PR do `muzeum-bledow-ai`, a link jest w szkicu
