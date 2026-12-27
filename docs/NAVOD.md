# M-POWERPLAY-FX: návod krok za krokem

<b>Vyber si jazyk:</b> &nbsp;<a href="MANUAL.md">English</a> &nbsp;|&nbsp; <b>Čeština</b> &nbsp;|&nbsp; <a href="MANUAL.es.md">Español</a> &nbsp;|&nbsp; <a href="MANUAL.de.md">Deutsch</a> &nbsp;|&nbsp; <a href="MANUAL.fr.md">Français</a> &nbsp;|&nbsp; <a href="MANUAL.pl.md">Polski</a> &nbsp;|&nbsp; <a href="MANUAL.zh.md">中文</a>

> [!NOTE]
> **[Webový průvodce](https://berwiin.github.io/M-POWERPLAY-FX/?lang=cs)** tě provede všemi kroky a v **[demu](https://berwiin.github.io/M-POWERPLAY-FX/demo.html?lang=cs)** si vyzkoušíš celé menu. Tady jsou podrobnosti. **Verze 1.0.0 běží na skutečném bílém PowerPlayi.** Verze 1.1.0 prošla všemi testy v emulátoru, zkouška na zařízení ji teprve čeká.

> [!WARNING]
> Upravený firmware může zařízení poškodit. Děláš to na vlastní riziko. Projekt nemá nic společného s firmou ImmersionRC.
> **Hlavně nepřeskakuj krok 2 (záloha).**

---

1. [Co budeš potřebovat](#s1)
2. [Záloha PowerPlaye (nejdůležitější krok)](#s2)
3. [Kontrola, že to je pro tvůj PowerPlay](#s3)
4. [Výroba upraveného firmwaru](#s4)
5. [Instalace a ovládání](#s5)
6. [Návrat do původního stavu](#s6)
7. [Když něco nejde](#s7)
8. [Příloha: jak naformátovat kartu na FAT32](#s8)

---

<a id="s1"></a>

## 1. Co budeš potřebovat

| Co | Proč |
|---|---|
| **PowerPlay, který má v menu `0002.0032.0001`** | Bílý funguje. Černý se stejným údajem by měl fungovat taky, ale **není to odzkoušené**, protože ho nemám. Černý SE (`RS_M860`) a ten s HDMI (`RS_M860_HDMI`) **zatím nejsou podporované**, mají jiný čip a tenhle soubor by je zničil. |
| **Firmware v2.0032.01 na PowerPlayi** | Verzi zjistíš v původním menu: **General → Firmware Version**. |
| **Originální `powerplay.bin` v2.0032.01** | Z něj se upravený firmware vyrobí. [Stáhni ho od výrobce](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544), nebo použij ten, který už máš. |
| **microSD karta, 32 GB nebo menší** | Musí být na **FAT32**. Formátování ji smaže, takže na ní nesmí být nic důležitého. |
| **Čtečka SD karet** | Na kopírování souborů. |
| **Nabíječka nebo nabitá baterie** | Během aktualizace se nesmí vypnout napájení. |
| **Průvodce** | Na [webu](https://berwiin.github.io/M-POWERPLAY-FX/?lang=cs), v každém prohlížeči včetně telefonu. |

> [!TIP]
> Na Windows si zapni přípony souborů: v Průzkumníkovi **Zobrazit → Zobrazit → Přípony názvů souborů**. Jinak se snadno stane, že soubor bude ve skutečnosti `DumpNor2SD.bin.txt` a nic nebude fungovat.

---

<a id="s2"></a>

## 2. Záloha PowerPlaye (nejdůležitější krok)

PowerPlay má v sobě skrytou funkci, která zkopíruje **celou svou paměť** na SD kartu. Do zařízení se při tom nic nezapisuje, jen se z něj čte. Tahle záloha je tvoje pojistka.

### 2.1 Připrav kartu

1. Naformátuj kartu na FAT32 ([příloha](#s8)).
2. Na kartě **nesmí být** soubor `powerplay.bin`. Jinak by PowerPlay místo zálohy začal aktualizovat.

### 2.2 Vytvoř prázdný soubor `DumpNor2SD.bin`

Tenhle soubor ti umí uložit webový průvodce. Ručně: musí ležet přímo na kartě, ne ve složce, a jmenovat se **přesně** `DumpNor2SD.bin`.

**Windows**
1. Otevři kartu v Průzkumníkovi.
2. Pravé tlačítko do prázdného místa, **Nový → Textový dokument**.
3. Přejmenuj ho na `DumpNor2SD.bin` a změnu přípony potvrď **Ano**.
4. Zkontroluj, že se **nejmenuje** `DumpNor2SD.bin.txt`.

**macOS**
1. Otevři **Terminál** (Cmd + mezerník, napiš Terminál).
2. Napiš `touch ` s mezerou na konci, přetáhni do okna ikonu karty, dopiš `/DumpNor2SD.bin` a stiskni Enter. Vypadá to takhle:
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. Ve Finderu zkontroluj, že na kartě je `DumpNor2SD.bin` s velikostí 0 bajtů.

### 2.3 Udělej zálohu

1. Kartu bezpečně odpoj od počítače.
2. PowerPlay musí být **vypnutý**. Zasuň do něj kartu.
3. Připoj nabíječku nebo nasaď nabitou baterii.
4. **Zapni PowerPlay.** Začne kopírovat paměť na kartu.
5. **Počkej aspoň 2 minuty** a na nic nesahej. Na displeji se po chvíli objeví, že záloha (dump) proběhla v pořádku.
6. Displej pak **zůstane stát** (svítí zelené písmeno D) a PowerPlay **nejde vypnout tlačítkem**. To je normální.
7. **Pozor: baterii vytáhni, až když je záloha hotová**, tedy když na displeji svítí Dump NOR to SD OK. Předtím na nic nesahej. Pak **odpoj nabíječku a vytáhni baterii** a vyndej kartu.

### 2.4 Ulož si zálohu na bezpečné místo

1. Vlož kartu do počítače.
2. `DumpNor2SD.bin` musí mít teď přesně **8 388 608 bajtů** (8 MB). Když má 0 bajtů, záloha neproběhla ([kapitola 7](#s7)).
3. **Zkopíruj ho na dvě různá místa**, třeba do počítače a na cloud nebo flashku.
4. **Smaž `DumpNor2SD.bin` z karty.** Jinak PowerPlay při každém zapnutí znovu zálohuje a zastaví se.

---

<a id="s3"></a>

## 3. Kontrola, že to je pro tvůj PowerPlay

1. Otevři průvodce a dojdi na krok **Kontrola zálohy**.
2. Přetáhni do rámečku svou zálohu.

| Výsledek | Co dělat |
|---|---|
| **Sedí** | Můžeš pokračovat. |
| **Nesedí** | **Konec. Nic nenahrávej.** Tvůj PowerPlay má jiný firmware nebo jiný hardware. |

3. Hned teď klikni na **Uložit soubor pro obnovu**. Stáhne se `powerplay-original.bin`, který vrací tvůj PowerPlay **přesně do dnešního stavu**, včetně nastavení. Ulož ho k záloze.

---

<a id="s4"></a>

## 4. Výroba upraveného firmwaru

1. Krok **Originální firmware**: přetáhni originální `powerplay.bin` v2.0032.01. Když stránka napíše, že je to jiný soubor, máš jinou verzi nebo už upravený. Kdyby nešel stáhnout, klikni na **Použít zálohu**: záloha z kapitoly 2 obsahuje stejný firmware a průvodce si ho vezme z ní.
2. Krok **Jazyk menu**: sedm jazyků je uvnitř vždycky. Když chceš i japonštinu, korejštinu, italštinu nebo portugalštinu, zaškrtni je, a vyber jazyk, kterým PowerPlay mluví po zapnutí. Používá ho i nápis dole na úvodní obrazovce.
2. Krok **Titulky**: pět míst, stejných jako na PowerPlayi. *Titulky 1* jsou v jazyce menu, *Titulky 2* anglicky a *Titulky 3* jsou prázdné pro tvých 15 nápisů. Každý nápis i jazyk můžeš změnit a vybereš si písmo. Poslední dvě místa jsou na nálepky: každá ze 70 se zapne nebo vypne kliknutím. Místo pro úvodní video je vždy rezervováno.
3. Krok **Úvod**: co uvidíš po zapnutí. Nech naši show s laserem, nebo tam přetáhni vlastní obrázek či video. Video může mít 3 vteřiny: posuň rámeček na kousek, který chceš, a nastav délku. Průvodce ho sám upraví, aby se vešel do paměti. Nejlíp vypadají krátké a klidné záběry.
4. Krok **Výroba firmwaru**: jedno kliknutí a uloží se nový `powerplay.bin`.

> [!NOTE]
> Průvodce běží jen v tvém prohlížeči, nic se nikam neodesílá.

---

<a id="s5"></a>

## 5. Instalace a ovládání

### 5.1 Příprava

1. **Udělal jsi kapitoly 2 a 3?** Máš zálohu na dvou místech a kontrola napsala Sedí? Jestli ne, vrať se.
2. PowerPlay **plně nabij** a nech připojenou nabíječku.
3. Karta musí být na FAT32. Kartu, která v PowerPlayi už funguje, není potřeba formátovat.
4. Na kartu nakopíruj upravený `powerplay.bin`. `DCIM` a `IndexData.txt` na ní můžou zůstat, nic se nemusí mazat:
   * přímo na kartu, ne do složky,
   * název přesně `powerplay.bin`,
   * na kartě **nesmí být** `mcu.bin` ani `DumpNor2SD.bin`.
5. Kartu bezpečně odpoj.

### 5.2 Nahrání

1. Vypnutý PowerPlay, zasuň kartu.
2. Zapni ho. Na displeji je *Write ARM Firmware* a ukazatel průběhu.
3. **Během aktualizace nic nedělej:** nevypínej, nevytahuj kartu, neodpojuj napájení. Počkej, dokud se zařízení samo nespustí nebo nevypne (počítej 2 až 5 minut).
4. Potom se sám vypne. To je v pořádku, znovu ho zapni.
5. Soubor `powerplay.bin` si PowerPlay z karty smaže sám. Kdyby na ní zůstal, smaž ho, aby se aktualizace neopakovala.

### 5.3 Co zkontrolovat po instalaci

1. Naběhne PowerPlay a vidíš živý obraz?
2. Nastavení se po aktualizaci vrací na výchozí hodnoty. Zkontroluj **datum, čas a kvalitu videa**.
3. Nejdřív se ukáže úvodní show (kterékoli tlačítko ji přeskočí), pak živý obraz. V menu je vlevo devět ikon a vedle nich řádky. Když se místo toho otevře původní modré menu s řádkem **FX: ...**, efekty se nenačetly a zařízení funguje jako originál. Pošli mi prosím ten text.
4. **Tvůj jazyk:** je nastavený ten, který sis vybral v průvodci. Změnit ho můžeš kdykoli v poslední záložce (ozubené kolečko), řádek **Language → Čeština**.
5. Nejdřív zkus něco lehkého: *Efekt 1* → *Černobílá*. Nahraj krátké video a pusť si ho. Potom zkoušej další.

### 5.4 Ovládání

| V živém obraze | Co se stane |
|---|---|
| Kolečko doprava | další efekt |
| Kolečko doleva | předchozí efekt |
| Podržet kolečko doprava | silnější efekt |
| Podržet kolečko doleva | slabší efekt |
| Podržet kolečko hned po zapnutí | nastartuje bez zapamatovaných efektů |

* Název efektu se na chvíli ukáže na displeji, do nahrávky se nedostane.
* Efekty, barvy, rámečky, titulky, rušení i začátky klipů jsou vidět **na displeji i v nahrávce**. Histogram, úroveň zvuku, ikony, REC, časomíra a info o rychlosti jen na displeji.
* Kdyby ti kolečko překáželo: *Obecné* → *Kolečko*.
* **Nastavení zařízení zůstane vždycky:** jazyk, barvy, ikony, zvuky, mikrofon, datový tok a tak dál.
* **U efektů si vybereš sám:** *Obecné* → *Pamatovat efekty*.
  * **Vypnuto** (výchozí): každé zapnutí začíná s čistým obrazem.
  * **Zapnuto**: efekty, barvy obrazu, rámeček i titulek se vrátí asi tři sekundy po zapnutí. Zařízení vypínej tlačítkem, při vytažení baterie se uloží jen to, co jsi nastavil v menu.
* Kdyby zapamatovaný efekt zlobil, **podrž kolečko hned po zapnutí** a nastartuje bez něj.

### 5.5 Menu

<img src="img/cs/walk.webp" width="480" alt="Menu">

| Tlačítko | Co dělá |
|---|---|
| Kolečko | o řádek dál. Za posledním řádkem pokračuje další záložka |
| Stisk kolečka | otevře seznam nebo posuvník, potvrdí volbu |
| Menu (zpět) | ze seznamu zpátky beze změny, z řádků na ikony, z ikon ven |

V seznamu **vidíš změnu hned v obraze**, ještě než ji potvrdíš. Tečka značí, co je právě nastavené. Menu se otevře tam, kde jsi skončil. Tečka u ikony záložky znamená, že je v ní něco zapnuté. Když vybíráš titulek, jeho styl nebo místo, seznam se zkrátí a uhne, takže titulek vidíš.

**Posuvníky** se otevřou jako proužek dole, takže vidíš celý obraz. Kolečko doprava je víc, doleva míň, stisknutím potvrdíš, zpět vrátí původní hodnotu.

**Ikony v obraze.** V rohu vidíš, co je zapnuté. Číslo 1 až 5 na ikoně je číslo efektu v menu. Roh si vybereš, nebo je vypneš: *Displej* → *Ikony*.

**Rámečky kamer, telefonu a televize** mají *Přiblížení*: od celého přístroje až po samotný rámeček kolem jeho displeje.

| Záložka | Co v ní je |
|---|---|
| **Soubory** | tvoje videa s náhledem: přehrát, zamknout, smazat. Původní přehrávač, smazat vše, formát, volné místo |
| **Efekty** | pět míst vedle sebe pro pět efektů na sobě. Stiskni místo a rozbalí se pod ním efekt, styl a síla, tlačítko zpět ho zavře a místo ukazuje ikonu. Pod nimi automatické střídání a velké červené tlačítko, které vypne všechny efekty |
| **Obraz** | barvy, jas, kontrast, sytost, odstín od zelené po fialovou, vinětace černá nebo bílá, zoom. Červené tlačítko na konci vrátí výchozí hodnoty |
| **Překryvy** | rámeček a jeho přiblížení, obrazovka televize přes všechno, nápisy v obraze, náhodné rušení, začátek a konec klipu. Červené tlačítko na konci je všechny vypne |
| **Titulky** | pět míst vedle sebe: tři titulky se stylem a místem, dvě nálepky s velikostí a místem. Ve videu můžou být všechny najednou. Červené tlačítko je vypne |
| **Nahrávání** | režim, kvalita, datový tok, snímky za sekundu (60, 30 NTSC, 50, 25 PAL, 24 kino nebo vlastní od 1 do 60), proti poskakování, délka klipu, časosběr. Datový tok a snímky platí od další nahrávky |
| **Zvuk** | nahrávání zvuku, mikrofon v dB, pípnutí na začátku a na konci, pípnutí jednou za pár minut, které připomene, že se pořád nahrává, pípání tlačítek |
| **Displej** | ikony, histogram (i v RGB), úroveň zvuku v dB, místo pro REC a časomíru, info o rychlosti |
| **Obecné** | vysvětlení ikon, jazyk, barvy a průhlednost menu, vysvětlivky vedle menu, kolečko, pamatovat efekty, úvodní show, automatické vypnutí, hodiny, verze s QR kódem, podpoř mě, reset |

**Soubory.** Nejnovější video je nahoře. Stiskni na něm kolečko a vyber *Přehrát*, *Zamknout* nebo *Smazat*. Zamčené video přežije i *Smazat vše*. Když odejdeš z přehrávače, jsi zpátky v seznamu.

**Pípání.** Jedno pípnutí znamená start, dvě konec. V záložce *Zvuk* si pro obojí zvlášť vybereš jedno, dvě, tři nebo žádné a hned to uslyšíš. Ozvou se před začátkem nahrávání a po jeho konci, takže ve videu nejsou. Jiná délka ani tón nejdou, pípák v PowerPlayi jiné neumí.

**Rušení.** Digitální glitch nebo šum z kazety přijde sám a pokaždé vypadá jinak. *Jak často* jde od pár vteřin po několik minut, třeba každých 5 až 15 s, a *Jak silné* je posuvník.

**Histogram a úroveň zvuku.** Vlevo je tma, vpravo světlo. Červený sloupec úplně vpravo znamená vypálenou bílou, úplně vlevo ztracenou černou. Úroveň zvuku má stupnici jako na kameře: zelená je v pořádku, žlutá je hlasitá, červená už moc. Ukazatel může být dole, nahoře, nebo nastojato vlevo či vpravo, a histogram nikdy nezakryje.

**Co znamená která ikona.** *Obecné* → *Co znamenají ikony* ukáže všechny ikony s názvy podle abecedy. Přeškrtnuté oko vedle nadpisu *Displej* říká, že všechno v téhle záložce je jen na displeji a na videu nebude.

**Snímky za sekundu.** Kolik jich je, určuje kamera: NTSC (Amerika, Japonsko) jich posílá 60 za sekundu, PAL (Evropa) 50. PowerPlay může nahrát všechny nebo míň, nikdy víc. Nejplynulejší jsou čísla tvojí normy: u NTSC 60 nebo 30, u PAL 50 nebo 25. *Vlastní* otevře posuvník od 1 do 60: pod 24 má soubor pořád běžnou frekvenci, takže ho otevře každý přehrávač, a jen obraz se mění tak zřídka, jak chceš. Blikání světel se tady vyřešit nedá, záleží na závěrce kamery: v Evropě používej kameru PAL, v Americe NTSC.

**Proti poskakování.** Analogová kamera posílá každý snímek ve dvou půlkách a jedna z nich patří o řádek níž. Původní firmware ukazuje obě ve stejné výšce, a tak se všechno chvěje nahoru a dolů. *Nahrávání* → *Proti poskakování* pozná, která půlka je která, a posune ji na místo. Je to zapnuté hned od začátku a týká se to jen 60 / 50 fps.

**Automatické vypnutí.** *Obecné* → *Automat. vypnutí*. Po zvolené době bez signálu z kamery, bez zvuku a bez tlačítek se PowerPlay sám vypne. Zrnění bez kamery se za obraz nepočítá. Deset vteřin předtím tě upozorní a při nahrávání to nikdy neudělá.

> [!TIP]
> Pět efektů najednou je pro čip hodně práce. Když nestíhá, počítá míň řádků nebo jen každý druhý snímek. **30 / 25 fps** mu dá dvakrát víc času. *Displej* → *Info o rychlosti* ukáže, kolik to stojí, pošli mi prosím ta čísla.

### 5.6 Co zkusit

Dvanáct receptů s ukázkami najdeš na [hlavní stránce](README.cs.md).

---

<a id="s6"></a>

## 6. Návrat do původního stavu

Obě možnosti se nahrávají úplně stejně jako instalace v kapitole 5. Průvodce na to má stránku **Zpět k originálu** pod posledním krokem: vlož tam svoji zálohu a uloží ti hotový `powerplay.bin`.

| Soubor | Co udělá |
|---|---|
| **Originální `powerplay.bin` v2.0032.01** | Vrátí originální firmware. Nastavení se vrátí na výchozí. |
| **`powerplay-original.bin` z kapitoly 3** | Vrátí přesně stav z doby zálohy, včetně nastavení. Před nahráním ho **přejmenuj zpět na `powerplay.bin`**. |

1. Naformátuj kartu na FAT32.
2. Nakopíruj na ni jeden z těch dvou souborů pod názvem `powerplay.bin`.
3. Plně nabitý PowerPlay, vypnutý, zasuň kartu, zapni, počkej na dokončení.
4. Soubor `powerplay.bin` si PowerPlay z karty smaže sám. Kdyby na ní zůstal, smaž ho, aby se aktualizace neopakovala.

---

<a id="s7"></a>

## 7. Když něco nejde

**`DumpNor2SD.bin` má po zálohování 0 bajtů**
* Soubor se jmenuje jinak (třeba `DumpNor2SD.bin.txt`) nebo je ve složce. Oprav to a zkus znovu.
* Karta není FAT32. Naformátuj ji ([příloha](#s8)) a zkus to znovu.
* Na kartě byl i `powerplay.bin`. Ten má přednost, smaž ho.

**PowerPlay se po záloze zastavil a nereaguje**
* To je správně, tlačítko teď nefunguje. Odpoj nabíječku, vytáhni baterii, vyndej kartu a smaž z ní `DumpNor2SD.bin`.

**Průvodce hlásí, že je to jiný soubor**
* Máš jinou verzi než 2.0032.01, nebo soubor, který už někdo upravil (třeba INVIZ REPLAY). Potřebuješ přesně originál v2.0032.01.

**Aktualizace se nespustí**
* Soubor se musí jmenovat přesně `powerplay.bin` a ležet přímo na kartě.
* Karta musí být FAT32. Zkus kartu 32 GB nebo menší.

**PowerPlay nepřijme `powerplay-original.bin`**
* Použij místo něj originální `powerplay.bin` v2.0032.01 a nastavení si nastav ručně.

**Po instalaci se otevírá původní menu**
* Je v něm řádek **FX: ...**? Pošli mi jeho text.
* Zkontroluj **General → Firmware Version** a zkus instalaci zopakovat.

**Obraz se seká, zamrzl nebo efekt zlobí**
* Vytáhni baterii a znovu zapni. Když máš zapnuté *Pamatovat efekty*, podrž hned po zapnutí kolečko.
* Napiš mi, který efekt to byl a co ukazuje *Displej* → *Info o rychlosti*.

**Po instalaci PowerPlay nenaběhne (černá obrazovka)**
1. **Nepanikař a nic nerozebírej.**
2. Nahraj originální `powerplay.bin` (kapitola 6). Aktualizaci z karty spouští obsluha karty, ne menu, takže může zabrat, i když zbytek nefunguje.
3. Když nepomůže ani to, zbývá nahrát zálohu přímo do paměťového čipu programátorem (třeba **CH341A** s klipem **SOIC8**). Zapisuje se přímo soubor **`DumpNor2SD.bin`**, ne `powerplay.bin`. To vyžaduje otevřít PowerPlay a trochu zkušeností s elektronikou. Když si nevíš rady, napiš mi na GitHub.

**Co nikdy nedělat**
* nevypínat a nevytahovat kartu během aktualizace,
* nedávat na kartu soubor `mcu.bin`,
* nenahrávat to do černého PowerPlaye SE ani Gen2 HDMI.

**Něco jiného, nebo máš přání? Napiš mi na GitHub, stačí pár slov:**

<b><a href="https://github.com/Berwiin/M-POWERPLAY-FX/issues/new?template=problem.md">Nahlásit problém</a> &nbsp;|&nbsp; <a href="https://github.com/Berwiin/M-POWERPLAY-FX/issues/new?template=effect_request.md">Požádat o efekt</a> &nbsp;|&nbsp; <a href="https://github.com/Berwiin/M-POWERPLAY-FX/issues/new?template=test_report.md">Napsat, jak to dopadlo</a></b>

---

<a id="s8"></a>

## 8. Příloha: jak naformátovat kartu na FAT32

> [!CAUTION]
> Formátování smaže všechno, co je na kartě. Nejdřív si z ní stáhni nahrávky.

**macOS**
1. Otevři **Disková utilita**.
2. **Zobrazení → Zobrazit všechna zařízení**.
3. Vlevo vyber **celou kartu** (nejvyšší položku, ne oddíl pod ní).
4. **Smazat**: Formát **MS-DOS (FAT)**, Schéma **Master Boot Record**, potvrď **Smazat**.

**Windows, karta 32 GB nebo menší**
1. V Průzkumníkovi pravé tlačítko na kartu, **Formátovat**.
2. Systém souborů **FAT32**, zaškrtni **Rychlé formátování**, klikni **Spustit**.

**Windows, větší karta**
* Windows pro ni nabízí jen exFAT. Nejjednodušší je karta 32 GB nebo menší, naformátování na Macu, nebo nástroj na FAT32 od někoho jiného.

---

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="img/cs/kofi.svg" width="760" alt="ko-fi.com/martinfilip"></a></p>

<p align="center"><a href="https://github.com/Berwiin/M-POWERPLAY-FX"><img src="img/cs/star.svg" width="760" alt="Hvězdička na GitHubu taky pomůže."></a></p>
