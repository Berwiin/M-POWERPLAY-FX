# M-POWERPLAY-FX: Handbuch Schritt für Schritt

<b>Wähle deine Sprache:</b> &nbsp;<a href="MANUAL.md">English</a> &nbsp;|&nbsp; <a href="NAVOD.md">Čeština</a> &nbsp;|&nbsp; <a href="MANUAL.es.md">Español</a> &nbsp;|&nbsp; <b>Deutsch</b> &nbsp;|&nbsp; <a href="MANUAL.fr.md">Français</a> &nbsp;|&nbsp; <a href="MANUAL.pl.md">Polski</a> &nbsp;|&nbsp; <a href="MANUAL.zh.md">中文</a>

> [!NOTE]
> Die **[Web-Anleitung](https://theberwin.github.io/M-POWERPLAY-FX/?lang=de)** führt dich durch alle Schritte, und in der **[Demo](https://theberwin.github.io/M-POWERPLAY-FX/demo.html?lang=de)** probierst du das ganze Menü aus. Hier stehen die Einzelheiten. **Version 1.1.1 läuft auf einem echten weißen PowerPlay.** Version 1.2.0 hat alle Tests im Emulator bestanden, der Test am Gerät steht noch aus.

> [!WARNING]
> Geänderte Firmware kann das Gerät beschädigen. Du machst das auf eigenes Risiko. Keine Verbindung zu ImmersionRC.
> **Überspring auf keinen Fall Schritt 2 (Backup).**

---

1. [Was du brauchst](#s1)
2. [Backup deines PowerPlay (der wichtigste Schritt)](#s2)
3. [Prüfen, ob es zu deinem PowerPlay passt](#s3)
4. [Geänderte Firmware erzeugen](#s4)
5. [Aufspielen und bedienen](#s5)
6. [Zurück zum Original](#s6)
7. [Wenn etwas nicht klappt](#s7)
8. [Anhang: Karte als FAT32 formatieren](#s8)

---

<a id="s1"></a>

## 1. Was du brauchst

| Was | Warum |
|---|---|
| **PowerPlay, in dessen Menü `0002.0032.0001` steht** | Der weiße funktioniert. Ein schwarzer mit derselben Zeile sollte es auch, das ist aber **nicht getestet**, weil ich keinen besitze. Der schwarze SE (`RS_M860`) und der mit HDMI (`RS_M860_HDMI`) werden **noch nicht unterstützt**, sie haben einen anderen Chip und diese Datei würde sie zerstören. Wer dieses Modell besitzt und es ausprobieren möchte, kann sich gerne melden. Den Quellcode schicke ich zu ([Auf GitHub melden](https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=other_model.md)). |
| **Firmware v2.0032.01 auf dem PowerPlay** | Zu sehen im Originalmenü: **General → Firmware Version**. |
| **Die originale `powerplay.bin` v2.0032.01** | Daraus entsteht die geänderte Firmware. [Beim Hersteller herunterladen](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544) oder die Datei nehmen, die du schon hast. |
| **microSD-Karte, 32 GB oder kleiner** | Muss **FAT32** sein. Formatieren löscht sie, also nichts Wichtiges darauf lassen. |
| **SD-Kartenleser** | Zum Kopieren der Dateien. |
| **Ladegerät oder geladener Akku** | Während des Updates darf der Strom nicht ausfallen. |
| **Die Anleitung** | Im [Web](https://theberwin.github.io/M-POWERPLAY-FX/?lang=de), in jedem Browser, auch am Handy. |

> [!TIP]
> Schalte unter Windows die Dateiendungen ein: im Explorer **Anzeigen → Einblenden → Dateinamenerweiterungen**. Sonst heißt eine Datei schnell `DumpNor2SD.bin.txt`, ohne dass du es merkst.

---

<a id="s2"></a>

## 2. Backup deines PowerPlay (der wichtigste Schritt)

Der PowerPlay hat eine versteckte Funktion, die seinen **ganzen Speicher** auf die SD-Karte kopiert. Dabei wird nichts in das Gerät geschrieben, nur gelesen. Dieses Backup ist dein Sicherheitsnetz.

### 2.1 Karte vorbereiten

1. Die Karte muss FAT32 haben ([Anhang](#s8)). Ist das schon so, dürfen `DCIM` (Videos) und `IndexData.txt` (Nummer des letzten Videos) bleiben. Sonst nichts, vor allem keine `powerplay.bin`.
2. Auf der Karte darf **keine** `powerplay.bin` liegen, sonst startet der PowerPlay stattdessen ein Update.

### 2.2 Leere Datei `DumpNor2SD.bin` anlegen

Die Web-Anleitung kann diese Datei für dich speichern. Von Hand: Sie muss direkt auf der Karte liegen, nicht in einem Ordner, und **genau** `DumpNor2SD.bin` heißen.

**Windows**
1. Öffne die Karte im Explorer.
2. Rechtsklick auf eine freie Stelle, **Neu → Textdokument**.
3. Benenne sie in `DumpNor2SD.bin` um und bestätige die neue Endung mit **Ja**.
4. Prüfe, dass sie **nicht** `DumpNor2SD.bin.txt` heißt.

**macOS**
1. Öffne **Terminal** (Cmd + Leertaste, Terminal eingeben).
2. Gib `touch ` mit Leerzeichen ein, zieh das Symbol der Karte ins Fenster, häng `/DumpNor2SD.bin` an und drück Enter. Das sieht so aus:
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. Prüfe im Finder, dass auf der Karte `DumpNor2SD.bin` mit 0 Byte liegt.

### 2.3 Backup machen

1. Wirf die Karte sicher aus.
2. Der PowerPlay muss **ausgeschaltet** sein. Steck die Karte ein.
3. Schließ das Ladegerät oder einen geladenen Akku an.
4. **Schalte den PowerPlay ein.** Er kopiert jetzt seinen Speicher auf die Karte.
5. **Warte mindestens 2 Minuten** und fass nichts an. Nach einer Weile meldet der Bildschirm, dass der Dump in Ordnung ist.
6. Der Bildschirm **bleibt danach so stehen** (ein grünes D) und der PowerPlay **lässt sich nicht mit der Taste ausschalten**. Das ist normal.
7. **Achtung: Akku erst herausnehmen, wenn die Sicherung fertig ist**, also wenn Dump NOR to SD OK auf dem Bildschirm steht. Vorher nichts anfassen. Dann **Ladegerät abziehen, Akku herausnehmen** und die Karte entnehmen.

### 2.4 Backup sicher aufbewahren

1. Steck die Karte in den Computer.
2. `DumpNor2SD.bin` muss jetzt genau **8.388.608 Byte** haben (8 MB). Bei 0 Byte lief das Backup nicht ([Kapitel 7](#s7)).
3. **Kopiere sie an zwei verschiedene Orte**, zum Beispiel auf den Computer und in eine Cloud oder auf einen USB-Stick.
4. **Lösche `DumpNor2SD.bin` von der Karte.** Sonst macht der PowerPlay bei jedem Start ein Backup und bleibt stehen.

---

<a id="s3"></a>

## 3. Prüfen, ob es zu deinem PowerPlay passt

1. Öffne die Anleitung und geh zum Schritt zur Prüfung des Backups.
2. Zieh dein Backup in das Feld.

| Ergebnis | Was tun |
|---|---|
| **Es passt** | Weiter. |
| **Es passt nicht** | **Stopp. Nichts aufspielen.** Dein PowerPlay hat eine andere Firmware oder andere Hardware. |

3. Speichere jetzt gleich deinen Rückweg mit dem Knopf darunter. Du bekommst `powerplay-original.bin`, die deinen PowerPlay **genau auf den heutigen Stand** zurücksetzt, mit allen Einstellungen. Leg sie zum Backup.

---

<a id="s4"></a>

## 4. Geänderte Firmware erzeugen

1. Schritt zur originalen Firmware: Zieh die originale `powerplay.bin` v2.0032.01 hinein. Meldet die Seite eine andere Datei, hast du eine andere Version oder eine geänderte. Geht der Download nicht, klick auf **Sicherung verwenden**: Deine Sicherung aus Kapitel 2 enthält dieselbe Firmware und die Anleitung nimmt sie daraus.
2. Schritt **Menüsprache**: Englisch ist von Anfang an dabei. Jede der zehn anderen Sprachen lässt sich hinzufügen oder entfernen, auch Englisch, solange eine andere bleibt. Darunter wird die Sprache nach dem Einschalten gewählt, auch die Zeile unten auf dem Startbildschirm benutzt sie.
2. Schritt **Titel**: fünf Plätze, genau wie auf dem PowerPlay. *Titel 1* sind in der Sprache des Menüs, *Titel 2* auf Englisch, *Titel 3* sind leer für deine eigenen 15 Zeilen. Jede Zeile und jede Sprache lässt sich ändern, und du wählst die Schrift. Die letzten zwei Plätze sind für Sticker: Ein Klick schaltet jeden der 70 ein oder aus. Platz für das Startvideo ist immer reserviert.
3. Im Schritt **Firmware erstellen** öffnet die Schaltfläche **Startbildschirm** einen optionalen Teil: was nach dem Einschalten erscheint. Ohne Änderung ist es die Show mit dem Laser. Stattdessen kann ein eigenes Bild oder Video eingesetzt werden. Ein Video darf 3 Sekunden haben: Rahmen auf die gewünschte Stelle schieben und Länge einstellen. Die Anleitung macht es passend für den Speicher, kurze und ruhige Stellen sehen am besten aus.
4. Letzter Schritt: ein Klick und die neue `powerplay.bin` wird gespeichert.

> [!NOTE]
> Die Anleitung läuft nur in deinem Browser, nichts wird hochgeladen.

---

<a id="s5"></a>

## 5. Aufspielen und bedienen

### 5.1 Vorbereitung

1. **Hast du Kapitel 2 und 3 gemacht?** Backup an zwei Orten und die Prüfung sagt, dass es passt? Wenn nicht, geh zurück.
2. Lade den PowerPlay **ganz auf** und lass das Ladegerät angeschlossen.
3. Die Karte muss FAT32 sein. Eine Karte, die im PowerPlay schon funktioniert, musst du nicht formatieren.
4. Kopiere die geänderte `powerplay.bin` auf die Karte. `DCIM` und `IndexData.txt` dürfen bleiben, nichts muss gelöscht werden. Auf der Karte darf nur eine `.bin`-Datei sein:
   * direkt auf die Karte, nicht in einen Ordner,
   * genau mit dem Namen `powerplay.bin`,
   * **keine** `mcu.bin` und keine `DumpNor2SD.bin` auf der Karte.
5. Wirf die Karte sicher aus.

### 5.2 Aufspielen

1. PowerPlay ausgeschaltet, Karte einstecken.
2. Einschalten. Der Bildschirm zeigt *Write ARM Firmware* und einen Fortschrittsbalken.
3. **Während des Updates nichts tun:** nicht ausschalten, Karte nicht ziehen, Strom nicht trennen. Warte, bis das Gerät von selbst startet oder sich ausschaltet (2 bis 5 Minuten).
4. Danach schaltet es sich selbst aus. Das ist normal, schalte es wieder ein.
5. Der PowerPlay löscht `powerplay.bin` selbst von der Karte. Ist die Datei noch da, lösch sie, damit das Update nicht noch einmal läuft.

### 5.3 Nach dem Aufspielen prüfen

1. Startet der PowerPlay und zeigt das Live-Bild?
2. Nach einem Update stehen die Einstellungen auf Standard. Prüfe **Datum, Uhrzeit und Videoqualität**.
3. Zuerst kommt die Startshow (jede Taste überspringt sie), dann das Livebild. Im Menü sind links neun Symbole und daneben die Zeilen. Öffnet sich das originale blaue Menü mit einer Zeile **FX: ...**, wurden die Effekte nicht geladen und das Gerät arbeitet wie das Original. Schick mir bitte diesen Text.
4. **Deine Sprache:** Eingestellt ist die aus der Anleitung. Du kannst sie jederzeit im letzten Reiter (Zahnrad) ändern, Zeile **Language → Deutsch**.
5. Fang mit etwas Leichtem an: *Effekt 1* → *Schwarzweiß*. Nimm einen kurzen Clip auf und spiel ihn ab. Dann probier die anderen.

### 5.4 Bedienung

| Im Live-Bild | Ergebnis |
|---|---|
| Rad nach rechts | nächster Effekt |
| Rad nach links | vorheriger Effekt |
| Rad rechts halten | stärker |
| Rad links halten | schwächer |
| Rad direkt nach dem Einschalten halten | startet ohne die gemerkten Effekte |

* Der Name des Effekts erscheint kurz auf dem Bildschirm, er wird nicht aufgenommen.
* Effekte, Farben, Rahmen, Titel, Störungen und Clip-Blenden sind **auf dem Bildschirm und in der Aufnahme** zu sehen. Histogramm, Tonpegel, Symbole, REC, Zeit und Tempo-Info nur auf dem Bildschirm.
* **Das Rad außerhalb des Menüs.** *Allgemein* → *Rad ohne Menü*. Alles dazu steht auf einer eigenen Seite, OK auf dieser Zeile öffnet sie. *Effekt 1*: Drehen geht durch die Effekte, Halten ändert die Stärke. *Effekte am Rad* legt fest, welche es sind, *Reihenfolge*, ob sie der Reihe nach oder gemischt kommen. *Makros*: nach links drehen, nach rechts drehen, links halten und rechts halten starten je einen gewählten Effekt, dieselbe Bewegung schaltet ihn wieder aus. *Aus*: Das Rad hat dort keine Wirkung. Die Funktion ist experimentell und geht vielleicht nicht auf jedem Gerät.
* **Die Einstellungen des Geräts bleiben immer:** Sprache, Farben, Symbole, Töne, Mikrofon, Bitrate und so weiter.
* **Bei den Effekten entscheidest du:** *Allgemein* → *Effekte merken*.
  * **Aus** (Standard): Jeder Start beginnt mit einem sauberen Bild.
  * **An**: Effekte, Bildfarben, Rahmen und Titel kommen etwa drei Sekunden nach dem Einschalten zurück. Schalte mit der Taste aus. Ziehst du den Akku, ist nur gespeichert, was du im Menü eingestellt hast.
* Macht ein gemerkter Effekt Ärger, **halte das Rad direkt nach dem Einschalten**, dann startet es ohne ihn.

### 5.5 Das Menü

<img src="img/de/walk.webp" width="480" alt="Das Menü">

| Taste | Was sie tut |
|---|---|
| Rad | nächste Zeile. Nach der letzten folgt der nächste Reiter |
| Rad drücken | öffnet eine Liste oder einen Regler, bestätigt die Wahl |
| Menü (zurück) | aus der Liste ohne Änderung, von den Zeilen zu den Symbolen, von den Symbolen hinaus |

In einer Liste **siehst du die Änderung sofort im Bild**, noch bevor du sie bestätigst. Der Punkt zeigt, was gerade eingestellt ist. Das Menü öffnet dort, wo du aufgehört hast. Ein Punkt am Symbol eines Reiters heißt, dass darin etwas an ist. Wenn du einen Titel, seinen Stil oder Platz wählst, wird die Liste kürzer und weicht aus, damit du den Titel siehst.

**Schieberegler** öffnen sich als Streifen unten, so siehst du das ganze Bild. Rad rechts ist mehr, links weniger, drücken bestätigt, zurück stellt den alten Wert wieder her.

**Symbole im Bild.** Die Ecke zeigt, was an ist. Die Zahl 1 bis 5 auf einem Symbol ist die Nummer des Effekts im Menü. Wähle die Ecke oder schalte sie aus: *Anzeige* → *Symbole*.

**Rahmen mit Kamera, Telefon oder Fernseher** haben *Rahmen-Zoom*: vom ganzen Gerät bis nur zum Rahmen um seinen Bildschirm.

| Reiter | Was drin ist |
|---|---|
| **Dateien** | deine Videos mit Vorschau: abspielen, sperren, löschen. Der Original-Player, alles löschen, formatieren, freier Platz |
| **Bild** | Farben, Helligkeit, Kontrast, Sättigung, Farbton von Grün bis Lila, Vignette in Schwarz oder Weiß, Zoom. Der rote Knopf am Ende stellt die Standardwerte her |
| **Effekte** | fünf Plätze nebeneinander für fünf Effekte übereinander. Drück einen Platz, und darunter klappen Effekt, Stil und Stärke auf, zurück schließt ihn und der Platz zeigt das Symbol. Darunter der automatische Wechsel und ein großer roter Knopf, der alle Effekte ausschaltet |
| **Einblendungen** | Rahmen und sein Zoom, Bildschirm eines Fernsehers über allem, Zeichen im Bild, zufällige Störungen, Anfang und Ende eines Clips. Der rote Knopf am Ende schaltet alle aus |
| **Titel** | fünf Plätze nebeneinander: drei Titel mit Stil und Position, zwei Sticker mit Größe und Position. Alle können gleichzeitig im Video sein. Der rote Knopf schaltet sie aus |
| **Aufnahme** | Modus, Qualität, Bitrate, Bildrate (60, 30 NTSC, 50, 25 PAL, 24 Kino oder eigene von 1 bis 60), gegen Springen, Cliplänge, Zeitraffer. Bitrate und Bildrate gelten ab der nächsten Aufnahme |
| **Ton** | Tonaufnahme, Mikrofon in dB, Piepton beim Start und beim Stopp, alle paar Minuten ein Piep als Erinnerung, dass noch aufgenommen wird, Tastenton |
| **Anzeige** | Symbole, Histogramm (auch in RGB), Tonpegel in dB, Platz für REC und Aufnahmezeit, Tempo-Info |
| **Allgemein** | Symbolerklärung, Sprache, Farben und Transparenz des Menüs, Hilfe neben dem Menü, Rad, Effekte merken, Startshow, automatisches Ausschalten, Uhr, Version mit QR-Code, unterstütze mich, zurücksetzen |

**Dateien.** Das neueste Video steht oben. Ein Druck auf das Rad bietet *Abspielen*, *Sperren* und *Löschen*. Ein gesperrtes Video übersteht *Alle löschen*. *Alle löschen* und *SD formatieren* lassen sich erst nach fünf Sekunden bestätigen, danach kommt die Frage ein zweites Mal. Der Balken unten zeigt, wie voll die Karte ist. Vom Player geht es zurück zur Liste.

**Pieptöne.** Einer bedeutet Start, zwei Stopp. Im Reiter *Ton* sind für beides einer, zwei oder keiner möglich, zu hören ist es sofort. Sie klingen vor dem Beginn und nach dem Ende der Aufnahme, sind also nicht im Video. Andere Längen, Töne oder Anzahlen gehen nicht, der Piepser im PowerPlay kennt nur diese beiden Signale.

**Störungen.** Digitale Fehler oder Bandrauschen kommen von selbst und sehen jedes Mal anders aus. *Wie oft* reicht von wenigen Sekunden bis zu einigen Minuten, zum Beispiel alle 5 bis 15 s, und *Wie stark* ist ein Regler.

**Histogramm und Tonpegel.** Links ist dunkel, rechts hell. Ein roter Balken ganz rechts bedeutet ausgebranntes Weiß, ganz links verlorenes Schwarz. Der Tonpegel hat die Skala eines Camcorders: Grün ist gut, Gelb laut, Rot zu viel. Der Pegel kann unten, oben oder stehend links oder rechts sein und verdeckt nie das Histogramm.

**Was ein Symbol bedeutet.** *Allgemein* → *Symbolerklärung* zeigt alle Symbole mit Namen in alphabetischer Reihenfolge. Das durchgestrichene Auge neben der Überschrift *Anzeige* sagt, dass alles in diesem Reiter nur auf dem Bildschirm steht und nie im Video.

**Bildrate.** Die Kamera bestimmt, wie viele Bilder es gibt: NTSC (Amerika, Japan) schickt 60 pro Sekunde, PAL (Europa) 50. Der PowerPlay kann alle aufnehmen oder weniger, nie mehr. Am flüssigsten sind die Zahlen deiner Norm: 60 oder 30 bei NTSC, 50 oder 25 bei PAL. *Eigene* öffnet einen Regler von 1 bis 60: Unter 24 behält die Datei eine übliche Bildrate, damit jeder Player sie öffnet, nur das Bild wechselt so selten, wie du willst. Flackernde Lampen lassen sich hier nicht beheben, das hängt am Verschluss der Kamera: in Europa eine PAL-Kamera nehmen, in Amerika eine mit NTSC.

**Gegen Springen.** Eine analoge Kamera schickt jedes Bild in zwei Hälften, und eine davon gehört eine Zeile tiefer. Die Original-Firmware zeigt beide auf derselben Höhe, darum zittert alles auf und ab. *Aufnahme* → *Gegen Springen* findet heraus, welche Hälfte welche ist, und schiebt sie an ihren Platz. Es ist von Anfang an eingeschaltet und betrifft nur 60 / 50 fps.

**Automatisch ausschalten.** *Allgemein* → *Abschaltung*. Nach der gewählten Zeit ohne Kamerasignal, ohne Ton und ohne Taste schaltet sich der PowerPlay selbst aus. Das Rauschen ohne Kamera zählt nicht als Bild. Zehn Sekunden vorher warnt er dich, und während einer Aufnahme tut er es nie.

**Auto FX** zeigt immer nur einen der Effekte auf Platz 1 bis 5 und wechselt ihn von selbst. *Intervall*: eine feste Zeit von 1 bis 60 Sekunden, eine zufällige zwischen *Von* und *Bis* oder mit jedem Clip. *Reihenfolge*: 1 bis 5, 5 bis 1 oder zufällig. Leere Plätze werden ausgelassen.

> [!TIP]
> Fünf Effekte auf einmal sind viel Arbeit für den Chip. Kommt er nicht mit, rechnet er weniger Zeilen oder nur jedes zweite Bild. **30 / 25 fps** gibt ihm doppelt so viel Zeit. *Anzeige* → *Tempo-Info* zeigt, was es kostet, schick mir bitte diese Zahlen.

### 5.6 Was du probieren kannst

Zwölf Rezepte mit bewegten Bildern stehen auf der [Hauptseite](README.de.md).

---

<a id="s6"></a>

## 6. Zurück zum Original

Beide Wege werden genauso aufgespielt wie in Kapitel 5. Die Anleitung hat dafür eine Seite, **Zurück zum Original** unter dem letzten Schritt: Leg dein Backup dort ab, und sie speichert die fertige `powerplay.bin`.

| Datei | Ergebnis |
|---|---|
| **Originale `powerplay.bin` v2.0032.01** | Originale Firmware zurück, Einstellungen auf Standard. |
| **`powerplay-original.bin` aus Kapitel 3** | Genau der Stand des Backups mit allen Einstellungen. **Vor dem Kopieren wieder in `powerplay.bin` umbenennen.** |

1. Formatiere die Karte als FAT32.
2. Kopiere eine der beiden Dateien als `powerplay.bin` darauf.
3. PowerPlay voll geladen und ausgeschaltet, Karte einstecken, einschalten, warten bis es fertig ist.
4. Der PowerPlay löscht `powerplay.bin` selbst von der Karte. Ist die Datei noch da, lösch sie, damit das Update nicht noch einmal läuft.

---

<a id="s7"></a>

## 7. Wenn etwas nicht klappt

**`DumpNor2SD.bin` hat nach dem Backup noch 0 Byte**
* Falscher Name (zum Beispiel `DumpNor2SD.bin.txt`) oder in einem Ordner. Korrigieren und noch einmal versuchen.
* Die Karte ist nicht FAT32. Formatieren ([Anhang](#s8)) und noch einmal versuchen.
* Auf der Karte lag auch eine `powerplay.bin`. Sie hat Vorrang, lösche sie.

**Nach dem Backup bleibt der PowerPlay stehen und reagiert nicht**
* Das ist richtig, die Taste geht jetzt nicht. Ladegerät abziehen, Akku herausnehmen, Karte entnehmen und `DumpNor2SD.bin` von ihr löschen.

**Die Anleitung meldet eine andere Datei**
* Andere Version als 2.0032.01 oder eine Datei, die schon jemand geändert hat (zum Beispiel INVIZ REPLAY). Du brauchst genau das Original v2.0032.01.

**Das Update startet nicht**
* Die Datei muss genau `powerplay.bin` heißen und direkt auf der Karte liegen.
* Die Karte muss FAT32 sein. Probier eine Karte mit 32 GB oder weniger.

**Der PowerPlay nimmt `powerplay-original.bin` nicht an**
* Nimm stattdessen die originale `powerplay.bin` v2.0032.01 und stell die Einstellungen von Hand ein.

**Nach dem Aufspielen öffnet sich das Originalmenü**
* Steht darin eine Zeile **FX: ...**? Schick mir bitte den Text.
* Prüfe **General → Firmware Version** und wiederhole das Aufspielen.

**Das Bild ruckelt, friert ein oder ein Effekt macht Ärger**
* Akku herausnehmen und neu starten. Ist *Effekte merken* an, halte direkt nach dem Einschalten das Rad.
* Schreib mir, welcher Effekt es war und was *Anzeige* → *Tempo-Info* zeigt.

**Der PowerPlay startet nach dem Aufspielen nicht (schwarzer Bildschirm)**
1. **Keine Panik und noch nichts aufschrauben.**
2. Spiel die originale `powerplay.bin` auf (Kapitel 6). Das Update von der Karte startet die Kartensteuerung, nicht das Menü, es kann also gehen, auch wenn der Rest nicht läuft.
3. Hilft auch das nicht, bleibt der Weg, das Backup mit einem Programmiergerät direkt in den Speicherchip zu schreiben (zum Beispiel **CH341A** mit **SOIC8**-Klemme). Geschrieben wird die Datei **`DumpNor2SD.bin`** selbst, nicht `powerplay.bin`. Dafür muss der PowerPlay geöffnet werden und etwas Erfahrung mit Elektronik ist nötig. Wenn du unsicher bist, schreib mir auf GitHub.

**Niemals**
* während des Updates ausschalten oder die Karte ziehen,
* eine Datei `mcu.bin` auf die Karte legen,
* das auf einen schwarzen PowerPlay SE oder Gen2 HDMI aufspielen.

**Etwas anderes oder ein Wunsch? Schreib mir auf GitHub, ein paar Worte genügen:**

<b><a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=problem.md">Problem melden</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=effect_request.md">Effekt wünschen</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=test_report.md">Erzählen, wie es lief</a></b>

---

<a id="s8"></a>

## 8. Anhang: Karte als FAT32 formatieren

> [!CAUTION]
> Formatieren löscht alles auf der Karte. Kopiere zuerst deine Aufnahmen herunter.

**macOS**
1. Öffne das **Festplattendienstprogramm**.
2. **Darstellung → Alle Geräte einblenden**.
3. Wähle links die **ganze Karte** (den obersten Eintrag, nicht das Volume darunter).
4. **Löschen**: Format **MS-DOS (FAT)**, Schema **Master Boot Record**, mit **Löschen** bestätigen.

**Windows, Karte mit 32 GB oder weniger**
1. Rechtsklick auf die Karte im Explorer, **Formatieren**.
2. Dateisystem **FAT32**, **Schnellformatierung** anhaken, **Starten**.

**Windows, größere Karte**
* Windows bietet dafür nur exFAT an. Am einfachsten ist eine Karte mit 32 GB oder weniger, das Formatieren am Mac oder ein FAT32-Werkzeug eines anderen Anbieters.

---

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="img/de/kofi.svg" width="760" alt="ko-fi.com/martinfilip"></a></p>

<p align="center"><a href="https://github.com/TheBerwin/M-POWERPLAY-FX"><img src="img/de/star.svg" width="760" alt="Ein Stern auf GitHub hilft auch."></a></p>
