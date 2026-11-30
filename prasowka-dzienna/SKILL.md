---
name: "prasowka-dzienna"
description: "Codzienna prasówka po polsku w HTML na Kindle: do 10 newsów z ostatnich 24 h z kategorii Apple, technologie, AI, gry, nauka, piłka nożna i inne pozytywne wydarzenia."
---

# Prasówka dzienna

Tworzy codzienną gazetę w języku polskim jako jeden plik HTML, który dobrze wygląda w przeglądarce i nadaje się do wysłania na Kindle („Send to Kindle”).

## Zakres czasowy i liczba newsów

- Stały zakres: ostatnie 24 godziny przed wydaniem. Nie rozszerzaj okna, żeby uzupełnić braki.
- Jeśli użytkownik poda inny zakres (np. „z ostatnich 5 dni”), użyj jego zakresu.
- W każdej kategorii **maksymalnie 10 newsów**. Mniej jest w porządku: wybieraj tylko naprawdę istotne wydarzenia, bez dopychania na siłę.
- Jeśli w danej kategorii nie ma żadnej istotnej wiadomości, pomiń tę kategorię w całym wydaniu (w spisie treści, w Short news i w Full news).
- Zawsze ustal bieżącą datę i używaj jej w zapytaniach wyszukiwania.
- Temat, który zaczął się wcześniej, może trafić do wydania tylko wtedy, gdy w ciągu ostatnich 24 godzin pojawiły się nowe fakty. W artykule podaj dokładne daty.

## Kategorie (zawsze w tej kolejności)

1. **Apple** – wyłącznie Apple z Cupertino: produkty, systemy (iOS, macOS, watchOS, visionOS), App Store i polityka wobec deweloperów, wyniki finansowe, spory prawne, regulacje dotyczące Apple, przecieki z wiarygodnych źródeł (np. Bloomberg/Mark Gurman, 9to5Mac, MacRumors). Przecieki i plotki wyraźnie oznaczaj jako nieoficjalne.
2. **Nowe technologie** – Big Tech, półprzewodniki, chmura, sprzęt, rynek i prawo technologiczne. Wiadomości o Apple trafiają do kategorii Apple.
3. **Sztuczna inteligencja** – modele, badania, narzędzia dla deweloperów i agentów, regulacje AI.
4. **Gry wideo** – premiery, sprzedaż, branża, zapowiedzi; polskie studia (CD Projekt, Techland, 11 bit itd.), gdy mają realne newsy.
5. **Nauka** – odkrycia, badania, kosmos, medycyna, matematyka.
6. **Piłka nożna** – tylko te rozgrywki:
   - ligi: angielska Premier League, hiszpańska La Liga, polska PKO BP Ekstraklasa, włoska Serie A;
   - puchary europejskie: Liga Mistrzów, Liga Europy, Liga Konferencji (i Superpuchar UEFA);
   - reprezentacje: mecze i zgrupowania reprezentacji narodowych, eliminacje i turnieje (MŚ, Euro, Liga Narodów), ze szczególnym uwzględnieniem reprezentacji Polski.
   Wyniki, strzelców i minuty goli zawsze sprawdzaj w co najmniej jednym źródle meczowym (np. ESPN, Sky Sports, FotMob, uefa.com, ekstraklasa.org, legaseriea.it, laczynaspilka.pl).
7. **Inne** – inne ważne wydarzenia ze świata, wyłącznie **pozytywne lub neutralne**, które dają dobrą energię: przełomy, rekordy, sukcesy, kultura, sport poza piłką, ochrona przyrody, ciekawe inicjatywy, dobre wiadomości dla ludzi. **Nie umieszczaj** wojen, konfliktów, zamachów, katastrof, wypadków, przestępstw, śmierci i tragedii, kryzysów, sporów politycznych ani innych przygnębiających tematów.

## Research

- Używaj WebSearch (tryb extended przy świeżych wiadomościach) i WebFetch. Szukaj osobno dla każdej kategorii, a w piłce osobno dla każdej ligi, pucharów i reprezentacji.
- Do każdego artykułu zbierz konkretne fakty z co najmniej jednego, najlepiej dwóch źródeł: kto, co, kiedy, liczby, kontekst.
- Preferuj źródła pierwotne (komunikaty firm, newsroom Apple, ESA/NASA, czasopisma naukowe, oficjalne strony lig i UEFA) przed agregatorami.
- Sprawdzaj daty publikacji i odrzucaj stare teksty, które wyszukiwarka pokazuje jako nowe (republikacje).
- Nie wymyślaj faktów. Jeśli czegoś nie udało się potwierdzić, pomiń szczegół albo napisz o niepewności.

## Pisanie

- Wszystko po polsku, niezależnie od języka źródeł. Źródła obcojęzyczne tłumacz treściowo.
- Nie kopiuj artykułów źródłowych dosłownie. Każdy tekst pisz od nowa własnymi słowami na podstawie faktów; cytaty najwyżej pojedyncze i krótkie.
- **Short news**: 2–3 zdania na wydarzenie, z najważniejszymi faktami i liczbami.
- **Full news**: pełny artykuł 250–400 słów: lead, szczegóły, kontekst, znaczenie. Na górze kicker (dział · temat) i linia meta (miejsce/źródło · data).
- Pod każdym pełnym artykułem lista „Źródła:” z linkami do faktycznie użytych stron.
- Bez wprowadzenia, bez akapitów o tym, jak powstała gazeta, bez podtytułu pod nagłówkiem „Short news”.

## Struktura pliku HTML

