# M-powerplay-FX: návod krok za krokem

> [!WARNING]
> **Tohle je zatím jen testovací projekt. Na skutečném PowerPlayi to nikdo nevyzkoušel.**
> Upravený firmware může zařízení nevratně poškodit (brick). Děláš to na vlastní riziko.
> Projekt nemá nic společného s firmou ImmersionRC.
>
> Návod má pět kroků. **Žádný nepřeskakuj, hlavně ne krok 2 (záloha).**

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
| **Originální soubor `powerplay.bin` v2.0032.01** | Z něj si upravený firmware vyrobíš. Stáhni ho od ImmersionRC nebo použij ten, který už máš. |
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
5. **Počkej aspoň 2 minuty** a na nic nesahej. Obrazovka může zůstat černá nebo zamrzlá, to je v pořádku. Po zálohování se zařízení samo zastaví.
6. Vypni PowerPlay a vyndej kartu.

### 2.4 Ulož si zálohu na bezpečné místo

1. Vlož kartu do počítače.
2. Soubor `DumpNor2SD.bin` musí mít teď kolem **8 MB**. Když má 0 bajtů, záloha neproběhla (viz [kapitola 7](#7-když-něco-nejde)).
3. **Zkopíruj ho na dvě různá místa**, třeba do počítače a na cloud nebo flashku. Přejmenuj kopie třeba na `muj-powerplay-zaloha.bin`.
4. **Smaž `DumpNor2SD.bin` z karty.** Pokud ho tam necháš, PowerPlay při každém zapnutí znovu zálohuje a zastaví se.

---

## 3. Kontrola, že to je pro tvůj PowerPlay

1. Otevři patcher (dvojklik na `M-powerplay-FX-patcher.html`, nebo webová stránka).
2. V sekci **STEP 0** přetáhni do rámečku svou zálohu (nebo na rámeček klikni a vyber ji).
3. Patcher porovná zálohu s firmwarem, pro který je úprava udělaná:

| Výsledek | Co dělat |
|---|---|
| **COMPATIBLE**, obě řádky IDENTICAL | Můžeš pokračovat. |
| **NOT COMPATIBLE** | **Konec. Nic nenahrávej.** Tvůj PowerPlay má jiný firmware nebo jiný hardware. |

4. Hned teď si v patcheru klikni na **Download restore file**. Stáhne se `powerplay.bin`, který vrací tvůj PowerPlay **přesně do dnešního stavu**, včetně nastavení. Přejmenuj ho na `powerplay-NAVRAT.bin` a ulož k záloze.

---

## 4. Výroba upraveného firmwaru

1. V patcheru v sekci **STEP 1** přetáhni do rámečku **originální** `powerplay.bin` v2.0032.01.
2. Musí se objevit zelená zpráva *Stock firmware v2.0032.01 recognised*. Když se objeví červená, máš jiný soubor (jinou verzi, nebo už upravený).
3. Vyber verzi:
   * **main**: doporučená. Přidá nastavení kamery na stránku Dvr a menu Effect se 14 efekty.
   * **scan**: pro testery. Stejné menu, ale v Effect je zbylých 10 efektů čipu, aby šlo projít všech 24.
4. Klikni na **Download modified powerplay.bin**. Stáhne se soubor `powerplay.bin`.

> [!NOTE]
> Patcher běží jen v tvém prohlížeči, nic se nikam neodesílá. Funguje i bez internetu.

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
2. Zapni ho. Začne aktualizace.
3. **Během aktualizace nic nedělej:** nevypínej, nevytahuj kartu, neodpojuj napájení. Počkej, dokud se zařízení samo nespustí nebo nevypne (počítej klidně 2 až 5 minut).
4. Pokud se PowerPlay po aktualizaci vypne, zapni ho znovu.
5. Vypni ho, vyndej kartu a na počítači z ní **smaž `powerplay.bin`**, aby se aktualizace neopakovala.

### 5.3 Co zkontrolovat po instalaci
1. Naběhne PowerPlay a vidíš živý obraz z kamery?
2. Nastavení menu se po aktualizaci vrací na výchozí hodnoty. Zkontroluj **datum, čas a kvalitu videa**.
3. Na stránce **Dvr** jsou nové položky: Effect, Color, Contrast, Saturation, Sharpness, Gamma, Movie Quality, Sound Record, MIC Sensitivity, Movie Clip Time, Video Time Lapse.
4. Zkus **Effect** a jednotlivé efekty.
5. Nahraj krátké video a pusť si ho.

Když něco z toho nefunguje, vrať se k originálu (kapitola 6) a napiš nám přes **GitHub Issues → Test report**. Pomůže to všem.

---

## 6. Návrat zpět do původního stavu

Máš dvě možnosti. Obě se nahrávají úplně stejně jako instalace v kapitole 5.

| Soubor | Co udělá |
|---|---|
| **Originální `powerplay.bin` v2.0032.01** | Vrátí originální firmware. Nastavení se vrátí na výchozí. |
| **`powerplay-NAVRAT.bin`** z kroku 3 | Vrátí přesně stav z doby zálohy, včetně nastavení. Před nahráním ho **přejmenuj zpět na `powerplay.bin`**. |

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
* To je správně, po záloze se zastaví. Vypni ho, vyndej kartu a smaž z ní `DumpNor2SD.bin`.

**Patcher hlásí, že to není originální firmware**
* Máš jinou verzi než 2.0032.01, nebo soubor, který už někdo upravil (třeba INVIZ REPLAY). Potřebuješ přesně originál v2.0032.01.

**Aktualizace se nespustí**
* Soubor se musí jmenovat přesně `powerplay.bin` a ležet přímo na kartě, ne ve složce.
* Karta musí být FAT32. Zkus menší kartu (32 GB a méně).

**PowerPlay nepřijme `powerplay-NAVRAT.bin`**
* Použij místo něj originální `powerplay.bin` v2.0032.01. Nastavení si pak nastav ručně.

**Po instalaci nejsou nové položky v menu**
* Zkontroluj verzi ve **General → Firmware Version** a zkus instalaci zopakovat.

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
