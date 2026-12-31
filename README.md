# CappyParentMeet – rozmowy z rodzicami

🌐 **Opis, zrzuty ekranu i wskazówki dla nauczycieli:** [CappyParentMeet na CappySoft.pl](https://cappysoft.pl/2026/12/25/cappyparentmeet/)

**Aplikacja: https://app.cappysoft.pl/CappyParentMeet/**

Narzędzie dla nauczyciela. Układa godziny indywidualnych rozmów z rodzicami, drukuje karteczki, mierzy czas rozmowy i zbiera ustalenia.

Otwórz `index.html` w przeglądarce. Nie trzeba niczego instalować ani zakładać konta. Aplikacja działa po polsku i po angielsku.

## Co jest w środku

- **Czas:** godziny spotkania, przerwy, długość rozmowy, liczba miejsc i rodzin.
- **Prośby:** „od”, „do”, „dokładnie o”, pierwszeństwo, rodzeństwo w innej klasie, punkty do rozmowy.
- **Grafik:** program znajduje układ, w którym jak najwięcej rodzin dostaje pasującą godzinę. Gdy brakuje miejsc, pokazuje, kto został bez godziny i co zmienić. Rozmowy można przeciągać; przesunięte są przypięte.
- **Karteczki:** 8 na stronie A4, a także teksty do e-dziennika i plan dla nauczyciela.
- **Rozmowy:** zegar, punkty, notatki, ustalenia z terminem, opóźnienie i podpowiedź, jak je nadrobić.
- **Ustalenia:** lista do zrobienia, obecność rodziców, wydruk i CSV.

## Dane

Wszystko zostaje w przeglądarce nauczyciela. Kopię można zapisać w pliku z hasłem. Karteczki i teksty zawierają tylko imię, godzinę i salę. Notatki można usunąć jednym przyciskiem, a ustalenia zostają.

## Testy

    node tools/test.js
    node tools/przegladarka.js

Drugi wymaga Chrome. `node tools/ogladanie.js` zapisuje zrzuty ekranów w `tools/out`.

Licencja MIT. © 2026 [CappySoft.pl](https://cappysoft.pl/)

## Program na Windows, macOS i Linux

Gotowe wersje, które działają bez internetu i przeglądarki, są w [wydaniach](https://github.com/thecappiestsoft/CappyParentMeet/releases/latest). Nie mają płatnego podpisu, więc przy pierwszym uruchomieniu system pokaże ostrzeżenie.

Buduje je GitHub Actions z folderu [`desktop/`](desktop): podnieś wersję w `desktop/package.json`, scal zmianę i dodaj tag z tym samym numerem, np. `v1.0.1`. Paczki trafią do szkicu wydania.
