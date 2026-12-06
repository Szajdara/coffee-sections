<div align="center">

# ☕ Aroma Roast — Rzemieślnicza Palarnia Kawy Specialty

**Nowoczesna strona landingowa w stylistyce dark-roast & caramel, zbudowana w oparciu o nieregularną siatkę CSS Grid (`subgrid`), wielokątne maski `clip-path`, filtr SVG zaokrąglający narożniki oraz płynne animacje przewijania.**

![HTML5](https://img.shields.io/badge/HTML5-2b1d14?style=for-the-badge&logo=html5&logoColor=d98e5b)
![CSS3 Grid & Subgrid](https://img.shields.io/badge/CSS3_Grid_%26_Subgrid-2b1d14?style=for-the-badge&logo=css3&logoColor=e6ccb2)
![SVG Gooey Filter](https://img.shields.io/badge/SVG_Gooey_Filter-3d281c?style=for-the-badge&logo=svg&logoColor=d98e5b)
![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-2b1d14?style=for-the-badge&logo=javascript&logoColor=c87d4b)

</div>

---

## ✨ O projekcie

**Aroma Roast** to jednoplikowy projekt frontendowy prezentujący rzemieślniczą palarnię kawy specialty. Centralnym punktem strony jest złożona kompozycja bento oparta na siatce **CSS Grid + `subgrid`**, w której skośne wielokąty tworzą organiczną układankę z dzielonym wideo w tle i wyciętym kubkiem wystającym w efekcie **3D pop-out** ponad obrys kafelka.

---

## 🚀 Kluczowe efekty i rozwiązania techniczne

- **Pełnoekranowy ekran powitalny (`100vh`) + wysuwany pasek nawigacji (`scroll-spy`)**
  Po wejściu na stronę widoczny jest wyłącznie klimatyczny nagłówek powitalny. Dopiero po przewinięciu poza sekcję startową z góry płynnie wysuwa się przypięty pasek z logo, nawigacją segmentową i przyciskiem CTA, a aktywna zakładka przełącza się automatycznie wraz z przewijaną sekcją.

- **Układ Bento na `CSS Grid` + `subgrid` z filtrem SVG `#round`**
  Wszystkie główne kafelki korzystają z wielokątnych masek `clip-path: polygon(...)` osadzonych na wspólnym `subgrid` wewnątrz `.bento-group`, na którym nałożono filtr SVG (`feGaussianBlur` + `feColorMatrix`) nadający ostrym cięciom wielokątów płynne, organiczne zaokrąglenia.

- **Jednolity film podzielony między sekcje (`.img1` i `.img2`)**
  To samo nagranie parzenia espresso wyświetla się jednocześnie w górnym i dolnym wielokącie jako jeden spójny kadr — górna część maszyny znajduje się w sekcji `.img1`, a dolna z dzbankiem bezpośrednio pod nią w `.img2`. Lekki skrypt w JavaScript dba o ciągłą synchronizację klatek obu warstw `<video>`.

- **Efekt 3D Pop-Out (`kubek.png`)**
  Wycięty z tła kubek został wyprowadzony na osobną warstwę ponad filtrem `#round` i `clip-path` kafelka `.product`, idealnie wyrównany piksel w piksel z bazowym zdjęciem, z miękkim cieniem `drop-shadow` i zanikającą dolną maską `mask-image`.

- **Sekcje tematyczne poniżej siatki**
  - **`#ziarna` (Kolekcja kaw specialty)** — 3 karty kaw (`Etiopia Yirgacheffe`, `Crema Gold Blend`, `Kolumbia Supremo`) z animowanymi paskami intensywności i subtelną poświatą przy najechaniu.
  - **`#onas` (Rzemiosło palarni)** — 3 etapy wypału połączone rysującą się przy przewijaniu linią (`.process-line`) oraz pasek statystyk z animowanym odliczaniem liczb (`100%`, `18 min`, `9 bar`).
  - **`#wizyta` (Degustacja w palarni)** — sekcja zaproszenia na piątkowe cuppingi z interaktywnym przyciskiem rezerwacji i wysuwanym powiadomieniem typu toast (`#toast-msg`).

- **Płynne animacje kinowe (`cubic-bezier(0.16, 1, 0.3, 1)`)**
  Kaskadowe pojawianie się elementów sterowane przez `IntersectionObserver` oraz autorska funkcja `smoothScrollTo` z krzywą `easeInOutCubic`.

---

## 📁 Struktura plików

| Plik | Opis |
| :--- | :--- |
| [`ćw1.html`](ćw1.html) | Główny dokument HTML zawierający pełne style CSS oraz skrypty JS |
| [`3770060-hd_1920_1080_25fps.mp4`](3770060-hd_1920_1080_25fps.mp4) | Zapętlony film ekspresu ciśnieniowego dzielony między sekcje `.img1` i `.img2` |
| [`kubek.png`](kubek.png) | Przezroczysta wycinka kubka tworząca efekt 3D pop-out ponad kafelkiem produktu |
| [`pexels-didsss-6253935.jpg`](pexels-didsss-6253935.jpg) | Bazowe zdjęcie kawy z gęstą cremą w sekcji `.product` |
| [`pexels-viktoria-alipatova-1083711-2668498.jpg`](pexels-viktoria-alipatova-1083711-2668498.jpg) | Zdjęcie ekstrakcji espresso w miniaturze sekcji hero (`.thumb`) |

---

## ▶️ Uruchomienie lokalne

Projekt nie wymaga budowania ani żadnych zależności zewnętrznych:

1. Sklonuj repozytorium:
   ```bash
   git clone https://github.com/Szajdara/coffee-sections.git
   cd coffee-sections
   ```
2. Otwórz plik [`ćw1.html`](ćw1.html) bezpośrednio w przeglądarce lub uruchom prosty serwer lokalny:
   ```bash
   python -m http.server 8080
   ```
   a następnie przejdź pod adres `http://localhost:8080/ćw1.html`.

---

## 🎨 Źródła i licencje (Credits)

- **Zdjęcia i wideo**: materiały z serwisu [Pexels](https://www.pexels.com/) (m.in. autorstwa *Viktoria Alipatova* oraz *didsss*).
- **Komponenty UI (MIT License)** z serwisu [Uiverse.io](https://uiverse.io/):
  - Nawigacja segmentowa: [`WhiteNervosa/wicked-deer-90`](https://uiverse.io/WhiteNervosa/wicked-deer-90) — *MIT License, Copyright (c) WhiteNervosa*
  - Przycisk CTA `Zamów kawę`: [`cssbuttons-io/wonderful-baboon-62`](https://uiverse.io/cssbuttons-io/wonderful-baboon-62) — *MIT License, Copyright (c) cssbuttons-io*
