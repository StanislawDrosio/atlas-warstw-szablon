# Atlas warstw

Szablon na semestr przedmiotu **Istota informatyki** (Akademia Górnośląska, I rok).

Atlas warstw to Twoje publiczne repozytorium i strona. W sześciu ćwiczeniach dokładasz kolejne warstwy: zapis liczb, algorytmy, maszynę, drogę kliknięcia przez sieć, model Turinga, a na końcu rozbiór prawdziwej aplikacji. Efektem semestru są trzy rzeczy:

1. strona opublikowana przez **GitHub Pages**,
2. ten plik README z rozbiorem wybranej aplikacji (teardown),
3. [`AI_LOG.md`](AI_LOG.md) — czego zapytałeś AI, co odpowiedziała i jak to sprawdziłeś.

Programowanie nie jest wymagane. Pracujesz w przeglądarce, w serwisie GitHub. Terminal nie jest potrzebny.

## Mój atlas

- Pseudonim:
- Adres strony GitHub Pages:
- Repozytorium: adres z paska przeglądarki

Pseudonim zamiast imienia i nazwiska jest dozwolony. Nazwa konta GitHub i tak będzie widoczna przy commitach — w treści plików nie dopisuj numeru albumu, e-maila ani adresu.

## Utworzenie własnego repozytorium

Przycisk **Use this template** jest widoczny tylko wtedy, gdy właściciel szablonu zaznaczył w ustawieniach opcję **Template repository**.

