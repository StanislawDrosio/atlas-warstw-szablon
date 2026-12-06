# Ćwiczenie 4. Po kliknięciu

Czas: **45 minut** (jedna godzina lekcyjna).

Najwygodniej na komputerze, w przeglądarce Chrome, Firefox albo Edge. Ćwiczenie ogląda drogę od gestu na stronie do żądania w sieci.

## Cel

Zostawić w [`trace.md`](trace.md) ślad jednego kliknięcia: co nacisnąłeś, jakie żądanie pojawiło się w narzędziach przeglądarki i co z tego wynika. Od poziomu 1 dochodzi własne zapytanie do publicznego API **bez klucza**. Przykładem w tym ćwiczeniu jest [Open-Meteo](https://open-meteo.com/). Dokumentacja (po angielsku): [open-meteo.com/en/docs](https://open-meteo.com/en/docs).

Klucza API nie ma i nie wolno go doklejać. Współrzędne miasta wystarczą. Nie wpisuj adresu domu i nie włączaj lokalizacji z przeglądarki.

## Poziomy

| Poziom | Co robisz |
| --- | --- |
| 0 | Opisujesz jeden klik i wgrywasz zrzut zakładki sieci. |
| 1 | Otwierasz w pasku adresu własne zapytanie do Open-Meteo i wpisujesz, co wróciło. |
| 2 | Uzupełniasz [`pogoda.html`](pogoda.html), żeby ten sam adres pobierał się po kliknięciu przycisku na Twojej stronie. |

## Kroki w przeglądarce

1. Wejdź na swoją stronę atlasu albo na inną prostą stronę publiczną.
2. Otwórz narzędzia przeglądarki: klawisz F12 albo prawy przycisk i **Zbadaj**.
3. Wybierz zakładkę sieci (**Network**). Odśwież stronę albo wykonaj jeden konkretny gest (kliknięcie linku, przycisku).
4. Wybierz **jedno** żądanie. Zapisz jego adres, kod statusu (na przykład 200) i typ.
5. Zrób zrzut tej zakładki. Jeśli widać nagłówek `Authorization`, `Cookie` albo długi tajny ciąg, wybierz inne żądanie albo zasłoń te pola przed zrzutem. Nie wgrywaj pliku HAR.
6. Wgraj obraz do [`screenshots`](screenshots/) jako `siec.png`.
7. Uzupełnij [`trace.md`](trace.md) i zapisz commit, na przykład: `Ćwiczenie 4: opisuję jedno żądanie z zakładki sieci`.

### Poziom 1 — własne zapytanie

Złóż adres prognozy bez klucza. Współrzędne poniżej są przybliżeniem Katowic — możesz wpisać inne miasto:

```text
https://api.open-meteo.com/v1/forecast?latitude=50.26&longitude=19.02&current=temperature_2m
```

Wklej adres w pasek przeglądarki i otwórz go. W odpowiedzi znajdź aktualną temperaturę. W dokumentacji Open-Meteo to pole przy `current` nazywa się `temperature_2m` — upewnij się w otrzymanym tekście, że takie pole jest, zamiast zgadywać.

Do [`trace.md`](trace.md) wpisz pełny adres, fragment odpowiedzi i zdanie, czemu liczba ma sens (pora roku, porównanie z innym komunikatem pogodowym, drugi odczyt po minucie). Jeśli adres się nie otwiera, wpisz komunikat przeglądarki. To też jest wynik. Nie obchodź blokady dokładaniem klucza.

### Poziom 2 — strona woła API

W [`pogoda.html`](pogoda.html) jest stała `ADRES_POGODY` i pusta w środku funkcja `pobierzPogode`. Poproś AI o kod, który po kliknięciu pobiera ten adres i wpisuje temperaturę w element `wynik`. Potem:

1. Otwórz ten sam adres w pasku przeglądarki.
2. Otwórz swoją `pogoda.html` na GitHub Pages i kliknij przycisk.
3. Obie temperatury mają być z tej samej odpowiedzi. Różnicę albo błąd JavaScript wpisz w `trace.md` i w [`../AI_LOG.md`](../AI_LOG.md).

Adres strony po publikacji:

`https://TWOJ-LOGIN.github.io/NAZWA-REPO/cw4-po-kliknieciu/pogoda.html`

## Co commitować

- `cw4-po-kliknieciu/trace.md`,
- `cw4-po-kliknieciu/screenshots/` — zrzut zakładki sieci,
- `cw4-po-kliknieciu/pogoda.html` — tylko na poziomie 2,
- `AI_LOG.md` — przy poziomie 1 i 2 prawie zawsze jest o czym napisać; przy samym opisie śladu wystarczy uczciwy wiersz.

## Lista zaliczenia

- [ ] W `trace.md` jest jeden konkretny gest, adres żądania, kod statusu i typ
- [ ] Jest zrzut zakładki sieci bez ciasteczek, tokenów i awatara konta
- [ ] Poziom 1 (jeśli robiony): jest pełny adres Open-Meteo bez klucza i fragment odpowiedzi
- [ ] Poziom 2 (jeśli robiony): przycisk na `pogoda.html` pokazuje temperaturę zgodną z otwarciem tego samego adresu w pasku
- [ ] W plikach nie ma klucza API, hasła ani adresu domu
