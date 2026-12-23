# M-powerplay-FX: návod krok za krokem

<b>Vyber si jazyk:</b> &nbsp;<a href="MANUAL.md">English</a> &nbsp;|&nbsp; <b>Čeština</b> &nbsp;|&nbsp; <a href="MANUAL.es.md">Español</a> &nbsp;|&nbsp; <a href="MANUAL.de.md">Deutsch</a> &nbsp;|&nbsp; <a href="MANUAL.fr.md">Français</a> &nbsp;|&nbsp; <a href="MANUAL.pl.md">Polski</a> &nbsp;|&nbsp; <a href="MANUAL.zh.md">中文</a>

> [!NOTE]
> Všechny kroky tě provede **[webový průvodce](https://berwiin.github.io/M-powerplay-FX/?lang=cs)**. Tady je totéž podrobněji. **Verze 0.6 běží na skutečném bílém PowerPlayi.** Verze 0.8 prošla všemi testy v emulátoru, na zařízení ji zatím nikdo nepotvrdil.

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
| **Bílý ImmersionRC PowerPlay** | Jen pro něj to je. Černý PowerPlay SE ani Gen2 HDMI **nejsou podporované**, mají jiný čip. |
| **Firmware v2.0032.01 na PowerPlayi** | Verzi zjistíš v původním menu: **General → Firmware Version**. |
| **Originální `powerplay.bin` v2.0032.01** | Z něj se upravený firmware vyrobí. [Stáhni ho od výrobce](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544), nebo použij ten, který už máš. |
| **microSD karta, 32 GB nebo menší** | Musí být na **FAT32**. Formátování ji smaže, takže na ní nesmí být nic důležitého. |
| **Čtečka SD karet** | Na kopírování souborů. |
| **Nabíječka nebo nabitá baterie** | Během aktualizace se nesmí vypnout napájení. |
| **Průvodce** | Na [webu](https://berwiin.github.io/M-powerplay-FX/?lang=cs) (každý systém včetně telefonu), nebo jako soubor [`M-powerplay-FX-patcher.html`](../M-powerplay-FX-patcher.html) pro práci bez internetu (Windows, macOS). |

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
7. Vypneš ho tak, že **odpojíš nabíječku a vytáhneš baterii**. Potom vyndej kartu.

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

3. Hned teď klikni na **Uložit cestu zpátky**. Stáhne se `powerplay-original.bin`, který vrací tvůj PowerPlay **přesně do dnešního stavu**, včetně nastavení. Ulož ho k záloze.

---

<a id="s4"></a>

## 4. Výroba upraveného firmwaru

1. Krok **Originální firmware**: přetáhni originální `powerplay.bin` v2.0032.01. Když stránka napíše, že je to jiný soubor, máš jinou verzi nebo už upravený.
2. Krok **Titulky**: 30 nápisů, které půjde pustit do obrazu. Přepiš je v jakémkoli jazyce, vyber písmo, nebo je nech.
3. Krok **Výroba firmwaru**: jedno kliknutí a uloží se nový `powerplay.bin`.

> [!NOTE]
> Průvodce běží jen v tvém prohlížeči, nic se nikam neodesílá.

---

<a id="s5"></a>

## 5. Instalace a ovládání

### 5.1 Příprava

1. **Udělal jsi kapitoly 2 a 3?** Máš zálohu na dvou místech a kontrola napsala Sedí? Jestli ne, vrať se.
2. PowerPlay **plně nabij** a nech připojenou nabíječku.
3. Naformátuj kartu na FAT32.
4. Na kartu nakopíruj **jen** upravený `powerplay.bin`:
   * přímo na kartu, ne do složky,
   * název přesně `powerplay.bin`,
   * na kartě **nesmí být** `mcu.bin` ani `DumpNor2SD.bin`.
5. Kartu bezpečně odpoj.

### 5.2 Nahrání

1. Vypnutý PowerPlay, zasuň kartu.
2. Zapni ho. Na displeji je *Write ARM Firmware* a ukazatel průběhu.
3. **Během aktualizace nic nedělej:** nevypínej, nevytahuj kartu, neodpojuj napájení. Počkej, dokud se zařízení samo nespustí nebo nevypne (počítej 2 až 5 minut).
4. Pokud se po aktualizaci vypne, zapni ho znovu.
5. Vypni ho, vyndej kartu a na počítači z ní **smaž `powerplay.bin`**, aby se aktualizace neopakovala.

### 5.3 Co zkontrolovat po instalaci

1. Naběhne PowerPlay a vidíš živý obraz?
2. Nastavení se po aktualizaci vrací na výchozí hodnoty. Zkontroluj **datum, čas a kvalitu videa**.
3. Asi sekundu po obraze se načtou efekty a s nimi nové menu: vlevo sedm ikon, vedle nich řádky. Kdyby se otevřelo původní modré menu a v něm řádek **FX: ...**, efekty se nenačetly a krabička funguje jako originál. Pošli mi ten text.
4. **Nastav si jazyk:** poslední záložka (ozubené kolečko), první řádek **Language → Čeština**. Změnit ho můžeš kdykoli.
5. Nejdřív zkus něco lehkého: *Efekt 1* → *Černobílá*. Nahraj krátké video a pusť si ho. Potom zkoušej další.

### 5.4 Ovládání

| V živém obraze | Co se stane |
|---|---|
| Kolečko dolů | další efekt |
| Kolečko nahoru | předchozí efekt |
| Podržet kolečko nahoru | silnější efekt |
| Podržet kolečko dolů | slabší efekt |
| Podržet kolečko hned po zapnutí | nastartuje bez zapamatovaných efektů |

* Název efektu se na chvíli ukáže na displeji, do nahrávky se nedostane.
* Efekty, barvy, rámečky a titulky jsou vidět **na displeji i v nahrávce**. Histogram, ikony a informace o rychlosti jen na displeji.
* Kdyby ti kolečko překáželo: *Obecné* → *Kolečko*.
* **Nastavení krabičky zůstane vždycky:** jazyk, barvy, ikony, zvuky, mikrofon, datový tok a tak dál.
* **U efektů si vybereš sám:** *Obecné* → *Pamatovat efekty*.
  * **Vypnuto** (výchozí): každé zapnutí začíná s čistým obrazem.
  * **Zapnuto**: efekty, barvy obrazu, rámeček i titulek se vrátí asi tři sekundy po zapnutí. Krabičku vypínej tlačítkem, při vytažení baterie se uloží jen to, co jsi nastavil v menu.
* Kdyby zapamatovaný efekt zlobil, **podrž kolečko hned po zapnutí** a nastartuje bez něj.

### 5.5 Menu

<img src="img/cs/walk.webp" width="480" alt="Menu">

| Tlačítko | Co dělá |
|---|---|
| Kolečko | o řádek dál. Za posledním řádkem pokračuje další záložka |
| Stisk kolečka | otevře seznam nebo posuvník, potvrdí volbu |
| Menu (zpět) | ze seznamu zpátky beze změny, z řádků na ikony, z ikon ven |

V seznamu **vidíš změnu hned v obraze**, ještě než ji potvrdíš. Tečka značí, co je právě nastavené. Menu se otevře tam, kde jsi skončil. Tečka u ikony záložky znamená, že je v ní něco zapnuté.

**Posuvníky** se otevřou jako proužek dole, takže vidíš celý obraz. Kolečko nahoru přidává, dolů ubírá, stisk potvrdí, zpět vrátí původní hodnotu.

**Ikony na obraze.** V rohu vidíš, co je zapnuté. Číslo 1, 2 nebo 3 na ikoně je číslo efektu v menu. Roh si vybereš, nebo je vypneš: *Obecné* → *Ikony*.

**Rámečky kamer, telefonu a televize** mají *Přiblížení*: od celého přístroje až po samotný rámeček kolem jeho displeje.

| Záložka | Co v ní je |
|---|---|
| **Efekty** | tři efekty na sobě, pod každým hned jeho styl a síla, automatické střídání, vypnout vše |
| **Obraz** | barvy, jas, kontrast, sytost, vinětace, zoom |
| **Překryvy** | rámeček a jeho přiblížení, obrazovka televize přes všechno, značky na obraze (REC, čas, hledáček, pruhy), titulek a jeho styl a místo |
| **Nahrávání** | režim, kvalita, datový tok, 60P/50P nebo 30P/25P, délka klipu, časosběr. Datový tok a snímky platí od další nahrávky |
| **Zvuk** | nahrávání zvuku, mikrofon v dB, pípnutí na startu a na konci, připomínka při nahrávání, pípání tlačítek |
| **Karta SD** | přehrávání, formátování |
| **Obecné** | jazyk, barvy menu, ikony, histogram, kolečko, pamatovat efekty, čas, info o rychlosti, verze, podpoř mě (QR kód), reset |

**Pípání.** Dvě krátká pípnutí znamenají začátek, jedno dlouhé konec. V záložce *Zvuk* si vybereš jiné a hned ho uslyšíš.

> [!TIP]
> Tři efekty najednou jsou pro čip hodně práce. Když nestíhá, počítá méně řádků nebo jen každý druhý snímek. **30P / 25P** mu dá dvakrát víc času. Kolik to stojí, ukáže *Obecné* → *Info o rychlosti*, tahle čísla mi prosím pošli.

### 5.6 Co zkusit

Dvanáct receptů s ukázkami najdeš na [hlavní stránce](README.cs.md).

---

<a id="s6"></a>

## 6. Návrat do původního stavu

Obě možnosti se nahrávají úplně stejně jako instalace v kapitole 5.

| Soubor | Co udělá |
|---|---|
| **Originální `powerplay.bin` v2.0032.01** | Vrátí originální firmware. Nastavení se vrátí na výchozí. |
| **`powerplay-original.bin` z kapitoly 3** | Vrátí přesně stav z doby zálohy, včetně nastavení. Před nahráním ho **přejmenuj zpět na `powerplay.bin`**. |

1. Naformátuj kartu na FAT32.
2. Nakopíruj na ni jeden z těch dvou souborů pod názvem `powerplay.bin`.
3. Plně nabitý PowerPlay, vypnutý, zasuň kartu, zapni, počkej na dokončení.
4. Smaž `powerplay.bin` z karty.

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
* Napiš mi, který efekt to byl a co ukazuje *Obecné* → *Info o rychlosti*.

**Po instalaci PowerPlay nenaběhne (černá obrazovka)**
1. **Nepanikař a nic nerozebírej.**
2. Nahraj originální `powerplay.bin` (kapitola 6). Aktualizaci z karty spouští obsluha karty, ne menu, takže může zabrat, i když zbytek nefunguje.
3. Když nepomůže ani to, zbývá nahrát zálohu přímo do paměťového čipu programátorem (třeba **CH341A** s klipem **SOIC8**). Zapisuje se přímo soubor **`DumpNor2SD.bin`**, ne `powerplay.bin`. To vyžaduje otevřít PowerPlay a trochu zkušeností s elektronikou. Když si nevíš rady, napiš mi na GitHub.

**Co nikdy nedělat**
* nevypínat a nevytahovat kartu během aktualizace,
* nedávat na kartu soubor `mcu.bin`,
* nenahrávat to do černého PowerPlaye SE ani Gen2 HDMI.

**Něco jiného, nebo máš přání? Napiš mi na GitHub, stačí pár slov:**

<b><a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=problem.md">Nahlásit problém</a> &nbsp;|&nbsp; <a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=effect_request.md">Požádat o efekt</a> &nbsp;|&nbsp; <a href="https://github.com/Berwiin/M-powerplay-FX/issues/new?template=test_report.md">Napsat, jak to dopadlo</a></b>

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

<p align="center"><a href="https://github.com/Berwiin/M-powerplay-FX"><img src="img/cs/star.svg" width="760" alt="Hvězdička na GitHubu taky pomůže."></a></p>
