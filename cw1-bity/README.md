# Ćwiczenie 1. Bity

Czas: **90 minut** (dwie godziny lekcyjne).

## Cel

Zrobić pierwszy commit w przeglądarce i doprowadzić konwerter do stanu, w którym **sam** sprawdzisz wynik. Narzędzie AI może napisać funkcje. Werdykt „działa” stawiasz dopiero po własnym przeliczeniu.

Konwerter mieszka w pliku [`index.html`](index.html). Po włączeniu GitHub Pages otworzysz go pod adresem:

`https://TWOJ-LOGIN.github.io/NAZWA-REPO/cw1-bity/`

## Poziomy

| Poziom | Co robisz |
| --- | --- |
| 0 | Wklejasz w oznaczone funkcje kod z AI (albo swój) i przechodzisz przykłady z karty. |
| 1 | Zmieniasz konwerter o jedną rzecz, którą umiesz pokazać na stronie. |
| 2 | Dopisujesz własne testy w tablicy `mojeTesty` i przeliczasz oczekiwany wynik ręcznie. |

Poziom 0 wystarcza jako podstawa tego ćwiczenia.

## Jak liczyć ręcznie

Zapis dwójkowy to potęgi dwójki: 1, 2, 4, 8, 16, 32, 64, 128, 256. Dla liczby 13 odejmujesz od największej potęgi, która jeszcze się mieści:

- 13 − 8 = 5, więc przy 8 stoi **1**,
- 5 − 4 = 1, więc przy 4 stoi **1**,
- 1 jest mniejsze niż 2, więc przy 2 stoi **0**,
- 1 − 1 = 0, więc przy 1 stoi **1**.

Czytane od lewej: **1101**.

Zapis szesnastkowy grupuje bity po cztery, od prawej. Grupa `1101` to 13, a od 10 używamy liter: A = 10, B = 11, C = 12, D = 13, E = 14, F = 15. Dlatego 13 to **D**. Liczba 255 to bity `11111111`, czyli grupy `1111` i `1111`, czyli **FF**.

Format na tej stronie:

- bity: tylko znaki `0` i `1`, bez spacji, bez przedrostka `0b` i bez zer z przodu; liczba 0 to tekst `0`,
- hex: wielkie znaki `0`–`9` i `A`–`F`, bez przedrostka `0x` i bez zer z przodu; liczba 0 to tekst `0`.

## Kroki w przeglądarce

1. Otwórz [`index.html`](index.html) i kliknij ołówek (**Edit this file**).
2. Znajdź komentarz `POZIOM 0` i funkcje `naBity` oraz `naHex`.
3. Poproś AI o treść tych dwóch funkcji. Doprecyzuj, że kod ma być w JavaScript, działać w przeglądarce i zwracać **tekst** w cudzysłowie, na przykład `"1101"`, a nie liczbę.
4. Wklej kod w miejsce komentarza `return ""`, tak żeby funkcja nadal miała jedną instrukcję `return` albo kilka linii przed nią. Nie usuwaj reszty pliku.
5. Zapisz commit na gałęzi `main`, na przykład: `Ćwiczenie 1: wklejam konwerter i sprawdzam przykłady`.
6. Otwórz stronę ćwiczenia na GitHub Pages. Kliknij **Sprawdź przykłady**.
7. Dla co najmniej jednego wiersza przelicz bity i hex na kartce. Jeśli kartka i strona się różnią, wynik to **błąd** — popraw funkcję albo oczekiwanie i zapisz, skąd wiesz.
8. Dopisz wiersz w [`../AI_LOG.md`](../AI_LOG.md).

Jeśli strona przestanie reagować po wklejeniu kodu, zamknij kartę. W zapytaniu do AI dopisz, że funkcja ma się kończyć dla każdej liczby od 0 wzwyż i nie może kręcić się w nieskończoność.

### Poziom 1 — jedna widoczna zmiana

Wybierz jedną modyfikację i poproś AI o zmianę pliku, a potem sam ją pokaż:

- przeliczanie w drugą stronę (bity → liczba),
- grupowanie bitów po cztery,
- zdanie pod wynikiem: ostatni bit `0` oznacza liczbę parzystą, `1` nieparzystą.

Przykłady z poziomu 0 mają dalej przechodzić.

### Poziom 2 — własne testy

W tym samym pliku znajdź `mojeTesty`. Skopiuj przykładową linię z komentarza i dopisz pary, które **wcześniej** przeliczysz ręcznie. Warto wziąć 0, potęgę dwójki (16 albo 256) i liczbę, przy której łatwo pomylić literę hex. Przycisk **Sprawdź przykłady** pokaże też Twoje wiersze. Gdy wiersz nie przechodzi, sprawdź obie strony: funkcję i swój oczekiwany wynik.

## Co commitować

- `cw1-bity/index.html` — uzupełnione funkcje,
- `AI_LOG.md` — co najmniej jeden wiersz tego ćwiczenia.

## Lista zaliczenia

- [ ] Jest mój commit z tego ćwiczenia (widać go w historii pliku)
- [ ] **Sprawdź przykłady** pokazuje OK dla 0, 1, 10, 13 i 255
- [ ] Przynajmniej jeden przykład przeliczyłem ręcznie i napisałem o tym w `AI_LOG.md`
- [ ] Wpis w dzienniku ma wynik `OK` albo `błąd` (błędnej odpowiedzi AI nie usuwam)
- [ ] W plikach nie ma kluczy, haseł ani danych osobowych
- [ ] Poziom 1 (jeśli robiony): na stronie widać moją zmianę, a stare przykłady dalej są OK
- [ ] Poziom 2 (jeśli robiony): `mojeTesty` ma co najmniej dwa własne wiersze policzone ręcznie
