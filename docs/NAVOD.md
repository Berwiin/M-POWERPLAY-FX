# M-powerplay-FX: návod krok za krokem

> [!NOTE]
> Všechny kroky tě provede **[webový průvodce](https://berwiin.github.io/M-powerplay-FX/)** (umí česky). Tady je totéž podrobněji.
>
> **Verze 0.5 je ověřená na skutečném bílém PowerPlayi.** Verze 0.6 je nová, prošla všemi testy v emulátoru, ale na zařízení ji zatím nikdo nepotvrdil.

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
1. **Udělal jsi krok 2 a 3?** Máš zálohu na dvou místech a patcher hlásil COMPATIBLE? Jestli ne, vrať se.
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
3. Asi sekundu po obraze se načtou efekty. Na stránce **Dvr** má být *Effect* a pod ním další položky (30 celkem), na stránce **General** přibyl *Language*, *Menu Colour*, *Select Colour* a *Icons*.
   Kdyby místo *Effect* svítilo **FX: ...**, efekty se nenačetly a krabička funguje jako originál. Pošli nám ten text.
4. Češtinu zapneš v **General → Language → Čeština**.
5. Nejdřív zkus něco lehkého: **Effect → B&W**. Pak nahraj krátké video a pusť si ho.
6. Potom zkoušej další efekty.

### 5.4 Ovládání

| Co uděláš v živém obraze | Co se stane |
|---|---|
| Kolečko dolů | další efekt |
| Kolečko nahoru | předchozí efekt |
| Podržet kolečko nahoru | silnější efekt |
| Podržet kolečko dolů | slabší efekt |

* Název efektu se na chvíli ukáže jen na displeji, do nahrávky se nedostane.
* Efekty, Look, Contrast, Vignette i Overlay jsou vidět **na displeji i v nahrávce**.
* Kdyby ti kolečko překáželo, vypni ho v menu: **Dvr → Wheel → Off**.
* **Po vypnutí a zapnutí jsou všechny efekty vypnuté.** Je to schválně: kdyby nějaký efekt zlobil, stačí vytáhnout baterii a znovu zapnout.
* **Overlay → Info** ukáže velikost obrazu a kolik milisekund zabere jeden snímek. Tenhle údaj nám prosím pošli.

### 5.5 Co je v menu

| Položka | Co dělá |
|---|---|
| **Effect, FX Style** | efekt a jeho podoba. Mozaika má 12 tvarů, kaleidoskop 12 zrcadlení, glitch 6 druhů |
| **Effect 2, Effect 3** | další efekty, skládají se na sebe v tomhle pořadí. Každý má svůj styl |
| **FX Strength** | síla pro všechny najednou |
| **Auto FX** | střídá efekty sám po 5 s až 1 min, nebo s každým klipem |
| **FX Reset → Yes** | vypne všechno |
| **Look, Contrast, Vignette, Zoom** | barvy, kontrast, tmavé rohy, přiblížení |
| **Overlay** | REC, čas, přetáčení, hledáček, pruhy |
| **Frame** | filmy (35, 16, 8 mm, 50. léta, hořící), staré kamery, televize, dětský foťák a telefon |
| **Title, Title Style, Title Place** | tvoje titulky, 12 podob, umístění. Animace začne znovu se začátkem nahrávání |
| **Histogram** | jen na displeji |
| **Bitrate, Frame Rate, Mic Volume** | kvalita nahrávky, 60P/50P nebo 30P/25P, mikrofon v dB. Bitrate a snímky platí od další nahrávky |
| **Icons** (General) | roh, ve kterém se ukazuje, co je zapnuté |
| **Menu Colour, Select Colour** (General) | barva menu a vybraného řádku |

> [!TIP]
> Tři efekty najednou jsou pro čip hodně práce. Když nestíhá, sám ubere na jemnosti. Přepnutím na **30P / 25P** má dvakrát víc času.

Když něco z toho nefunguje, vrať se k originálu (kapitola 6) a napiš nám přes **GitHub Issues → Test report**. Pomůže to všem.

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

**Po instalaci nejsou nové položky v menu**
* Zkontroluj verzi ve **General → Firmware Version** a zkus instalaci zopakovat.

**Obraz se seká, zamrzl nebo efekt zlobí**
* Vytáhni baterii a znovu zapni. Všechny efekty jsou po zapnutí vypnuté.
* Napiš nám, který efekt to byl a co ukazuje **Overlay → Info**.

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