1. Zaloguj się na [github.com](https://github.com).
2. Otwórz stronę tego szablonu.
3. Kliknij **Use this template**.
4. Kliknij **Create a new repository**.
5. W polu **Repository name** wpisz nazwę, na przykład `atlas-warstw-twoj-pseudonim`.
6. Ustaw widoczność **Public**.
7. Kliknij **Create repository**.

Zostajesz w przeglądarce. Własną pracę zapisujesz commitami na gałęzi `main` swojego repozytorium.

## GitHub Pages

Szablon jest zwykłą stroną HTML. W katalogu głównym leży pusty plik `.nojekyll`, więc Pages serwuje te pliki bez dodatkowego budowania.

1. W swoim repozytorium otwórz **Settings**.
2. W menu po lewej wybierz **Pages**.
3. Przy źródle publikacji (**Source**) wybierz **Deploy from a branch**. Jeśli widać **GitHub Actions**, zmień źródło na **Deploy from a branch**.
4. Ustaw gałąź **main** i folder **`/ (root)`**, potem **Save**. W tym samym menu jest też folder `/docs` — w tym szablonie strona leży w katalogu głównym, więc wybierz `/ (root)`.
5. Odczekaj minutę lub dwie i odśwież ustawienia Pages. Adres ma postać `https://TWOJ-LOGIN.github.io/NAZWA-REPO/`.
6. Wpisz ten adres w sekcji **Mój atlas** powyżej.

Tuż po włączeniu Pages adres może przez chwilę pokazywać błąd 404. Odśwież stronę. Jeśli 404 zostaje, sprawdź, czy gałąź to `main`, a folder to `/ (root)`.

## Praca w przeglądarce

### Zapisanie zmiany (commit)

1. Otwórz plik w repozytorium.
2. Kliknij ikonę ołówka (**Edit this file**). Gdy ołówka nie widać, otwórz menu z trzema kropkami przy nazwie pliku.
3. Wprowadź zmianę.
4. Kliknij **Commit changes…**.
5. W wiadomości napisz po polsku, co zrobiłeś, na przykład: `Ćwiczenie 1: sprawdzam konwerter na liczbie 13`.
6. Zostaw zapis na gałęzi głównej (**Commit directly to the main branch**).
7. Potwierdź **Commit changes**.

### Wgranie zrzutu ekranu

1. Wejdź do właściwego folderu `screenshots`.
2. Kliknij **Add file**, potem **Upload files**.
3. Przeciągnij obraz (PNG albo JPG, poniżej 5 MB).
4. Zapisz commit tak jak wyżej.

W pliku Markdown obraz wstawiasz linijką:

```markdown
![Opis, co widać na zrzucie](screenshots/nazwa.png)
```

Nazwa pliku bez spacji. Przed zrzutem zasłoń albo przytnij awatar konta, e-mail i wszystko, co wygląda jak hasło, klucz albo ciasteczko.

### Pull request

Na co dzień wystarczy commit na `main`. Pull request (propozycja zmian) przyda się, gdy prowadzący o niego poprosi, oraz w ćwiczeniu 6: grupa wysyła jeden błąd AI do wspólnego repozytorium `muzeum-bledow-ai`. Opis pull requestu zawiera obowiązkową deklarację użycia AI — szablon włącza się sam, z pliku [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).

## Mapa repozytorium

```text
.
├── index.html              strona główna GitHub Pages
├── style.css               wygląd strony
├── README.md               ten plik, na końcu Twój rozbiór
├── AI_LOG.md               dziennik pytań do AI
├── cw1-bity/               konwerter bitów i zapisu szesnastkowego
├── cw2-algorytmy/          schemat blokowy i licznik kroków
├── cw3-komputer/           program na maszynę W i zrzut symulatora
├── cw4-po-kliknieciu/      ślad kliknięcia i zapytanie bez klucza
├── cw5-turing/             maszyna Turinga
├── cw6-teardown/           szkic rozbioru aplikacji
└── docs/recenzja-checklista.md
```

Każdy folder `cw*` ma kartę zadania (`README.md`) z celem, krokami, poziomami i listą zaliczenia. Karty czytasz w serwisie GitHub. Strona Pages prowadzi do plików ćwiczeń (konwerter, wyszukiwanie, notatki).

## Sześć ćwiczeń

W planie zajęć 90 minut to 2 godziny, a 45 minut to 1 godzina. Ćwiczenia 3 i 6 mają dwa spotkania: 90 minut i 45 minut.

W ćwiczeniach 1–5 poziom 0 jest podstawą zaliczenia. Poziomy 1 i 2 poszerzają pracę, gdy zostaje czas. W ćwiczeniu 6 mini-projekt to pełny rozbiór, opublikowana strona i obrona. Zrobiony poziom widać po plikach i po liście na karcie zadania.

| Nr | Ćwiczenie | Czas | Co dokładasz do repozytorium | Poziom 0 | Poziom 1 | Poziom 2 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | [Bity](cw1-bity/README.md) | 90 min | pierwszy commit w przeglądarce, konwerter bitów i hex, wpis w `AI_LOG.md` | wypełnij szablon i sprawdź przykłady | zmodyfikuj konwerter | dodaj własne testy |
| 2 | [Algorytmy](cw2-algorytmy/README.md) | 90 min | schemat blokowy Mermaid w karcie zadania, pomiary z `search.html` | przeczytaj schemat i opisz go | uruchom wyszukiwanie i zmierz kroki | znajdź błąd w kodzie od AI |
| 3 | [Komputer](cw3-komputer/README.md) | 90 + 45 min | `program.txt` i zrzut symulatora | uruchom gotowy program | napisz własny program | skróć program |
| 4 | [Po kliknięciu](cw4-po-kliknieciu/README.md) | 45 min | `trace.md`, zrzuty narzędzi przeglądarki, zapytanie do publicznego API | opisz ślad kliknięcia | własne zapytanie bez klucza | strona, która woła to API |
| 5 | [Turing](cw5-turing/README.md) | 45 min | opis maszyny, zrzut z [turingmachine.io](https://turingmachine.io/), wpis „czy maszyna od AI działa” | przeanalizuj maszynę | zbuduj ją w symulatorze | zepsuj jedną regułę i napraw |
| 6 | [Wszystko naraz](cw6-teardown/README.md) | 90 + 45 min | rozbiór w tym README, działające Pages, obrona; na zajęciach recenzja w trójkach i PR grupy | szkic rozbioru i publikacja strony | pełny rozbiór, trzy sprawdzone błędy AI, obrona | recenzja wg listy i PR do muzeum błędów |

## Zaliczenie

- **50%** — zadania bieżące: ćwiczenia i ślad w repozytorium, razem z `AI_LOG.md`.
- **50%** — mini-projekt: rozbiór aplikacji w tym README, opublikowana strona i obrona.
- **Obrona ustna jest obowiązkowa** (około 3 minut).
- **Deklaracja użycia AI jest obowiązkowa** — w `AI_LOG.md`, a przy pull requeście także w jego opisie.

Ramka obrony jest na karcie [ćwiczenia 6](cw6-teardown/README.md). Recenzja w grupach trzyosobowych odbywa się na zajęciach, według [listy kontrolnej](docs/recenzja-checklista.md). Grupa wysyła jeden, wspólnie sprawdzony błąd AI jako pull request do repozytorium `muzeum-bledow-ai` (adres poda prowadzący).

## Zasady bezpieczeństwa

Repozytorium i strona są publiczne. Traktuj je jak tablicę na korytarzu.

- Nie commituj kluczy API, haseł, tokenów, plików `.env` ani ciasteczek sesji.
- Nie umieszczaj danych osobowych: imienia i nazwiska, numeru albumu, e-maila, adresu, numeru PESEL, treści prywatnych wiadomości.
- Do zapytań sieciowych używaj publicznego API **bez klucza**. W ćwiczeniu 4 przykładem jest [Open-Meteo](https://open-meteo.com/).
- Jeden plik ma mieć poniżej **5 MB**.
- Na zrzucie ekranu ma nie być awatara konta, nagłówka `Authorization`, `Cookie` ani ciągu, który wygląda jak klucz. Plików HAR nie wgrywaj.
- Współrzędne miasta wystarczą. Nie wklejaj adresu domu i nie pobieraj dokładnej lokalizacji z przeglądarki.

## Mój teardown (ćwiczenie 6)

Tę sekcję uzupełniasz pod koniec semestru. Szkic możesz prowadzić w [`cw6-teardown/teardown.md`](cw6-teardown/teardown.md), a gotowy tekst wkleić tutaj. Opisu ćwiczeń powyżej nie usuwaj.

- Adres strony:
- Aplikacja:
- Pseudonim:

### Aplikacja

### Warstwy

#### UI

#### Logika

#### API

#### Dane

#### Infrastruktura

### Przepływ danych

### Ryzyka i prywatność

### Trzy błędy AI

### Źródła
