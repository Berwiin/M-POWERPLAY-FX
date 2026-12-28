# M-POWERPLAY-FX: návod krok za krokem

<b>Jazyk:</b> &nbsp;<a href="MANUAL.md">English</a> &nbsp;|&nbsp; <b>Čeština</b> &nbsp;|&nbsp; <a href="MANUAL.es.md">Español</a> &nbsp;|&nbsp; <a href="MANUAL.de.md">Deutsch</a> &nbsp;|&nbsp; <a href="MANUAL.fr.md">Français</a> &nbsp;|&nbsp; <a href="MANUAL.pl.md">Polski</a> &nbsp;|&nbsp; <a href="MANUAL.zh.md">中文</a>

> [!NOTE]
> **[Webový průvodce](https://theberwin.github.io/M-POWERPLAY-FX/?lang=cs)** vede všemi kroky a v **[demu](https://theberwin.github.io/M-POWERPLAY-FX/demo.html?lang=cs)** lze vyzkoušet celé menu. Zde jsou podrobnosti. **Verze 1.1.1 běží na skutečném bílém PowerPlayi.** Verze 1.2.0 prošla všemi testy v emulátoru, zkouška na zařízení ji teprve čeká.

> [!WARNING]
> Upravený firmware může zařízení poškodit. Použití je na vlastní riziko. Projekt nemá nic společného s firmou ImmersionRC.
> **Krok 2 (záloha) se nesmí přeskočit.**

---

1. [Co je potřeba](#s1)
2. [Záloha PowerPlaye (nejdůležitější krok)](#s2)
3. [Kontrola, že zařízení je podporované](#s3)
4. [Výroba upraveného firmwaru](#s4)
5. [Instalace a ovládání](#s5)
6. [Návrat do původního stavu](#s6)
7. [Řešení potíží](#s7)
8. [Příloha: formátování karty na FAT32](#s8)

---

<a id="s1"></a>

## 1. Co je potřeba

| Co | Proč |
|---|---|
| **PowerPlay, který má v menu `0002.0032.0001`** | Bílý funguje. Černý se stejným údajem by měl fungovat také, ale **není to odzkoušené**. Černý SE (`RS_M860`) a verze s HDMI (`RS_M860_HDMI`) **zatím nejsou podporované**, mají jiný čip a tento soubor by je zničil. Pokud tento model vlastníte a chcete to na něm vyzkoušet, ozvěte se. Zdrojový kód vám pošlu ([Ozvat se na GitHubu](https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=other_model.md)). |
| **Firmware v2.0032.01 na PowerPlayi** | Verze je uvedena v původním menu: **General → Firmware Version**. |
| **Originální `powerplay.bin` v2.0032.01** | Z něj se upravený firmware vyrobí. [Ke stažení u výrobce](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544). |
| **microSD karta, 32 GB nebo menší** | Musí být na **FAT32**. Formátování ji smaže, takže na ní nesmí být nic důležitého. |
| **Čtečka SD karet** | Na kopírování souborů. |
| **Nabíječka nebo nabitá baterie** | Během aktualizace se nesmí vypnout napájení. |
| **Průvodce** | Na [webu](https://theberwin.github.io/M-POWERPLAY-FX/?lang=cs), v každém prohlížeči včetně telefonu. |

> [!TIP]
> Ve Windows je vhodné zapnout přípony souborů: v Průzkumníkovi **Zobrazit → Zobrazit → Přípony názvů souborů**. Jinak se snadno stane, že soubor bude ve skutečnosti `DumpNor2SD.bin.txt` a záloha se nespustí.

---

<a id="s2"></a>

## 2. Záloha PowerPlaye (nejdůležitější krok)

PowerPlay má skrytou funkci, která zkopíruje **celou svou paměť** na SD kartu. Do zařízení se přitom nic nezapisuje, jen se z něj čte. Tato záloha je pojistka pro všechny další kroky.

### 2.1 Příprava karty

1. Karta musí být ve formátu FAT32 ([příloha](#s8)). Pokud už je, nic se mazat nemusí: `DCIM` (videa) a `IndexData.txt` (číslo posledního videa) mohou zůstat. Nic jiného na ní být nesmí, hlavně ne `powerplay.bin`.
2. Na kartě **nesmí být** soubor `powerplay.bin`. Jinak by PowerPlay místo zálohy začal aktualizovat.

### 2.2 Prázdný soubor `DumpNor2SD.bin`

Soubor umí uložit webový průvodce. Při ručním vytvoření musí ležet přímo na kartě, ne ve složce, a jmenovat se **přesně** `DumpNor2SD.bin`.

**Windows**
1. Otevřít kartu v Průzkumníkovi.
2. Pravé tlačítko do prázdného místa, **Nový → Textový dokument**.
3. Přejmenovat soubor na `DumpNor2SD.bin` a změnu přípony potvrdit **Ano**.
4. Zkontrolovat, že se **nejmenuje** `DumpNor2SD.bin.txt`.

**macOS**
1. Otevřít **Terminál** (Cmd + mezerník, napsat Terminál).
2. Napsat `touch ` s mezerou na konci, přetáhnout do okna ikonu karty, dopsat `/DumpNor2SD.bin` a stisknout Enter. Výsledek vypadá takto:
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. Ve Finderu zkontrolovat, že na kartě je `DumpNor2SD.bin` s velikostí 0 bajtů.

### 2.3 Záloha

1. Bezpečně odpojit kartu od počítače.
2. PowerPlay musí být **vypnutý**. Zasunout do něj kartu.
3. Připojit nabíječku nebo nasadit nabitou baterii.
4. **Zapnout PowerPlay.** Začne kopírovat paměť na kartu.
5. **Počkat alespoň 2 minuty** a nic neovládat. Na displeji se poté objeví, že záloha (dump) proběhla v pořádku.
6. Displej pak **zůstane stát** (svítí zelené písmeno D) a PowerPlay **nejde vypnout tlačítkem**. To je normální.
7. **Pozor: baterii lze vytáhnout až po dokončení zálohy**, tedy když na displeji svítí Dump NOR to SD OK. Potom **odpojit nabíječku, vytáhnout baterii** a vyndat kartu.

### 2.4 Uložení zálohy na bezpečné místo

1. Vložit kartu do počítače.
2. `DumpNor2SD.bin` musí mít teď přesně **8 388 608 bajtů** (8 MB). Když má 0 bajtů, záloha neproběhla ([kapitola 7](#s7)).
3. **Zkopírovat soubor na dvě různá místa**, například do počítače a na cloud nebo flash disk.
4. **Smazat `DumpNor2SD.bin` z karty.** Jinak PowerPlay při každém zapnutí znovu zálohuje a zastaví se.

---

<a id="s3"></a>

## 3. Kontrola, že zařízení je podporované

1. Otevřít průvodce a přejít na krok **Kontrola zálohy**.
2. Přetáhnout zálohu do rámečku.

| Výsledek | Co dělat |
|---|---|
| **Sedí** | Lze pokračovat. |
| **Nesedí** | **Konec. Nic nenahrávat.** Zařízení má jiný firmware nebo jiný hardware. |

3. Ihned uložit také **soubor pro obnovu**. Stáhne se `powerplay-original.bin`, který vrací PowerPlay **přesně do stavu při záloze**, včetně nastavení. Patří k záloze.

---

<a id="s4"></a>

## 4. Výroba upraveného firmwaru

1. Krok **Originální firmware**: přetáhnout originální `powerplay.bin` v2.0032.01. Hlášení o jiném souboru znamená jinou verzi nebo již upravený firmware. Pokud soubor nelze stáhnout, slouží tlačítko **Použít zálohu**: záloha z kapitoly 2 obsahuje stejný firmware a průvodce si ho vezme z ní.
2. Krok **Jazyk menu**: angličtina je tam od začátku. Kterýkoli z dalších deseti jazyků lze přidat i odebrat, angličtinu také, pokud zůstane jiný. Pod tím se volí jazyk po zapnutí, používá ho i nápis dole na úvodní obrazovce.
2. Krok **Titulky**: pět míst, stejných jako na PowerPlayi. *Titulky 1* jsou v jazyce menu, *Titulky 2* anglicky a *Titulky 3* jsou prázdné pro 15 vlastních nápisů. Každý nápis, jazyk i písmo lze změnit. Poslední dvě místa jsou na nálepky: každá ze 70 se zapne nebo vypne kliknutím. Místo pro úvodní video je vždy rezervováno.
3. V kroku **Výroba firmwaru** otevře tlačítko **Úvodní obrazovka** nepovinnou část: co se ukáže po zapnutí. Bez změny je to show s laserem. Místo ní lze vložit vlastní obrázek nebo video. Video může mít 3 vteřiny: rámeček se posune na požadovaný kousek a nastaví se délka. Průvodce ho sám upraví, aby se vešel do paměti. Nejlépe vypadají krátké a klidné záběry.
4. Krok **Výroba firmwaru**: jedno kliknutí a uloží se nový `powerplay.bin`.

> [!NOTE]
> Průvodce běží jen v prohlížeči, nic se nikam neodesílá.

---

<a id="s5"></a>

## 5. Instalace a ovládání

### 5.1 Příprava

1. **Kapitoly 2 a 3 musí být hotové:** záloha na dvou místech a kontrola s výsledkem Sedí.
2. PowerPlay **plně nabít** a nechat připojenou nabíječku.
3. Karta musí být na FAT32. Kartu, která v PowerPlayi již funguje, není potřeba formátovat.
4. Na kartu nakopírovat upravený `powerplay.bin`. `DCIM` a `IndexData.txt` na ní mohou zůstat, nic se nemusí mazat. Na kartě smí být jen jeden soubor `.bin`:
   * přímo na kartu, ne do složky,
   * název přesně `powerplay.bin`,
   * na kartě **nesmí být** `mcu.bin` ani `DumpNor2SD.bin`.
5. Bezpečně odpojit kartu.

### 5.2 Nahrání

1. Do vypnutého PowerPlaye zasunout kartu.
2. Zapnout ho. Na displeji je *Write ARM Firmware* a ukazatel průběhu.
3. **Během aktualizace do zařízení nezasahovat:** nevypínat, nevytahovat kartu, neodpojovat napájení. Počkat, dokud se zařízení samo nespustí nebo nevypne (2 až 5 minut).
4. Potom se samo vypne. To je v pořádku, stačí ho znovu zapnout.
5. Soubor `powerplay.bin` smaže PowerPlay z karty sám. Pokud by na ní zůstal, je nutné ho smazat, aby se aktualizace neopakovala.

### 5.3 Co zkontrolovat po instalaci

1. Po zapnutí je vidět živý obraz.
2. Nastavení se po aktualizaci vrací na výchozí hodnoty. Zkontrolovat je třeba **datum, čas a kvalitu videa**.
3. Nejdřív se ukáže úvodní show (kterékoli tlačítko ji přeskočí), pak živý obraz. V menu je vlevo devět ikon a vedle nich řádky. Pokud se místo toho otevře původní modré menu s řádkem **FX: ...**, efekty se nenačetly a zařízení funguje jako originál. Text řádku pomůže při hlášení chyby.
4. **Jazyk:** je nastavený ten, který byl zvolen v průvodci. Změnit ho lze kdykoli v poslední záložce (ozubené kolečko), řádek **Language → Čeština**.
5. Pro první zkoušku je vhodný jednoduchý efekt: *Efekt 1* → *Černobílá*, krátké video a jeho přehrání.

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
* **Kolečko mimo menu.** *Obecné* → *Kolečko mimo menu*. Vše k němu je na jedné stránce, kterou otevře OK na tomto řádku. *Efekt 1*: točení prochází efekty, podržení mění sílu. *Efekty na kolečku* určí které, *Pořadí efektů* nastaví, zda jdou po pořadě, nebo na střídačku. *Makra*: otočení doleva, otočení doprava, držení vlevo a držení vpravo spustí každé svůj zvolený efekt, stejný pohyb znovu ho vypne. *Vypnuto*: kolečko tam nic nedělá. Jde o experimentální funkci, která nemusí na každém zařízení fungovat.
* **Nastavení zařízení zůstane vždycky:** jazyk, barvy, ikony, zvuky, mikrofon, datový tok a tak dál.
* **U efektů lze zvolit:** *Obecné* → *Pamatovat efekty*.
  * **Vypnuto** (výchozí): každé zapnutí začíná s čistým obrazem.
  * **Zapnuto**: efekty, barvy obrazu, rámeček i titulek se vrátí asi tři sekundy po zapnutí. Zařízení je třeba vypínat tlačítkem, při vytažení baterie se uloží jen to, co bylo nastaveno v menu.
* Pokud zapamatovaný efekt působí potíže, **podržení kolečka hned po zapnutí** spustí zařízení bez něj.

### 5.5 Menu

<img src="img/cs/walk.webp" width="480" alt="Menu">

| Tlačítko | Co dělá |
|---|---|
| Kolečko | o řádek dál. Za posledním řádkem pokračuje další záložka |
| Stisk kolečka | otevře seznam nebo posuvník, potvrdí volbu |
| Menu (zpět) | ze seznamu zpátky beze změny, z řádků na ikony, z ikon ven |

V seznamu je **změna vidět hned v obraze**, ještě před potvrzením. Tečka značí, co je právě nastavené. Menu se otevře tam, kde bylo zavřeno. Tečka u ikony záložky znamená, že je v ní něco zapnuté. Při výběru titulku, jeho stylu nebo místa se seznam zkrátí a uhne, takže titulek zůstane vidět.

**Posuvníky** se otevřou jako proužek dole, takže je vidět celý obraz. Kolečko doprava je více, doleva méně, stisk potvrdí, zpět vrátí původní hodnotu.

**Ikony v obraze.** V rohu je vidět, co je zapnuté. Číslo 1 až 5 na ikoně je číslo efektu v menu. Roh lze zvolit nebo ikony vypnout: *Displej* → *Ikony*.

**Rámečky kamer, telefonu a televize** mají *Přiblížení*: od celého přístroje až po samotný rámeček kolem jeho displeje.

| Záložka | Co v ní je |
|---|---|
| **Soubory** | videa s náhledem: přehrát, zamknout, smazat. Původní přehrávač, smazat vše, formát, volné místo |
| **Obraz** | barvy, jas, kontrast, sytost, odstín od zelené po fialovou, vinětace černá nebo bílá, zoom. Červené tlačítko na konci vrátí výchozí hodnoty |
| **Efekty** | pět míst vedle sebe pro pět efektů na sobě. Stisk místa rozbalí efekt, styl a sílu, tlačítko zpět ho zavře a místo ukazuje ikonu. Pod nimi je automatické střídání a červené tlačítko, které vypne všechny efekty |
| **Překryvy** | rámeček a jeho přiblížení, obrazovka televize přes všechno, nápisy v obraze, náhodné rušení, začátek a konec klipu. Červené tlačítko na konci je všechny vypne |
| **Titulky** | pět míst vedle sebe: tři titulky se stylem a místem, dvě nálepky s velikostí a místem. Ve videu můžou být všechny najednou. Červené tlačítko je vypne |
| **Nahrávání** | režim, kvalita, datový tok, snímky za sekundu (60, 30 NTSC, 50, 25 PAL, 24 kino nebo vlastní od 1 do 60), proti poskakování, délka klipu, časosběr. Datový tok a snímky platí od další nahrávky |
| **Zvuk** | nahrávání zvuku, mikrofon v dB, pípnutí na začátku a na konci, pípnutí jednou za pár minut, které připomene, že se pořád nahrává, pípání tlačítek |
| **Displej** | ikony, histogram (i v RGB), úroveň zvuku v dB, místo pro REC a časomíru, info o rychlosti |
| **Obecné** | vysvětlení ikon, jazyk, barvy a průhlednost menu, vysvětlivky vedle menu, kolečko, pamatovat efekty, úvodní show, automatické vypnutí, hodiny, verze s QR kódem, podpora projektu, reset |

**Soubory.** Nejnovější video je nahoře. Stisk kolečka na videu nabídne *Přehrát*, *Zamknout* a *Smazat*. Zamčené video přežije i *Smazat vše*. *Smazat vše* a *Formát SD* lze potvrdit až po pěti vteřinách a pak se otázka zopakuje. Čára dole ukazuje, jak je karta plná. Z přehrávače se odchází zpátky do seznamu.

**Pípání.** Jedno pípnutí znamená start, dvě konec. V záložce *Zvuk* lze pro obojí zvlášť zvolit jedno, dvě nebo žádné a hned se ozve. Pípá se před začátkem nahrávání a po jeho konci, takže ve videu nic není. Jiná délka, tón ani počet nejdou, pípák v PowerPlayi zná jen tyhle dva signály.

**Rušení.** Digitální glitch nebo šum z kazety přijde sám a pokaždé vypadá jinak. *Jak často* jde od pár vteřin po několik minut, třeba každých 5 až 15 s, a *Jak silné* je posuvník.

**Histogram a úroveň zvuku.** Vlevo je tma, vpravo světlo. Červený sloupec úplně vpravo znamená vypálenou bílou, úplně vlevo ztracenou černou. Úroveň zvuku má stupnici jako na kameře: zelená je v pořádku, žlutá je hlasitá, červená už moc. Ukazatel může být dole, nahoře, nebo nastojato vlevo či vpravo, a histogram nikdy nezakryje.

**Význam ikon.** *Obecné* → *Co znamenají ikony* ukáže všechny ikony s názvy podle abecedy. Přeškrtnuté oko vedle nadpisu *Displej* říká, že vše v této záložce je jen na displeji a na videu nebude.

**Snímky za sekundu.** Kolik jich je, určuje kamera: NTSC (Amerika, Japonsko) jich posílá 60 za sekundu, PAL (Evropa) 50. PowerPlay může nahrát všechny nebo méně, nikdy více. Nejplynulejší jsou čísla dané normy: u NTSC 60 nebo 30, u PAL 50 nebo 25. *Vlastní* otevře posuvník od 1 do 60: pod 24 má soubor stále běžnou frekvenci, takže ho otevře každý přehrávač, a jen obraz se mění méně často. Blikání světel zde vyřešit nelze, záleží na závěrce kamery: v Evropě je vhodná kamera PAL, v Americe NTSC.

**Proti poskakování.** Analogová kamera posílá každý snímek ve dvou půlkách a jedna z nich patří o řádek níž. Původní firmware ukazuje obě ve stejné výšce, a obraz se proto chvěje nahoru a dolů. *Nahrávání* → *Proti poskakování* pozná, která půlka je která, a posune ji na místo. Zapnuté je od začátku a týká se jen 60 / 50 fps.

**Automatické vypnutí.** *Obecné* → *Automat. vypnutí*. Po zvolené době bez signálu z kamery, bez zvuku a bez tlačítek se PowerPlay sám vypne. Zrnění bez kamery se za obraz nepočítá. Deset vteřin předtím se zobrazí upozornění a při nahrávání se nevypne nikdy.

**Auto FX** ukazuje vždy jen jeden z efektů na místech 1 až 5 a sám ho mění. *Interval*: pevný čas od 1 do 60 vteřin, náhodný mezi *Od* a *Do*, nebo s každým klipem. *Pořadí*: 1 až 5, 5 až 1 nebo náhodně. Prázdná místa vynechá.

> [!TIP]
> Pět efektů najednou je pro čip hodně práce. Když nestíhá, počítá méně řádků nebo jen každý druhý snímek. **30 / 25 fps** mu dá dvakrát více času. *Displej* → *Info o rychlosti* ukáže vytížení. Tato čísla jsou užitečná v hlášení.

### 5.6 Co zkusit

Dvanáct receptů s ukázkami je na [hlavní stránce](README.cs.md).

---

<a id="s6"></a>

## 6. Návrat do původního stavu

Obě možnosti se nahrávají úplně stejně jako instalace v kapitole 5. Průvodce má pro návrat stránku **Zpět k originálu** pod posledním krokem: po vložení zálohy uloží hotový `powerplay.bin`.

| Soubor | Co udělá |
|---|---|
| **Originální `powerplay.bin` v2.0032.01** | Vrátí originální firmware. Nastavení se vrátí na výchozí. |
| **`powerplay-original.bin` z kapitoly 3** | Vrátí přesně stav z doby zálohy, včetně nastavení. Před nahráním je nutné ho **přejmenovat zpět na `powerplay.bin`**. |

1. Naformátovat kartu na FAT32.
2. Nakopírovat na ni jeden z těchto dvou souborů pod názvem `powerplay.bin`.
3. Do plně nabitého a vypnutého PowerPlaye zasunout kartu, zapnout ho a počkat na dokončení.
4. Soubor `powerplay.bin` smaže PowerPlay z karty sám. Pokud by na ní zůstal, je nutné ho smazat, aby se aktualizace neopakovala.

---

<a id="s7"></a>

## 7. Řešení potíží

**`DumpNor2SD.bin` má po zálohování 0 bajtů**
* Soubor se jmenuje jinak (například `DumpNor2SD.bin.txt`) nebo je ve složce. Po opravě stačí zálohu zopakovat.
* Karta není FAT32. Je potřeba ji naformátovat ([příloha](#s8)).
* Na kartě byl i `powerplay.bin`. Ten má přednost, je nutné ho smazat.

**PowerPlay se po záloze zastavil a nereaguje**
* To je správně, tlačítko v tu chvíli nefunguje. Odpojit nabíječku, vytáhnout baterii, vyndat kartu a smazat z ní `DumpNor2SD.bin`.

**Průvodce hlásí, že je to jiný soubor**
* Jde o jinou verzi než 2.0032.01 nebo o soubor, který již někdo upravil (například INVIZ REPLAY). Potřebný je přesně originál v2.0032.01.

**Aktualizace se nespustí**
* Soubor se musí jmenovat přesně `powerplay.bin` a ležet přímo na kartě.
* Karta musí být FAT32. Doporučená velikost je 32 GB nebo menší.

**PowerPlay nepřijme `powerplay-original.bin`**
* Místo něj použít originální `powerplay.bin` v2.0032.01 a nastavení obnovit ručně.

**Po instalaci se otevírá původní menu**
* Pokud je v něm řádek **FX: ...**, jeho text patří do hlášení na GitHubu.
* Zkontrolovat **General → Firmware Version** a instalaci zopakovat.

**Obraz se seká, zamrzl nebo efekt působí potíže**
* Vytáhnout baterii a znovu zapnout. Se zapnutým *Pamatovat efekty* hned po zapnutí podržet kolečko.
* Do hlášení patří název efektu a údaj z *Displej* → *Info o rychlosti*.

**Po instalaci PowerPlay nenaběhne (černá obrazovka)**
1. **Zařízení nerozebírat.**
2. Nahrát originální `powerplay.bin` (kapitola 6). Aktualizaci z karty spouští obsluha karty, ne menu, takže může fungovat, i když zbytek nefunguje.
3. Pokud nepomůže ani to, zbývá nahrát zálohu přímo do paměťového čipu programátorem (například **CH341A** s klipem **SOIC8**). Zapisuje se přímo soubor **`DumpNor2SD.bin`**, ne `powerplay.bin`. Postup vyžaduje otevření PowerPlaye a zkušenost s elektronikou. Dotazy lze položit na GitHubu.

**Čemu se vyhnout**
* nevypínat a nevytahovat kartu během aktualizace,
* nedávat na kartu soubor `mcu.bin`,
* nenahrávat tento firmware do černého PowerPlaye SE ani Gen2 HDMI.

**Jiný problém nebo přání? Stačí krátká zpráva na GitHubu:**

<b><a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=problem.md">Nahlásit problém</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=effect_request.md">Požádat o efekt</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=test_report.md">Nahlásit výsledek</a></b>

---

<a id="s8"></a>

## 8. Příloha: formátování karty na FAT32

> [!CAUTION]
> Formátování smaže všechno, co je na kartě. Nahrávky je nutné nejdřív zkopírovat jinam.

**macOS**
1. Otevřít **Diskovou utilitu**.
2. **Zobrazení → Zobrazit všechna zařízení**.
3. Vlevo vybrat **celou kartu** (nejvyšší položku, ne oddíl pod ní).
4. **Smazat**: Formát **MS-DOS (FAT)**, Schéma **Master Boot Record**, potvrdit **Smazat**.

**Windows, karta 32 GB nebo menší**
1. V Průzkumníkovi pravé tlačítko na kartu, **Formátovat**.
2. Systém souborů **FAT32**, zaškrtnout **Rychlé formátování**, kliknout na **Spustit**.

**Windows, větší karta**
* Windows pro ni nabízí jen exFAT. Nejjednodušší je karta 32 GB nebo menší, formátování na Macu nebo samostatný nástroj na FAT32.

---

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="img/cs/kofi.svg" width="760" alt="ko-fi.com/martinfilip"></a></p>

<p align="center"><a href="https://github.com/TheBerwin/M-POWERPLAY-FX"><img src="img/cs/star.svg" width="760" alt="Pomůže i hvězdička na GitHubu."></a></p>
