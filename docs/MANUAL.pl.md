# M-POWERPLAY-FX: instrukcja krok po kroku

<b>Wybierz język:</b> &nbsp;<a href="MANUAL.md">English</a> &nbsp;|&nbsp; <a href="NAVOD.md">Čeština</a> &nbsp;|&nbsp; <a href="MANUAL.es.md">Español</a> &nbsp;|&nbsp; <a href="MANUAL.de.md">Deutsch</a> &nbsp;|&nbsp; <a href="MANUAL.fr.md">Français</a> &nbsp;|&nbsp; <b>Polski</b> &nbsp;|&nbsp; <a href="MANUAL.zh.md">中文</a>

> [!NOTE]
> **[Przewodnik w przeglądarce](https://theberwin.github.io/M-POWERPLAY-FX/?lang=pl)** prowadzi przez wszystkie kroki, a w **[demo](https://theberwin.github.io/M-POWERPLAY-FX/demo.html?lang=pl)** wypróbujesz całe menu. Tu są szczegóły. **Wersja 1.1.1 działa na prawdziwym białym PowerPlayu.** Wersja 1.2.0 przeszła wszystkie testy w emulatorze, próba na urządzeniu dopiero przed nią.

> [!WARNING]
> Zmieniony firmware może uszkodzić urządzenie. Robisz to na własne ryzyko. Projekt nie jest związany z firmą ImmersionRC.
> **Przede wszystkim nie pomijaj kroku 2 (kopia zapasowa).**

---

1. [Czego potrzebujesz](#s1)
2. [Kopia zapasowa PowerPlaya (najważniejszy krok)](#s2)
3. [Sprawdzenie, czy to dla twojego PowerPlaya](#s3)
4. [Tworzenie zmienionego firmware](#s4)
5. [Instalacja i obsługa](#s5)
6. [Powrót do stanu oryginalnego](#s6)
7. [Gdy coś nie działa](#s7)
8. [Dodatek: formatowanie karty w FAT32](#s8)

---

<a id="s1"></a>

## 1. Czego potrzebujesz

| Co | Dlaczego |
|---|---|
| **PowerPlay, który ma w menu `0002.0032.0001`** | Biały działa. Czarny z tą samą linijką też powinien, ale **nie jest to sprawdzone**, bo go nie mam. Czarny SE (`RS_M860`) i ten z HDMI (`RS_M860_HDMI`) **nie są jeszcze obsługiwane**, mają inny układ i ten plik by je zniszczył. Jeśli masz ten model i chcesz to wypróbować, odezwij się. Wyślę kod źródłowy ([Kontakt na GitHubie](https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=other_model.md)). |
| **Firmware v2.0032.01 w PowerPlayu** | Sprawdzisz w oryginalnym menu: **General → Firmware Version**. |
| **Oryginalny `powerplay.bin` v2.0032.01** | Z niego powstaje zmieniony firmware. [Pobierz go od producenta](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544) albo użyj tego, który już masz. |
| **Karta microSD 32 GB lub mniejsza** | Musi być w **FAT32**. Formatowanie ją kasuje, więc nie trzymaj na niej nic ważnego. |
| **Czytnik kart SD** | Do kopiowania plików. |
| **Ładowarka lub naładowana bateria** | Podczas aktualizacji nie może zabraknąć zasilania. |
| **Przewodnik** | W [przeglądarce](https://theberwin.github.io/M-POWERPLAY-FX/?lang=pl), każdej, także w telefonie. |

> [!TIP]
> W Windows włącz rozszerzenia plików: w Eksploratorze **Wyświetl → Pokaż → Rozszerzenia nazw plików**. Inaczej plik może nazywać się `DumpNor2SD.bin.txt`, a ty tego nie zauważysz.

---

<a id="s2"></a>

## 2. Kopia zapasowa PowerPlaya (najważniejszy krok)

PowerPlay ma ukrytą funkcję, która kopiuje **całą swoją pamięć** na kartę SD. Nic nie jest zapisywane w urządzeniu, jest tylko odczytywane. Ta kopia to twoje zabezpieczenie.

### 2.1 Przygotuj kartę

1. Karta musi mieć FAT32 ([dodatek](#s8)). Jeśli już ma, `DCIM` (filmy) i `IndexData.txt` (numer ostatniego filmu) mogą zostać. Nic więcej, zwłaszcza żaden `powerplay.bin`.
2. Na karcie **nie może** być pliku `powerplay.bin`, bo zamiast kopii ruszy aktualizacja.

### 2.2 Utwórz pusty plik `DumpNor2SD.bin`

Przewodnik może zapisać ten plik za ciebie. Ręcznie: musi leżeć bezpośrednio na karcie, nie w folderze, i nazywać się **dokładnie** `DumpNor2SD.bin`.

**Windows**
1. Otwórz kartę w Eksploratorze.
2. Kliknij prawym przyciskiem w puste miejsce, **Nowy → Dokument tekstowy**.
3. Zmień nazwę na `DumpNor2SD.bin` i potwierdź zmianę rozszerzenia przyciskiem **Tak**.
4. Sprawdź, czy **nie** nazywa się `DumpNor2SD.bin.txt`.

**macOS**
1. Otwórz **Terminal** (Cmd + spacja, wpisz Terminal).
2. Wpisz `touch ` ze spacją, przeciągnij ikonę karty do okna, dopisz `/DumpNor2SD.bin` i naciśnij Enter. Wygląda to tak:
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. Sprawdź w Finderze, czy na karcie jest `DumpNor2SD.bin` o rozmiarze 0 bajtów.

### 2.3 Zrób kopię

1. Bezpiecznie wysuń kartę.
2. Przy **wyłączonym** PowerPlayu włóż kartę.
3. Podłącz ładowarkę lub naładowaną baterię.
4. **Włącz PowerPlaya.** Zacznie kopiować pamięć na kartę.
5. **Odczekaj co najmniej 2 minuty** i niczego nie dotykaj. Po chwili ekran pokaże, że zrzut (dump) się udał.
6. Ekran **tak już zostanie** (zielona litera D), a PowerPlaya **nie da się wyłączyć przyciskiem**. To normalne.
7. **Uwaga: wyjmij baterię dopiero, gdy kopia jest gotowa**, czyli gdy na ekranie widać Dump NOR to SD OK. Wcześniej niczego nie dotykaj. Potem **odłącz ładowarkę, wyjmij baterię** i kartę.

### 2.4 Zachowaj kopię

1. Włóż kartę do komputera.
2. `DumpNor2SD.bin` musi mieć teraz dokładnie **8 388 608 bajtów** (8 MB). Jeśli ma 0 bajtów, kopia się nie wykonała ([rozdział 7](#s7)).
3. **Skopiuj go w dwa różne miejsca**, na przykład na komputer i do chmury albo na pendrive.
4. **Usuń `DumpNor2SD.bin` z karty.** Inaczej PowerPlay przy każdym starcie zrobi kopię i się zatrzyma.

---

<a id="s3"></a>

## 3. Sprawdzenie, czy to dla twojego PowerPlaya

1. Otwórz przewodnik i przejdź do kroku sprawdzania kopii.
2. Przeciągnij swoją kopię do pola.

| Wynik | Co robić |
|---|---|
| **Pasuje** | Możesz iść dalej. |
| **Nie pasuje** | **Stop. Niczego nie wgrywaj.** Twój PowerPlay ma inny firmware albo inny sprzęt. |

3. Od razu zapisz swoją drogę powrotną przyciskiem poniżej. Dostaniesz `powerplay-original.bin`, który przywraca PowerPlaya **dokładnie do dzisiejszego stanu**, razem z ustawieniami. Trzymaj go przy kopii.

---

<a id="s4"></a>

## 4. Tworzenie zmienionego firmware

1. Krok z oryginalnym firmware: przeciągnij oryginalny `powerplay.bin` v2.0032.01. Jeśli strona powie, że to inny plik, masz inną wersję albo już zmieniony. Jeśli pobieranie nie działa, kliknij **Użyj kopii**: kopia z rozdziału 2 zawiera ten sam firmware i przewodnik weźmie go stamtąd.
2. Krok **Język menu**: angielski jest od początku. Każdy z dziesięciu pozostałych języków można dodać lub usunąć, angielski też, jeśli zostaje inny. Poniżej wybiera się język po włączeniu, używa go także napis na dole ekranu startowego.
2. Krok **Tytuły**: pięć miejsc, tych samych co w PowerPlayu. *Tytuły 1* są w języku menu, *Tytuły 2* po angielsku, a *Tytuły 3* są puste na twoje 15 linijek. Każdą linijkę i język możesz zmienić i wybierasz czcionkę. Ostatnie dwa miejsca są na naklejki: kliknięcie włącza lub wyłącza każdą z 70. Miejsce na film startowy jest zawsze zarezerwowane.
3. W kroku **Tworzenie** przycisk **Ekran startowy** otwiera część opcjonalną: co pojawia się po włączeniu. Bez zmian jest to pokaz z laserem. Zamiast niego można wstawić własny obraz lub wideo. Wideo może mieć 3 sekundy: ramkę przesuwa się na wybrany fragment i ustawia długość. Przewodnik sam dopasuje je do pamięci, najlepiej wyglądają krótkie i spokojne ujęcia.
4. Ostatni krok: jedno kliknięcie i zapisuje się nowy `powerplay.bin`.

> [!NOTE]
> Przewodnik działa tylko w twojej przeglądarce, nic nie jest wysyłane.

---

<a id="s5"></a>

## 5. Instalacja i obsługa

### 5.1 Przygotowanie

1. **Masz za sobą rozdziały 2 i 3?** Kopia w dwóch miejscach i sprawdzenie mówi, że pasuje? Jeśli nie, wróć.
2. **Naładuj do pełna** PowerPlaya i zostaw podłączoną ładowarkę.
3. Karta musi mieć FAT32. Karty, która już działa w PowerPlayu, nie trzeba formatować.
4. Skopiuj na kartę zmieniony `powerplay.bin`. `DCIM` i `IndexData.txt` mogą zostać, nic nie trzeba kasować. Na karcie może być tylko jeden plik `.bin`:
   * bezpośrednio na kartę, nie do folderu,
   * z dokładną nazwą `powerplay.bin`,
   * **bez** `mcu.bin` i bez `DumpNor2SD.bin` na karcie.
5. Bezpiecznie wysuń kartę.

### 5.2 Wgrywanie

1. PowerPlay wyłączony, włóż kartę.
2. Włącz go. Ekran pokazuje *Write ARM Firmware* i pasek postępu.
3. **Podczas aktualizacji nic nie rób:** nie wyłączaj, nie wyjmuj karty, nie odłączaj zasilania. Poczekaj, aż urządzenie samo się uruchomi albo wyłączy (2 do 5 minut).
4. Potem sam się wyłącza. To normalne, włącz go ponownie.
5. PowerPlay sam usuwa `powerplay.bin` z karty. Jeśli plik nadal tam jest, usuń go, żeby aktualizacja się nie powtórzyła.

### 5.3 Co sprawdzić po instalacji

1. Czy PowerPlay się uruchamia i pokazuje obraz na żywo?
2. Po aktualizacji ustawienia wracają do domyślnych. Sprawdź **datę, godzinę i jakość wideo**.
3. Najpierw pojawia się pokaz startowy (każdy przycisk go pomija), potem obraz na żywo. W menu jest dziewięć ikon po lewej i wiersze obok. Jeśli otworzy się oryginalne niebieskie menu z wierszem **FX: ...**, efekty się nie wczytały i kamera działa jak oryginał. Wyślij mi proszę ten tekst.
4. **Twój język:** ustawiony jest ten z przewodnika. Możesz go zmienić w każdej chwili w ostatniej zakładce (koło zębate), wiersz **Language → Polski**.
5. Zacznij od czegoś lekkiego: *Efekt 1* → *Czarno-białe*. Nagraj krótki klip i odtwórz go. Potem próbuj innych.

### 5.4 Obsługa

| W obrazie na żywo | Co się stanie |
|---|---|
| Kółko w prawo | następny efekt |
| Kółko w lewo | poprzedni efekt |
| Przytrzymaj kółko w prawo | mocniej |
| Przytrzymaj kółko w lewo | słabiej |
| Przytrzymanie kółka zaraz po włączeniu | start bez zapamiętanych efektów |

* Nazwa efektu pojawia się na chwilę na ekranie, nie trafia do nagrania.
* Efekty, kolory, ramki, tytuły, zakłócenia i początki klipów widać **na ekranie i w nagraniu**. Histogram, poziom dźwięku, ikony, REC, czas i informacja o szybkości tylko na ekranie.
* **Kółko poza menu.** *Ogólne* → *Kółko poza menu*. Wszystko jest na osobnej stronie, otwiera ją OK w tym wierszu. *Efekt 1*: obrót przechodzi przez efekty, przytrzymanie zmienia siłę. *Efekty na kółku* określa które, *Kolejność* czy idą po kolei, czy losowo. *Makra*: obrót w lewo, obrót w prawo, przytrzymanie w lewo i przytrzymanie w prawo uruchamiają po jednym wybranym efekcie, ten sam ruch go wyłącza. *Wył.*: kółko nic tam nie robi. To funkcja eksperymentalna i może nie działać na każdym urządzeniu.
* **Ustawienia urządzenia zostają zawsze:** język, kolory, ikony, dźwięki, mikrofon, bitrate i tak dalej.
* **Przy efektach decydujesz sam:** *Ogólne* → *Pamiętaj efekty*.
  * **Wyłączone** (domyślnie): każdy start zaczyna się od czystego obrazu.
  * **Włączone**: efekty, kolory obrazu, ramka i tytuł wracają około trzech sekund po włączeniu. Wyłączaj przyciskiem. Jeśli wyjmiesz baterię, zapisane będzie tylko to, co ustawiłeś w menu.
* Jeśli zapamiętany efekt sprawia kłopoty, **przytrzymaj kółko zaraz po włączeniu**, a uruchomi się bez niego.

### 5.5 Menu

<img src="img/pl/walk.webp" width="480" alt="Menu">

| Przycisk | Co robi |
|---|---|
| Kółko | następny wiersz. Po ostatnim jest następna zakładka |
| Naciśnięcie kółka | otwiera listę lub suwak, potwierdza wybór |
| Menu (wstecz) | z listy bez zmian, z wierszy do ikon, z ikon na zewnątrz |

Na liście **widzisz zmianę od razu w obrazie**, zanim ją potwierdzisz. Kropka pokazuje, co jest teraz ustawione. Menu otwiera się tam, gdzie skończyłeś. Kropka przy ikonie zakładki oznacza, że coś w niej jest włączone. Gdy wybierasz tytuł, jego styl albo miejsce, lista się skraca i ustępuje, więc widzisz tytuł.

**Suwaki** otwierają się jako pasek na dole, więc widzisz cały obraz. Kółko w prawo to więcej, w lewo mniej, naciśnij, aby potwierdzić, wstecz przywraca starą wartość.

**Ikony na obrazie.** Róg pokazuje, co jest włączone. Liczba od 1 do 5 na ikonie to numer efektu w menu. Wybierz róg albo je wyłącz: *Wyświetlacz* → *Ikony*.

**Ramki kamer, telefonu i telewizora** mają *Zoom ramki*: od całego urządzenia po samą ramkę wokół jego ekranu.

| Zakładka | Co w niej jest |
|---|---|
| **Pliki** | twoje filmy z podglądem: odtwórz, zablokuj, usuń. Oryginalny odtwarzacz, usuń wszystko, format, wolne miejsce |
| **Obraz** | kolory, jasność, kontrast, nasycenie, odcień od zielonego do fioletowego, winieta czarna lub biała, zoom. Czerwony przycisk na końcu przywraca wartości domyślne |
| **Efekty** | pięć miejsc obok siebie na pięć efektów jeden na drugim. Naciśnij miejsce, a pod nim rozwiną się efekt, styl i siła, wstecz je zamyka, a miejsce pokazuje ikonę. Pod nimi automatyczna zmiana i duży czerwony przycisk, który wyłącza wszystkie efekty |
| **Nakładki** | ramka i jej zoom, ekran telewizora na wszystkim, znaki na obrazie, losowe zakłócenia, początek i koniec klipu. Czerwony przycisk na końcu wyłącza wszystkie |
| **Tytuły** | pięć miejsc obok siebie: trzy tytuły ze stylem i miejscem, dwie naklejki z rozmiarem i miejscem. Wszystkie mogą być w filmie naraz. Czerwony przycisk je wyłącza |
| **Nagrywanie** | tryb, jakość, bitrate, klatki na sekundę (60, 30 NTSC, 50, 25 PAL, 24 kino lub własne od 1 do 60), bez skakania, długość klipu, timelapse. Bitrate i klatki liczą się od następnego nagrania |
| **Dźwięk** | nagrywanie dźwięku, mikrofon w dB, sygnał startu i końca, sygnał co kilka minut, który przypomina, że nadal trwa nagranie, dźwięk klawiszy |
| **Wyświetlacz** | ikony, histogram (także w RGB), poziom dźwięku w dB, miejsce na REC i czas nagrania, informacja o szybkości |
| **Ogólne** | znaczenie ikon, język, kolory i przezroczystość menu, podpowiedzi obok menu, kółko, pamiętaj efekty, pokaz startowy, automatyczne wyłączanie, zegar, wersja z kodem QR, wesprzyj mnie, reset |

**Pliki.** Najnowszy film jest na górze. Naciśnięcie kółka na filmie daje *Odtwórz*, *Zablokuj* i *Usuń*. Zablokowany film przetrwa *Usuń wszystko*. *Usuń wszystko* i *Formatuj SD* można potwierdzić dopiero po pięciu sekundach, potem pytanie pojawia się drugi raz. Pasek na dole pokazuje zapełnienie karty. Z odtwarzacza wraca się do listy.

**Sygnały.** Jeden oznacza start, dwa koniec. W zakładce *Dźwięk* dla każdego można wybrać jeden, dwa lub żaden i od razu go słychać. Rozlegają się przed początkiem i po końcu nagrania, więc nie ma ich w filmie. Inna długość, ton ani liczba nie są możliwe, PowerPlay zna tylko te dwa sygnały.

**Zakłócenia.** Cyfrowe błędy albo szum z taśmy pojawiają się same i za każdym razem wyglądają inaczej. *Jak często* sięga od kilku sekund do kilku minut, na przykład co 5 do 15 s, a *Jak mocne* to suwak.

**Histogram i poziom dźwięku.** Po lewej ciemne, po prawej jasne. Czerwony słupek na prawym końcu oznacza przepaloną biel, na lewym utraconą czerń. Poziom dźwięku ma skalę jak w kamerze: zielony jest dobry, żółty głośny, czerwony to za dużo. Wskaźnik może być na dole, na górze albo pionowo po lewej lub prawej i nigdy nie zasłania histogramu.

**Co znaczy ikona.** *Ogólne* → *Znaczenie ikon* pokazuje wszystkie ikony z nazwami w kolejności alfabetycznej. Przekreślone oko obok nagłówka *Wyświetlacz* mówi, że wszystko w tej zakładce jest tylko na ekranie, a nigdy w filmie.

**Klatki na sekundę.** O ich liczbie decyduje kamera: NTSC (Ameryka, Japonia) wysyła 60 na sekundę, PAL (Europa) 50. PowerPlay może nagrać wszystkie albo mniej, nigdy więcej. Najpłynniejsze są liczby twojej normy: 60 lub 30 w NTSC, 50 lub 25 w PAL. *Własna* otwiera suwak od 1 do 60: poniżej 24 plik zachowuje zwykłą liczbę klatek, więc otworzy go każdy odtwarzacz, a tylko obraz zmienia się tak rzadko, jak chcesz. Migania lamp nie da się tu usunąć, zależy ono od migawki kamery: w Europie używaj kamery PAL, w Ameryce NTSC.

**Bez skakania.** Kamera analogowa wysyła każdy obraz w dwóch połówkach, a jedna z nich powinna być o wiersz niżej. Oryginalny firmware pokazuje obie na tej samej wysokości i wszystko drży w górę i w dół. *Nagrywanie* → *Bez skakania* rozpoznaje połówki i przesuwa jedną na miejsce. Jest włączone od początku i dotyczy tylko 60 / 50 fps.

**Automatyczne wyłączanie.** *Ogólne* → *Auto wyłącz.*. Po wybranym czasie bez sygnału z kamery, bez dźwięku i bez przycisków PowerPlay sam się wyłącza. Szum bez kamery nie liczy się jako obraz. Ostrzega dziesięć sekund wcześniej i nigdy nie robi tego podczas nagrywania.

**Auto FX** pokazuje zawsze tylko jeden z efektów z miejsc 1 do 5 i sam go zmienia. *Odstęp*: stały czas od 1 do 60 sekund, losowy między *Od* a *Do* albo z każdym klipem. *Kolejność*: 1 do 5, 5 do 1 lub losowo. Puste miejsca są pomijane.

> [!TIP]
> Pięć efektów naraz to dużo pracy dla układu. Gdy nie nadąża, liczy mniej linii albo tylko co drugi obraz. **30 / 25 fps** daje mu dwa razy więcej czasu. *Wyświetlacz* → *Info szybkości* pokazuje, ile to kosztuje, wyślij mi proszę te liczby.

### 5.6 Co wypróbować

Dwanaście przepisów z ruchomymi obrazami znajdziesz na [stronie głównej](README.pl.md).

---

<a id="s6"></a>

## 6. Powrót do stanu oryginalnego

Obie możliwości wgrywa się dokładnie tak jak w rozdziale 5. Przewodnik ma na to stronę **Powrót do oryginału** pod ostatnim krokiem: upuść tam swoją kopię, a zapisze gotowy `powerplay.bin`.

| Plik | Wynik |
|---|---|
| **Oryginalny `powerplay.bin` v2.0032.01** | Wraca oryginalny firmware, ustawienia domyślne. |
| **`powerplay-original.bin` z rozdziału 3** | Dokładnie stan z chwili kopii, razem z ustawieniami. Przed kopiowaniem **zmień nazwę z powrotem na `powerplay.bin`**. |

1. Sformatuj kartę w FAT32.
2. Skopiuj na nią jeden z dwóch plików pod nazwą `powerplay.bin`.
3. PowerPlay w pełni naładowany i wyłączony, włóż kartę, włącz, poczekaj do końca.
4. PowerPlay sam usuwa `powerplay.bin` z karty. Jeśli plik nadal tam jest, usuń go, żeby aktualizacja się nie powtórzyła.

---

<a id="s7"></a>

## 7. Gdy coś nie działa

**`DumpNor2SD.bin` po kopii nadal ma 0 bajtów**
* Zła nazwa (na przykład `DumpNor2SD.bin.txt`) albo plik w folderze. Popraw i spróbuj ponownie.
* Karta nie jest w FAT32. Sformatuj ją ([dodatek](#s8)) i spróbuj ponownie.
* Na karcie był też `powerplay.bin`. Ma pierwszeństwo, usuń go.

**Po kopii PowerPlay stanął i nie reaguje**
* Tak ma być, przycisk teraz nie działa. Odłącz ładowarkę, wyjmij baterię, wyjmij kartę i usuń z niej `DumpNor2SD.bin`.

**Przewodnik mówi, że to inny plik**
* Inna wersja niż 2.0032.01 albo plik już przez kogoś zmieniony (na przykład INVIZ REPLAY). Potrzebujesz dokładnie oryginału v2.0032.01.

**Aktualizacja się nie zaczyna**
* Plik musi nazywać się dokładnie `powerplay.bin` i leżeć bezpośrednio na karcie.
* Karta musi być w FAT32. Spróbuj karty 32 GB lub mniejszej.

**PowerPlay nie przyjmuje `powerplay-original.bin`**
* Użyj zamiast niego oryginalnego `powerplay.bin` v2.0032.01 i ustaw wszystko ręcznie.

**Po instalacji otwiera się oryginalne menu**
* Jest w nim wiersz **FX: ...**? Przyślij mi proszę jego tekst.
* Sprawdź **General → Firmware Version** i powtórz instalację.

**Obraz się zacina, zamarza albo efekt sprawia kłopoty**
* Wyjmij baterię i włącz ponownie. Gdy *Pamiętaj efekty* jest włączone, przytrzymaj kółko zaraz po włączeniu.
* Napisz, który to był efekt i co pokazuje *Wyświetlacz* → *Info szybkości*.

**PowerPlay nie uruchamia się po instalacji (czarny ekran)**
1. **Nie panikuj i jeszcze niczego nie rozkręcaj.**
2. Wgraj oryginalny `powerplay.bin` (rozdział 6). Aktualizację z karty uruchamia obsługa karty, nie menu, więc może zadziałać, nawet gdy reszta nie działa.
3. Jeśli i to nie pomoże, zostaje zapisanie kopii bezpośrednio do układu pamięci programatorem (na przykład **CH341A** z klipsem **SOIC8**). Zapisuje się sam plik **`DumpNor2SD.bin`**, nie `powerplay.bin`. Trzeba otworzyć PowerPlaya i mieć trochę doświadczenia z elektroniką. Jeśli nie masz pewności, napisz do mnie na GitHubie.

**Nigdy**
* nie wyłączaj i nie wyjmuj karty podczas aktualizacji,
* nie umieszczaj na karcie pliku `mcu.bin`,
* nie wgrywaj tego do czarnego PowerPlaya SE ani Gen2 HDMI.

**Coś innego albo życzenie? Napisz do mnie na GitHubie, wystarczy kilka słów:**

<b><a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=problem.md">Zgłoś problem</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=effect_request.md">Poproś o efekt</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=test_report.md">Napisz, jak poszło</a></b>

---

<a id="s8"></a>

## 8. Dodatek: formatowanie karty w FAT32

> [!CAUTION]
> Formatowanie usuwa wszystko z karty. Najpierw skopiuj swoje nagrania.

**macOS**
1. Otwórz **Narzędzie dyskowe**.
2. **Widok → Pokaż wszystkie urządzenia**.
3. Po lewej wybierz **całą kartę** (najwyższą pozycję, nie wolumin pod nią).
4. **Wymaż**: Format **MS-DOS (FAT)**, Schemat **Główny rekord rozruchowy**, potwierdź **Wymaż**.

**Windows, karta 32 GB lub mniejsza**
1. W Eksploratorze kliknij kartę prawym przyciskiem, **Formatuj**.
2. System plików **FAT32**, zaznacz **Szybkie formatowanie**, **Rozpocznij**.

**Windows, większa karta**
* Windows proponuje dla niej tylko exFAT. Najprościej użyć karty 32 GB lub mniejszej, sformatować na Macu albo użyć narzędzia FAT32 innego producenta.

---

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="img/pl/kofi.svg" width="760" alt="ko-fi.com/martinfilip"></a></p>

<p align="center"><a href="https://github.com/TheBerwin/M-POWERPLAY-FX"><img src="img/pl/star.svg" width="760" alt="Gwiazdka na GitHubie też pomaga."></a></p>