Kolejność elementów:

1. Nagłówek (masthead): data wydania, tytuł „PRASÓWKA”, podtytuł z listą kategorii obecnych w wydaniu, zakres dat.
2. Spis treści (id="toc") – **tylko Short news** i jego kategorie w ustalonej kolejności (linki do #s-apple, #s-tech, #s-ai, #s-gry, #s-nauka, #s-pilka, #s-inne). Pełnych artykułów nie umieszczaj w spisie.
3. Sekcja Short news (id="short"): nagłówki kategorii i streszczenia; tytuł każdego streszczenia jest linkiem do pełnego artykułu.
4. Sekcja Full news: każda kategoria od nowej strony, w tej samej kolejności. Identyfikatory artykułów: ap1–ap10 (Apple), t1–t10 (technologie), a1–a10 (AI), g1–g10 (gry), n1–n10 (nauka), p1–p10 (piłka), i1–i10 (inne). Pod każdym artykułem link „↑ Spis treści” do #toc.
5. Stopka z datą wydania i linkiem „↑ Na początek”.

Wymagania Kindle: brak JavaScriptu, obrazków i zewnętrznych czcionek; prosty CSS; podziały stron przez `page-break-before: always`; kodowanie UTF-8; `lang="pl"`.

Użyj tego CSS (bez zmian, chyba że użytkownik poprosi):

```css
body { font-family: Georgia, "Bookerly", "Times New Roman", serif; line-height: 1.55; color: #111; background: #fff; margin: 0 auto; padding: 1em 1.2em 3em; max-width: 42em; }
h1, h2, h3, h4 { font-family: Georgia, serif; line-height: 1.25; }
.masthead { text-align: center; border-bottom: 3px double #111; padding-bottom: 0.6em; margin-bottom: 1em; }
.masthead h1 { font-size: 2.3em; letter-spacing: 0.04em; margin: 0.2em 0 0.1em; }
.masthead .sub { font-style: italic; margin: 0; }
.masthead .date { font-variant: small-caps; letter-spacing: 0.08em; margin: 0.4em 0 0; }
h2.section { font-size: 1.6em; border-bottom: 1px solid #111; padding-bottom: 0.2em; margin-top: 1.4em; }
h2.part { font-size: 1.9em; text-align: center; margin-top: 0.5em; border-bottom: 3px double #111; padding-bottom: 0.3em; }
h3 { font-size: 1.25em; margin-bottom: 0.3em; }
p { margin: 0.5em 0; text-align: justify; }
.kicker { font-variant: small-caps; letter-spacing: 0.06em; font-size: 0.9em; margin-bottom: 0; }
.meta { font-style: italic; font-size: 0.9em; margin-top: 0; }
.short { margin: 0.4em 0 1em; }
.toc ol { padding-left: 1.4em; }
.toc li { margin: 0.15em 0; }
.toc > ol > li { margin-top: 0.6em; font-weight: bold; }
.toc > ol > li ol li { font-weight: normal; }
.sources { font-size: 0.85em; margin-top: 0.6em; }
.sources ul { padding-left: 1.2em; margin: 0.2em 0; }
.back { font-size: 0.85em; text-align: right; margin-top: 0.4em; }
hr { border: 0; border-top: 1px solid #999; margin: 1.6em 0; }
a { color: #111; }
.pb { page-break-before: always; break-before: page; }
article { margin-bottom: 1.4em; }
```

Szablon pojedynczego streszczenia:

```html
<p class="short"><b><a href="#ap1">Tytuł wydarzenia.</a></b> Dwa–trzy zdania streszczenia.</p>
```

Szablon pełnego artykułu:

```html
<article id="ap1">
<p class="kicker">Dział · Temat</p>
<h3>Tytuł</h3>
<p class="meta">Miejsce / źródło · data</p>
<p>…treść…</p>
<div class="sources"><b>Źródła:</b><ul><li><a href="URL">Tytuł źródła</a></li></ul></div>
<p class="back"><a href="#toc">↑ Spis treści</a></p>
</article>
<hr>
```

## Kontrola przed wysłaniem

Uruchom krótki skrypt w Pythonie, który sprawdza:
- w żadnej kategorii nie ma więcej niż 10 artykułów,
- liczba streszczeń (`class="short"`) równa się liczbie artykułów (`<article id=`),
- każdy `href="#…"` ma odpowiadające `id`, a w spisie treści nie ma linków do pustych kategorii,
- kategorie występują w kolejności: Apple, Nowe technologie, AI, Gry wideo, Nauka, Piłka nożna, Inne,
- poprawne domknięcie tagów (html.parser).

Przejrzyj też kategorię Inne i usuń każdy news o negatywnym wydźwięku.

Popraw wszystkie problemy, zanim wyślesz plik.

## Dostarczenie

- Nazwa pliku: `prasowka-RRRR-MM-DD.html` (data wydania).
- Wyślij plik przez SendUserFile (display: attach). Jeśli to narzędzie jest niedostępne, zapisz plik w katalogu roboczym i podaj pełną ścieżkę albo link do pobrania.
- W odpowiedzi 2–4 zdania: ile newsów jest w wydaniu, które kategorie pominięto z braku wiadomości i ewentualne zastrzeżenia (np. szacunki zamiast oficjalnych danych, artykuł oparty na agregatorze). Bez powtarzania treści gazety.
- Gdy skill działa w zaplanowanym zadaniu (bez użytkownika), nie zadawaj pytań: przyjmij domyślne ustawienia i wyślij plik.
