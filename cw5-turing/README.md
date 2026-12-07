# Ćwiczenie 5. Turing

Czas: **45 minut** (jedna godzina lekcyjna).

## Cel

Złożyć albo wczytać maszynę Turinga w symulatorze w przeglądarce i odpowiedzieć na jedno pytanie: **AI zaprojektowała maszynę — czy ona działa?**

Symulator: [turingmachine.io](https://turingmachine.io/). Otwierasz go w przeglądarce. Nic nie instalujesz.

Wybierz zadanie, które umiesz sprawdzić ręcznie na krótkiej taśmie. Na przykład: zamiana zer na jedynki albo odpowiedź, czy na taśmie jest choć jeden znak `1`. To tylko przykłady zadań, nie gotowe maszyny z symulatora.

Nie dopisuj w pliku tabeli przejść „z pamięci”, jeśli nie przeklikałeś tych przejść w symulatorze.

## Poziomy

| Poziom | Co robisz |
| --- | --- |
| 0 | Analizujesz maszynę: taśma początkowa, oczekiwany koniec, kilka kroków w symulatorze, werdykt w dzienniku. |
| 1 | Budujesz tę maszynę w symulatorze tak, żeby przyjęty przykład przeszedł. |
| 2 | Psujesz jedną regułę, pokazujesz zły wynik, naprawiasz i pokazujesz dobry. |

Każdy poziom korzysta z maszyny, którą zaproponowała AI albo którą AI pomagała poprawić. Wpis w [`../AI_LOG.md`](../AI_LOG.md) jest częścią ćwiczenia, nie dodatkiem.

## Kroki w przeglądarce

1. Wymyśl krótkie zadanie i jeden przykład taśmy, którego wynik znasz bez symulatora.
2. Poproś AI o maszynę do tego zadania. Poproś o opis, który da się przenieść do [turingmachine.io](https://turingmachine.io/) (stany i przejścia).
3. Otwórz symulator i przejdź kilka kroków na swoim przykładzie (poziom 0). Na poziomie 1 doprowadź przykład do oczekiwanego końca.
4. Skopiuj do [`maszyna.md`](maszyna.md) opis z symulatora, nie z czatu, jeśli te dwa opisy się rozjechały. W dzienniku zostanie ślad, co AI powiedziała i co z tego zostało po sprawdzeniu.
5. Zrób zrzut symulatora po przebiegu. Wgraj go do [`screenshots`](screenshots/) jako `maszyna.png`. Przytnij wszystko, co wygląda jak konto albo e-mail.
6. Uzupełnij werdykt: `OK`, `błąd AI` albo `błąd w moim opisie`.
7. Zapisz commit, na przykład: `Ćwiczenie 5: sprawdzam maszynę od AI na taśmie 1101`.

### Poziom 2 — zepsuj i napraw

Zmień **jedną** regułę tak, żeby ten sam przykład przestał dochodzić do oczekiwanego końca. Zapisz w `maszyna.md`, co zmieniłeś i jaki wynik to dało. Potem przywróć regułę i zapisz wynik po naprawie. Dwa zrzuty mogą nazywać się `zepsuta.png` i `naprawiona.png`.

## Co commitować

- `cw5-turing/maszyna.md`,
- `cw5-turing/screenshots/maszyna.png`,
- `AI_LOG.md` — wiersz z werdyktem, czy maszyna od AI działa.

## Lista zaliczenia

- [ ] Jest zadanie maszyny i przykład, który umiem sprawdzić ręcznie
- [ ] W pliku jest opis skopiowany z symulatora oraz werdykt OK / błąd AI / błąd w moim opisie
- [ ] W `AI_LOG.md` jest prompt, skrót odpowiedzi i sposób sprawdzenia
- [ ] Jest zrzut z turingmachine.io bez danych osobowych
- [ ] Poziom 1 (jeśli robiony): przykład dochodzi w symulatorze do oczekiwanego końca
- [ ] Poziom 2 (jeśli robiony): widać, co zepsułem i jak wygląda wynik po naprawie
