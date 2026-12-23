# M-powerplay-FX: návod krok za krokem

> [!NOTE]
> Všechny kroky tě provede **[webový průvodce](https://berwiin.github.io/M-powerplay-FX/)** (umí česky). Tady je totéž podrobněji.
>
> **Verze 0.6 běží na skutečném bílém PowerPlayi** (efekty, rámečky, titulky i nahrávání). Verze 0.8 má nové menu s posuvníky, ikony s čísly, pípání a konečně si pamatuje jazyk a barvy (0.6 a 0.7 je po vypnutí zapomenou). Prošla všemi testy v emulátoru, na zařízení ji zatím nikdo nepotvrdil.

> [!WARNING]
> Upravený firmware může zařízení poškodit. Děláš to na vlastní riziko. Projekt nemá nic společného s firmou ImmersionRC.
> **Hlavně nepřeskakuj krok 2 (záloha).**

English version: [MANUAL.md](MANUAL.md)

---

## Obsah

1. [Co budeš potřebovat](#1-co-budeš-potřebovat)
2. [Záloha PowerPlaye](#2-záloha-powerplaye-nejdůležitější-krok)
3. [Kontrola, že to je pro tvůj PowerPlay](#3-kontrola-že-to-je-pro-tvůj-powerplay)
4. [Výroba upraveného firmwaru](#4-výroba-upraveného-firmwaru)
5. [Instalace](#5-instalace)
6. [Návrat zpět do původního stavu](#6-návrat-zpět-do-původního-stavu)
7. [Když něco nejde](#7-když-něco-nejde)
8. [Příloha: jak naformátovat kartu na FAT32](#8-příloha-jak-naformátovat-kartu-na-fat32)

---

## 1. Co budeš potřebovat

| Co | Proč |
|---|---|
| **Bílý ImmersionRC PowerPlay** | Jen pro něj to je. Černý PowerPlay SE ani Gen2 HDMI **nejsou podporované**, mají jiný čip. |
| **Firmware v2.0032.01** na PowerPlayi | Verzi zjistíš v menu **General → Firmware Version**. |
| **Originální soubor `powerplay.bin` v2.0032.01** | Z něj si upravený firmware vyrobíš. Stáhneš ho tady: https://orqafpv.freshdesk.com/support/solutions (sekce *Software & Firmware*, [PowerPlay](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544)), nebo použij ten, který už máš. |
| **microSD kartu**, ideálně 32 GB nebo menší | Musí být naformátovaná na **FAT32**. Na kartě nesmí být nic důležitého, formátování ji smaže. |
| **Čtečku SD karet** do počítače nebo telefonu | Na kopírování souborů. |
| **Nabíječku nebo nabitou baterii** | Během aktualizace se nesmí vypnout napájení. |
| **Patcher** | Soubor [`M-powerplay-FX-patcher.html`](../M-powerplay-FX-patcher.html) (Windows, macOS) nebo stránka https://berwiin.github.io/M-powerplay-FX/ (všechny systémy včetně telefonu). |

> [!TIP]
> Na Windows si zapni zobrazování přípon souborů: v Průzkumníkovi **Zobrazit → Zobrazit → Přípony názvů souborů**.
> Jinak se ti snadno stane, že soubor bude ve skutečnosti `DumpNor2SD.bin.txt` a nic nebude fungovat.

---

## 2. Záloha PowerPlaye (nejdůležitější krok)

PowerPlay má v sobě skrytou funkci, která zkopíruje **celou svou paměť** na SD kartu.
Do zařízení se při tom nic nezapisuje, jen se z něj čte. Tahle záloha je tvoje pojistka.

### 2.1 Připrav kartu

1. Naformátuj kartu na FAT32 (návod je v [příloze](#8-příloha-jak-naformátovat-kartu-na-fat32)).
2. Na kartě **nesmí být** soubor `powerplay.bin`. Jinak by PowerPlay místo zálohy začal aktualizovat.

### 2.2 Vytvoř prázdný soubor `DumpNor2SD.bin`

Soubor musí ležet přímo na kartě (ne ve složce) a jmenovat se **přesně** `DumpNor2SD.bin`, včetně velkých písmen.

**Windows**
1. Otevři kartu v Průzkumníkovi.
2. Pravé tlačítko do prázdného místa → **Nový → Textový dokument**.
3. Přejmenuj ho na `DumpNor2SD.bin`. Windows se zeptá, jestli opravdu změnit příponu, potvrď **Ano**.
4. Zkontroluj, že se soubor **nejmenuje** `DumpNor2SD.bin.txt` (proto zapnuté přípony z tipu výše).

**macOS**
1. Otevři **Terminál** (Cmd + mezerník, napiš Terminál).
2. Napiš `touch ` (s mezerou na konci), přetáhni do okna ikonu karty z plochy nebo z Finderu, dopiš `/DumpNor2SD.bin` a stiskni Enter. Celé to vypadá třeba takhle:
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. Ve Finderu zkontroluj, že na kartě je soubor `DumpNor2SD.bin` s velikostí 0 bajtů.

### 2.3 Udělej zálohu

1. Kartu bezpečně odpoj od počítače (Windows: **Vysunout**, macOS: šipka vysunutí).
2. PowerPlay musí být **vypnutý**. Zasuň do něj kartu.
3. Připoj nabíječku nebo nasaď nabitou baterii.
4. **Zapni PowerPlay.** Teď začne kopírovat paměť na kartu.
5. **Počkej aspoň 2 minuty** a na nic nesahej. Na displeji se po chvíli objeví, že záloha (dump) proběhla v pořádku.
6. Displej pak **zůstane stát** (svítí zelené písmeno D) a PowerPlay **nejde vypnout tlačítkem**. To je normální.
7. Vypneš ho tak, že **odpojíš nabíječku a vytáhneš baterii**. Potom vyndej kartu.

### 2.4 Ulož si zálohu na bezpečné místo

1. Vlož kartu do počítače.
2. Soubor `DumpNor2SD.bin` musí mít teď přesně **8 388 608 bajtů** (8 MB). Když má 0 bajtů, záloha neproběhla (viz [kapitola 7](#7-když-něco-nejde)).
3. **Zkopíruj ho na dvě různá místa**, třeba do počítače a na cloud nebo flashku. Přejmenuj kopie třeba na `muj-powerplay-zaloha.bin`.
4. **Smaž `DumpNor2SD.bin` z karty.** Pokud ho tam necháš, PowerPlay při každém zapnutí znovu zálohuje a zastaví se.

---

## 3. Kontrola, že to je pro tvůj PowerPlay

1. Otevři průvodce (webová stránka, nebo dvojklik na `M-powerplay-FX-patcher.html`) a dojdi na krok **Kontrola zálohy**.
2. Přetáhni do rámečku svou zálohu.

| Výsledek | Co dělat |
|---|---|
| **Sedí** | Můžeš pokračovat. |
| **Nesedí** | **Konec. Nic nenahrávej.** Tvůj PowerPlay má jiný firmware nebo jiný hardware. |

3. Hned teď klikni na **Uložit cestu zpátky**. Stáhne se `powerplay-original.bin`, který vrací tvůj PowerPlay **přesně do dnešního stavu**, včetně nastavení. Ulož ho k záloze.

---

## 4. Výroba upraveného firmwaru

1. Krok **Originální firmware**: přetáhni do rámečku originální `powerplay.bin` v2.0032.01. Když stránka napíše, že je to jiný soubor, máš jinou verzi nebo už upravený.
2. Krok **Titulky**: 30 nápisů, které půjde pustit do obrazu. Přepiš je v jakémkoli jazyce, vyber písmo, nebo je nech.
3. Krok **Výroba firmwaru**: jedno kliknutí a stáhne se nový `powerplay.bin`.

> [!NOTE]
> Průvodce běží jen v tvém prohlížeči, nic se nikam neodesílá. Funguje i bez internetu.

---

## 5. Instalace

### 5.1 Příprava
1. **Udělal jsi krok 2 a 3?** Máš zálohu na dvou místech a kontrola zálohy napsala Sedí? Jestli ne, vrať se.
2. PowerPlay **plně nabij** a nech připojenou nabíječku.
3. Naformátuj kartu na FAT32.
4. Na kartu nakopíruj **jen** upravený `powerplay.bin`:
   * přímo na kartu, ne do složky,
   * název přesně `powerplay.bin`, nepřejmenovávat,
   * na kartě **nesmí být** soubor `mcu.bin` ani `DumpNor2SD.bin`.
5. Kartu bezpečně odpoj.

### 5.2 Nahrání
1. Vypnutý PowerPlay, zasuň kartu.
2. Zapni ho. Začne aktualizace: na displeji je *Write ARM Firmware* a ukazatel průběhu.
3. **Během aktualizace nic nedělej:** nevypínej, nevytahuj kartu, neodpojuj napájení. Počkej, dokud se zařízení samo nespustí nebo nevypne (počítej klidně 2 až 5 minut).
4. Pokud se PowerPlay po aktualizaci vypne, zapni ho znovu.
5. Vypni ho, vyndej kartu a na počítači z ní **smaž `powerplay.bin`**, aby se aktualizace neopakovala.

### 5.3 Co zkontrolovat po instalaci
1. Naběhne PowerPlay a vidíš živý obraz z kamery?
2. Nastavení menu se po aktualizaci vrací na výchozí hodnoty. Zkontroluj **datum, čas a kvalitu videa**.
3. Asi sekundu po obraze se načtou efekty a s nimi nové menu: vlevo sedm ikon, vedle nich řádky, vpravo pořád vidíš obraz.
   Kdyby se otevřelo původní modré menu a v něm řádek **FX: ...**, efekty se nenačetly a krabička funguje jako originál. Pošli nám ten text.
4. Češtinu zapneš pod ozubeným kolečkem: **Language → Čeština**.
5. Nejdřív zkus něco lehkého: **Efekt 1 → Černobílá**. Pak nahraj krátké video a pusť si ho.
6. Potom zkoušej další efekty.

### 5.4 Ovládání

| Co uděláš v živém obraze | Co se stane |
|---|---|
| Kolečko dolů | další efekt |
| Kolečko nahoru | předchozí efekt |
| Podržet kolečko nahoru | silnější efekt |
| Podržet kolečko dolů | slabší efekt |
| Podržet kolečko hned po zapnutí | nastartuje bez zapamatovaných efektů |

* Název efektu se na chvíli ukáže jen na displeji, do nahrávky se nedostane.
* Efekty, barvy, rámečky, titulky i texty jsou vidět **na displeji i v nahrávce**. Histogram, ikony a informace o rychlosti jen na displeji.
* Kdyby ti kolečko překáželo: **Obecné → Kolečko → Vypnuto**.
* **Nastavení krabičky zůstane vždycky:** jazyk, barvy menu, ikony, zvuky, mikrofon, datový tok a tak dál.
* **U efektů si vybereš sám:** *Obecné → Pamatovat efekty*.
  * **Vypnuto** (výchozí): každé zapnutí začíná s čistým obrazem.
  * **Zapnuto**: efekty, barvy obrazu, rámeček i titulek se vrátí asi tři sekundy po zapnutí. Platí i to, co přepneš kolečkem. Krabičku vypínej tlačítkem, při vytažení baterie se uloží jen to, co jsi nastavil v menu.
* Kdyby zapamatovaný efekt zlobil, **podrž kolečko hned po zapnutí** a nastartuje bez něj.

### 5.5 Menu

![Menu](img/menu.gif)

| Tlačítko | Co dělá |
|---|---|
| Kolečko | o řádek dál. Za posledním řádkem pokračuje další záložka |
| Stisk kolečka | otevře seznam, potvrdí volbu |
| Menu (zpět) | ze seznamu zpátky beze změny, z řádků na ikony, z ikon ven |

V seznamu **vidíš změnu hned v obraze**, ještě než ji potvrdíš. Tečka značí, co je právě nastavené. Menu se příště otevře tam, kde jsi skončil. Tečka u ikony záložky znamená, že je v ní něco zapnuté.

**Posuvníky.** Síla, jas, kontrast, sytost, vinětace, zoom, mikrofon a datový tok mají posuvník. Otevře se jako proužek dole, takže vidíš celý obraz. Kolečko nahoru přidává, dolů ubírá, stisk potvrdí, zpět vrátí původní hodnotu.

**Ikony na obraze.** V rohu vidíš, co je zapnuté. Číslo 1, 2 nebo 3 na ikoně je číslo efektu v menu, takže hned víš, kam jít. Roh si vybereš nebo je vypneš: *Obecné → Ikony*. Do nahrávky se nedostanou.

| Záložka | Co v ní je |
|---|---|
| **Efekty** | Efekt 1, 2 a 3 na sobě. Pod každým je hned jeho styl a síla. Další řádky se objeví, až když jsou k čemu. Auto efekty, Vypnout vše (Zrušit / Potvrdit) |
| **Obraz** | barvy, jas, kontrast, sytost, vinětace, zoom |
| **Překryvy** | Rámeček (filmy, staré kamery, televize, foťáky), Obrazovka (CRT televize přes všechno), Na obraze (REC, čas, hledáček, pruhy), Titulek a jeho styl a místo |
| **Nahrávání** | režim, kvalita, datový tok, 60P/50P nebo 30P/25P, délka klipu, časosběr. Datový tok a snímky platí od další nahrávky |
| **Zvuk** | nahrávání zvuku, mikrofon v dB, pípnutí na startu a na konci, připomínka při nahrávání, pípání tlačítek |
| **Karta SD** | přehrávání, formátování |
| **Obecné** | jazyk, barvy menu, ikony, histogram, kolečko, pamatovat efekty, čas, info o rychlosti, verze, podpoř mě (QR kód), reset |

**Pípání.** Výchozí nastavení: dvě krátká pípnutí začátek, jedno dlouhé konec. V záložce Zvuk si vybereš jiné a hned ho uslyšíš. Pípá druhý čip v krabičce a umí jen jedno pípnutí na povel, takže „dlouhé“ skládáme z několika za sebou.

> [!TIP]
> Tři efekty najednou jsou pro čip hodně práce. Když nestíhá, sám počítá méně řádků nebo jen každý druhý snímek. Přepnutím na **30P / 25P** má dvakrát víc času. Kolik to stojí, ukáže **Obecné → Info o rychlosti**, tahle čísla nám prosím pošli.

### 5.6 Tipy, co zkusit

| Scéna | Tip | Nastavení |
|---|---|---|
| **Skatepark** <br><img src="img/tip-skate.webp" width="260"> | Skate kazeta z 90. let | Efekt 1 *Rybí oko*, Efekt 2 *VHS* (síla 3), Barvy *Retro 90*, Rámeček *Kamera 90. let* |
| | Neonové obrysy | Efekt 1 *Neon*, síla 8 |
| | Komiks | Efekt 1 *Kresba*, styl *Komiks*, Barvy *Živé* |
| | Léto na 8 mm | Efekt 1 *Film*, Rámeček *8 mm film*, Vinětace 3 |

Když něco z toho nefunguje, vrať se k originálu (kapitola 6) a napiš nám přes **GitHub Issues → Test report**. Pomůže to všem.

Udělalo ti to radost? Firmware je zadarmo, ale kafe potěší: **[ko-fi.com/martinfilip](https://ko-fi.com/martinfilip)**. QR kód najdeš i v krabičce: *Obecné → Podpoř mě*.

<a href="https://ko-fi.com/martinfilip"><img src="web/kofi-qr.svg" width="150" alt="QR kód na ko-fi.com/martinfilip"></a>

★ [Hvězdička na GitHubu](https://github.com/Berwiin/M-powerplay-FX) taky pomůže.

---

## 6. Návrat zpět do původního stavu

Máš dvě možnosti. Obě se nahrávají úplně stejně jako instalace v kapitole 5.

| Soubor | Co udělá |
|---|---|
| **Originální `powerplay.bin` v2.0032.01** | Vrátí originální firmware. Nastavení se vrátí na výchozí. |
| **`powerplay-original.bin`** z kroku 3 | Vrátí přesně stav z doby zálohy, včetně nastavení. Před nahráním ho **přejmenuj zpět na `powerplay.bin`**. |

Postup:
1. Naformátuj kartu na FAT32.
2. Nakopíruj na ni jeden z těch dvou souborů pod názvem `powerplay.bin`.
3. Plně nabitý PowerPlay, vypnutý, zasuň kartu, zapni, počkej na dokončení.
4. Smaž `powerplay.bin` z karty.

---

## 7. Když něco nejde

**`DumpNor2SD.bin` má po zálohování 0 bajtů**
* Soubor se jmenuje jinak (třeba `DumpNor2SD.bin.txt`) nebo je ve složce. Oprav název a zkus to znovu.
* Karta není FAT32. Naformátuj ji (příloha) a zkus to znovu.
* Na kartě byl i `powerplay.bin`. Ten má přednost, smaž ho.

**PowerPlay se po zapnutí se zálohou zastavil a nereaguje**
* To je správně, po záloze se zastaví a tlačítkem vypnout nejde. Odpoj nabíječku, vytáhni baterii, vyndej kartu a smaž z ní `DumpNor2SD.bin`.

**Průvodce hlásí, že je to jiný soubor**
* Máš jinou verzi než 2.0032.01, nebo soubor, který už někdo upravil (třeba INVIZ REPLAY). Potřebuješ přesně originál v2.0032.01.

**Aktualizace se nespustí**
* Soubor se musí jmenovat přesně `powerplay.bin` a ležet přímo na kartě, ne ve složce.
* Karta musí být FAT32. Zkus menší kartu (32 GB a méně).

**PowerPlay nepřijme `powerplay-original.bin`**
* Použij místo něj originální `powerplay.bin` v2.0032.01. Nastavení si pak nastav ručně.

**Po instalaci se otevírá původní menu**
* Je v něm řádek **FX: ...**? Pošli nám jeho text.
* Zkontroluj verzi ve **General → Firmware Version** a zkus instalaci zopakovat.

**Obraz se seká, zamrzl nebo efekt zlobí**
* Vytáhni baterii a znovu zapni. Když máš zapnuté *Pamatovat efekty*, podrž hned po zapnutí kolečko a krabička nastartuje bez efektů.
* Napiš nám, který efekt to byl a co ukazuje **Obecné → Info o rychlosti**.

**Po instalaci PowerPlay nenaběhne (černá obrazovka)**
1. **Nepanikař a nic nerozebírej.**
2. Zkus nahrát originální `powerplay.bin` podle kapitoly 6. Aktualizaci z karty spouští obsluha SD karty, ne menu, takže může zabrat, i když zbytek nefunguje.
3. Když nepomůže ani to, zbývá nahrát zálohu přímo do paměťového čipu programátorem (třeba **CH341A** s klipem **SOIC8**). Do čipu se zapisuje **přímo soubor `DumpNor2SD.bin`** z kroku 2, ne `powerplay.bin`. To vyžaduje otevřít PowerPlay a trochu zkušeností s elektronikou. Když si nevíš rady, napiš do GitHub Issues.

**Co nikdy nedělat**
* Nevypínat a nevytahovat kartu během aktualizace.
* Nedávat na kartu soubor `mcu.bin`.
* Nenahrávat to do černého PowerPlaye SE ani Gen2 HDMI.

---

## 8. Příloha: jak naformátovat kartu na FAT32

> [!CAUTION]
> Formátování smaže všechno, co je na kartě. Nejdřív si z ní stáhni nahrávky.

**macOS** (funguje pro karty jakékoli velikosti)
1. Otevři **Disková utilita** (Cmd + mezerník, napiš Disková utilita).
2. Nahoře vlevo **Zobrazení → Zobrazit všechna zařízení**.
3. Vlevo vyber **celou kartu** (nejvyšší položku, ne oddíl pod ní).
4. Klikni **Smazat**: Formát **MS-DOS (FAT)**, Schéma **Master Boot Record**, potvrď **Smazat**.

**Windows, karta 32 GB nebo menší**
1. V Průzkumníkovi pravé tlačítko na kartu → **Formátovat**.
2. Systém souborů **FAT32**, zaškrtni **Rychlé formátování**, klikni **Spustit**.

**Windows, karta větší než 32 GB**
* Windows tuhle kartu na FAT32 sám nenaformátuje (nabízí jen exFAT). Nejjednodušší je použít kartu 32 GB nebo menší, případně ji naformátovat na Macu, nebo použít nástroj na formátování FAT32 jiného výrobce.
