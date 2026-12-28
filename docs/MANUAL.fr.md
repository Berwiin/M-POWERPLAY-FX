# M-POWERPLAY-FX : manuel pas à pas

<b>Choisis ta langue:</b> &nbsp;<a href="MANUAL.md">English</a> &nbsp;|&nbsp; <a href="NAVOD.md">Čeština</a> &nbsp;|&nbsp; <a href="MANUAL.es.md">Español</a> &nbsp;|&nbsp; <a href="MANUAL.de.md">Deutsch</a> &nbsp;|&nbsp; <b>Français</b> &nbsp;|&nbsp; <a href="MANUAL.pl.md">Polski</a> &nbsp;|&nbsp; <a href="MANUAL.zh.md">中文</a>

> [!NOTE]
> Le **[guide web](https://theberwin.github.io/M-POWERPLAY-FX/?lang=fr)** te fait passer par toutes les étapes, et dans la **[démo](https://theberwin.github.io/M-POWERPLAY-FX/demo.html?lang=fr)** tu essaies tout le menu. Cette page donne les détails. **La version 1.1.1 tourne sur un vrai PowerPlay blanc.** La 1.2.0 a passé tous les tests dans l’émulateur, l’essai sur l’appareil reste à faire.

> [!WARNING]
> Un firmware modifié peut endommager l’appareil. Tu le fais à tes risques. Aucun lien avec ImmersionRC.
> **Surtout, ne saute pas l’étape 2 (sauvegarde).**

---

1. [Ce qu’il te faut](#s1)
2. [Sauvegarde de ton PowerPlay (l’étape la plus importante)](#s2)
3. [Vérifie que c’est bien pour ton PowerPlay](#s3)
4. [Crée le firmware modifié](#s4)
5. [Installation et utilisation](#s5)
6. [Revenir à l’état d’origine](#s6)
7. [En cas de problème](#s7)
8. [Annexe : formater la carte en FAT32](#s8)

---

<a id="s1"></a>

## 1. Ce qu’il te faut

| Quoi | Pourquoi |
|---|---|
| **PowerPlay dont le menu indique `0002.0032.0001`** | Le blanc marche. Un noir avec la même ligne devrait marcher aussi, mais **ce n’est pas testé**, car je n’en ai pas. Le noir SE (`RS_M860`) et celui avec HDMI (`RS_M860_HDMI`) ne sont **pas encore pris en charge**, ils ont une autre puce et ce fichier les casserait. Si vous possédez ce modèle et souhaitez l’essayer, contactez-moi. Je vous enverrai le code source ([Prendre contact sur GitHub](https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=other_model.md)). |
| **Firmware v2.0032.01 sur le PowerPlay** | À voir dans le menu d’origine : **General → Firmware Version**. |
| **Le `powerplay.bin` d’origine v2.0032.01** | Le firmware modifié est créé à partir de lui. [Télécharge le chez le fabricant](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544) ou prends celui que tu as déjà. |
| **Carte microSD de 32 Go ou moins** | Elle doit être en **FAT32**. Le formatage l’efface, donc rien d’important dessus. |
| **Lecteur de cartes SD** | Pour copier les fichiers. |
| **Chargeur ou batterie chargée** | Le courant ne doit pas être coupé pendant la mise à jour. |
| **Le guide** | Sur le [web](https://theberwin.github.io/M-POWERPLAY-FX/?lang=fr), dans n’importe quel navigateur, téléphone compris. |

> [!TIP]
> Sous Windows, affiche les extensions : dans l’Explorateur, **Affichage → Afficher → Extensions de noms de fichiers**. Sinon un fichier peut s’appeler `DumpNor2SD.bin.txt` sans que tu le voies.

---

<a id="s2"></a>

## 2. Sauvegarde de ton PowerPlay (l’étape la plus importante)

Le PowerPlay a une fonction cachée qui copie **toute sa mémoire** sur la carte SD. Rien n’est écrit dans l’appareil, il est seulement lu. Cette sauvegarde est ton filet de sécurité.

### 2.1 Prépare la carte

1. La carte doit être en FAT32 ([annexe](#s8)). Si c’est déjà le cas, `DCIM` (vidéos) et `IndexData.txt` (numéro de la dernière vidéo) peuvent rester. Rien d’autre, surtout pas de `powerplay.bin`.
2. Il ne doit y avoir **aucun** `powerplay.bin` sur la carte, sinon le PowerPlay lance une mise à jour.

### 2.2 Crée un fichier vide `DumpNor2SD.bin`

Le guide web peut enregistrer ce fichier pour toi. À la main : il doit être directement sur la carte, pas dans un dossier, et s’appeler **exactement** `DumpNor2SD.bin`.

**Windows**
1. Ouvre la carte dans l’Explorateur.
2. Clic droit dans un espace vide, **Nouveau → Document texte**.
3. Renomme le en `DumpNor2SD.bin` et confirme le changement d’extension avec **Oui**.
4. Vérifie qu’il ne s’appelle **pas** `DumpNor2SD.bin.txt`.

**macOS**
1. Ouvre **Terminal** (Cmd + espace, tape Terminal).
2. Tape `touch ` avec une espace, fais glisser l’icône de la carte dans la fenêtre, ajoute `/DumpNor2SD.bin` et appuie sur Entrée. Ça donne :
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. Vérifie dans le Finder que la carte contient `DumpNor2SD.bin` avec 0 octet.

### 2.3 Fais la sauvegarde

1. Éjecte la carte proprement.
2. Le PowerPlay **éteint**, insère la carte.
3. Branche le chargeur ou une batterie chargée.
4. **Allume le PowerPlay.** Il copie sa mémoire sur la carte.
5. **Attends au moins 2 minutes** sans rien toucher. Au bout d’un moment, l’écran indique que la copie (dump) est bonne.
6. L’écran **reste ensuite figé** (un D vert) et le PowerPlay **ne s’éteint pas avec le bouton**. C’est normal.
7. **Attention : retire la batterie seulement quand la sauvegarde est finie**, c’est-à-dire quand l’écran affiche Dump NOR to SD OK. Avant cela, ne touche à rien. Ensuite **débranche le chargeur, retire la batterie** et sors la carte.

### 2.4 Garde bien la sauvegarde

1. Mets la carte dans l’ordinateur.
2. `DumpNor2SD.bin` doit maintenant faire exactement **8 388 608 octets** (8 Mo). S’il fait 0 octet, la sauvegarde n’a pas eu lieu ([chapitre 7](#s7)).
3. **Copie le à deux endroits différents**, par exemple sur l’ordinateur et dans un cloud ou sur une clé USB.
4. **Supprime `DumpNor2SD.bin` de la carte.** Sinon le PowerPlay refait la sauvegarde et se bloque à chaque démarrage.

---

<a id="s3"></a>

## 3. Vérifie que c’est bien pour ton PowerPlay

1. Ouvre le guide et va à l’étape de vérification de la sauvegarde.
2. Dépose ta sauvegarde dans le cadre.

| Résultat | Que faire |
|---|---|
| **Ça correspond** | Continue. |
| **Ça ne correspond pas** | **Stop. N’installe rien.** Ton PowerPlay a un autre firmware ou un autre matériel. |

3. Enregistre tout de suite ton retour avec le bouton en dessous. Tu obtiens `powerplay-original.bin`, qui remet ton PowerPlay **exactement dans son état actuel**, réglages compris. Garde le avec la sauvegarde.

---

<a id="s4"></a>

## 4. Crée le firmware modifié

1. Étape du firmware d’origine : dépose le `powerplay.bin` d’origine v2.0032.01. Si la page dit que c’est un autre fichier, tu as une autre version ou un fichier modifié. Si le téléchargement ne marche pas, clique sur **Utiliser la sauvegarde** : ta sauvegarde du chapitre 2 contient le même firmware et le guide le prend là.
2. Étape **Langue du menu** : l’anglais est là dès le départ. Chacune des dix autres langues peut être ajoutée ou retirée, l’anglais aussi s’il en reste une autre. La langue à l’allumage se choisit en dessous, la ligne en bas de l’écran de démarrage l’utilise aussi.
2. Étape **Titres** : cinq places, les mêmes que sur le PowerPlay. *Titres 1* sont dans la langue du menu, *Titres 2* en anglais, *Titres 3* sont vides pour tes 15 lignes. Chaque ligne et chaque langue peut être changée, et tu choisis la police. Les deux dernières places sont pour les stickers : un clic active ou désactive chacun des 70. L’espace pour la vidéo de démarrage est toujours réservé.
3. À l’étape **Créer le firmware**, le bouton **Écran de démarrage** ouvre une partie facultative : ce qui apparaît à l’allumage. Sans changement, c’est l’animation avec le laser. Une image ou une vidéo personnelle peut la remplacer. Une vidéo peut durer 3 secondes : il suffit de déplacer le cadre et de régler la durée. Le guide la fait tenir dans la mémoire, les passages courts et calmes sont les plus beaux.
4. Dernière étape : un clic et le nouveau `powerplay.bin` est enregistré.

> [!NOTE]
> Le guide tourne seulement dans ton navigateur, rien n’est envoyé.

---

<a id="s5"></a>

## 5. Installation et utilisation

### 5.1 Préparation

1. **As tu fait les chapitres 2 et 3 ?** Sauvegarde à deux endroits et vérification réussie ? Sinon, retourne en arrière.
2. **Charge complètement** le PowerPlay et laisse le chargeur branché.
3. La carte doit être en FAT32. Une carte qui marche déjà dans le PowerPlay n’a pas besoin d’être formatée.
4. Copie sur la carte le `powerplay.bin` modifié. `DCIM` et `IndexData.txt` peuvent rester, rien à effacer. Un seul fichier `.bin` peut se trouver sur la carte :
   * directement sur la carte, pas dans un dossier,
   * avec le nom exact `powerplay.bin`,
   * **sans** `mcu.bin` ni `DumpNor2SD.bin` sur la carte.
5. Éjecte la carte proprement.

### 5.2 Installation

1. PowerPlay éteint, insère la carte.
2. Allume le. L’écran affiche *Write ARM Firmware* et une barre de progression.
3. **Ne fais rien pendant la mise à jour :** ne l’éteins pas, ne retire pas la carte, ne coupe pas le courant. Attends qu’il démarre ou s’éteigne tout seul (2 à 5 minutes).
4. Ensuite il s’éteint tout seul. C’est normal, rallume le.
5. Le PowerPlay efface lui-même `powerplay.bin` de la carte. S’il y est encore, supprime le pour que la mise à jour ne recommence pas.

### 5.3 À vérifier après

1. Le PowerPlay démarre et montre l’image en direct ?
2. Après une mise à jour, les réglages reviennent aux valeurs par défaut. Vérifie **la date, l’heure et la qualité vidéo**.
3. D’abord vient l’animation de départ (n’importe quel bouton la passe), puis l’image en direct. Dans le menu il y a neuf icônes à gauche et les lignes à côté. Si le menu bleu d’origine s’ouvre avec une ligne **FX: ...**, les effets ne se sont pas chargés et la caméra fonctionne comme l’originale. Envoie-moi ce texte, s’il te plaît.
4. **Ta langue :** celle que tu as choisie dans le guide est déjà réglée. Tu peux la changer à tout moment dans le dernier onglet (l’engrenage), ligne **Language → Français**.
5. Commence par quelque chose de léger : *Effet 1* → *Noir et blanc*. Enregistre un petit clip et regarde le. Essaie ensuite les autres.

### 5.4 Commandes

| Dans l’image en direct | Résultat |
|---|---|
| Molette à droite | effet suivant |
| Molette à gauche | effet précédent |
| Maintenir la molette à droite | plus fort |
| Maintenir la molette à gauche | plus doux |
| Maintenir la molette juste après l’allumage | démarre sans les effets retenus |

* Le nom de l’effet s’affiche un instant à l’écran, il n’est pas enregistré.
* Effets, couleurs, cadres, titres, parasites et fondus se voient **à l’écran et dans l’enregistrement**. Histogramme, niveau du son, icônes, REC, durée et vitesse seulement à l’écran.
* **La molette hors du menu.** *Général* → *Molette hors menu*. Tout se trouve sur une page à part, OK sur cette ligne l’ouvre. *Effet 1* : tourner parcourt les effets, maintenir change la force. *Effets de la molette* choisit lesquels, *Ordre* décide s’ils viennent à la suite ou au hasard. *Macros* : tourner à gauche, tourner à droite, maintenir à gauche et maintenir à droite lancent chacun un effet au choix, le même geste le coupe. *Arrêt* : la molette n’y fait rien. C’est une fonction expérimentale, elle peut ne pas marcher sur tous les appareils.
* **Les réglages de l’appareil restent toujours :** langue, couleurs, icônes, sons, micro, débit, etc.
* **Pour les effets, c’est toi qui décides :** *Général* → *Garder les effets*.
  * **Arrêt** (par défaut) : chaque démarrage commence avec une image propre.
  * **Marche** : effets, couleurs de l’image, cadre et titre reviennent environ trois secondes après l’allumage. Éteins avec le bouton. Si tu retires la batterie, seul ce que tu as réglé dans le menu est gardé.
* Si un effet retenu pose problème, **maintiens la molette juste après l’allumage** et il démarre sans lui.

### 5.5 Le menu

<img src="img/fr/walk.webp" width="480" alt="Le menu">

| Bouton | Ce qu’il fait |
|---|---|
| Molette | ligne suivante. Après la dernière, l’onglet suivant |
| Appui sur la molette | ouvre une liste ou un curseur, confirme le choix |
| Menu (retour) | quitte la liste sans rien changer, des lignes aux icônes, des icônes vers la sortie |

Dans une liste, **tu vois le changement aussitôt dans l’image**, avant de confirmer. Le point marque le réglage actuel. Le menu s’ouvre là où tu l’as laissé. Un point sur l’icône d’un onglet signifie que quelque chose y est actif. Pendant que tu choisis un titre, son style ou sa place, la liste raccourcit et s’écarte pour que tu voies le titre.

**Les curseurs** s’ouvrent en bande en bas, tu vois donc toute l’image. Molette à droite c’est plus, à gauche moins, appuie pour confirmer, retour rend l’ancienne valeur.

**Icônes sur l’image.** Le coin montre ce qui est actif. Le chiffre de 1 à 5 sur une icône est le numéro de l’effet dans le menu. Choisis le coin ou éteins-les : *Affichage* → *Icônes*.

**Les cadres des caméras, du téléphone et de la télé** ont *Zoom du cadre* : de l’appareil entier au seul cadre de son écran.

| Onglet | Ce qu’il contient |
|---|---|
| **Fichiers** | tes vidéos avec aperçu : lire, verrouiller, supprimer. Le lecteur d’origine, tout supprimer, formater, espace libre |
| **Image** | couleurs, luminosité, contraste, saturation, teinte du vert au violet, vignettage noir ou blanc, zoom. Le bouton rouge à la fin remet les valeurs par défaut |
| **Effets** | cinq places côte à côte pour cinq effets superposés. Appuie sur une place et son effet, son style et sa force s’ouvrent dessous, retour la ferme et la place montre l’icône. En dessous, le changement automatique et un grand bouton rouge qui éteint tous les effets |
| **Habillages** | cadre et son zoom, écran de télé par-dessus tout, signes sur l’image, parasites au hasard, début et fin du clip. Le bouton rouge à la fin les éteint tous |
| **Titres** | cinq places côte à côte : trois titres avec style et position, deux stickers avec taille et position. Tous peuvent être dans la vidéo en même temps. Le bouton rouge les éteint |
| **Enregistrer** | mode, qualité, débit, images par seconde (60, 30 NTSC, 50, 25 PAL, 24 cinéma ou au choix de 1 à 60), anti-sautillement, durée du clip, time lapse. Débit et images par seconde valent dès le prochain enregistrement |
| **Son** | enregistrement du son, micro en dB, bip de début et de fin, un bip toutes les quelques minutes pour rappeler que ça enregistre toujours, bip des touches |
| **Affichage** | icônes, histogramme (aussi en RGB), niveau du son en dB, place de REC et de la durée, info vitesse |
| **Général** | sens des icônes, langue, couleurs et transparence du menu, aide à côté du menu, molette, garder les effets, intro, arrêt automatique, horloge, version avec code QR, soutiens-moi, réinitialiser |

**Fichiers.** La vidéo la plus récente est en haut. Un appui sur la molette propose *Lire*, *Verrouiller* et *Supprimer*. Une vidéo verrouillée survit à *Tout supprimer*. *Tout supprimer* et *Formater SD* ne peuvent être confirmés qu’après cinq secondes, puis la question revient une seconde fois. La barre du bas montre le remplissage de la carte. En quittant le lecteur, on revient à la liste.

**Bips.** Un signifie début, deux signifient fin. Dans l’onglet *Son*, chacun peut être un, deux ou aucun, et on l’entend tout de suite. Ils sonnent avant le début et après la fin de l’enregistrement, ils ne sont donc pas dans la vidéo. D’autres longueurs, tons ou nombres ne sont pas possibles, le PowerPlay ne connaît que ces deux signaux.

**Parasites.** Des défauts numériques ou du bruit de bande arrivent tout seuls, chaque fois différents. *Fréquence* va de quelques secondes à quelques minutes, par exemple toutes les 5 à 15 s, et *Force* est un curseur.

**Histogramme et niveau du son.** À gauche le sombre, à droite le clair. Une barre rouge tout à droite signifie un blanc brûlé, tout à gauche un noir perdu. Le niveau du son a les repères d’un caméscope : vert c’est bien, jaune c’est fort, rouge c’est trop. Le niveau peut être en bas, en haut ou debout à gauche ou à droite, et il ne cache jamais l’histogramme.

**Ce que veut dire une icône.** *Général* → *Sens des icônes* montre toutes les icônes avec leur nom par ordre alphabétique. L’œil barré à côté du titre *Affichage* dit que tout ce qui est dans cet onglet n’est que sur l’écran et jamais dans la vidéo.

**Images par seconde.** C’est la caméra qui décide : NTSC (Amérique, Japon) en envoie 60 par seconde, PAL (Europe) 50. Le PowerPlay peut toutes les enregistrer ou moins, jamais plus. Le plus fluide, ce sont les nombres de ta norme : 60 ou 30 en NTSC, 50 ou 25 en PAL. *Au choix* ouvre un curseur de 1 à 60 : sous 24, le fichier garde une cadence habituelle pour que tout lecteur l’ouvre, et seule l’image change aussi rarement que tu veux. Le scintillement des lampes ne se règle pas ici, il dépend de l’obturateur de la caméra : en Europe prends une caméra PAL, en Amérique une NTSC.

**Anti-sautillement.** Une caméra analogique envoie chaque image en deux moitiés, et l’une d’elles va une ligne plus bas. Le firmware d’origine montre les deux à la même hauteur, alors tout tremble de haut en bas. *Enregistrer* → *Anti-sautillement* trouve quelle moitié est laquelle et la remet à sa place. C’est activé d’office et ne concerne que 60 / 50 fps.

**Arrêt automatique.** *Général* → *Arrêt auto*. Après le temps choisi sans signal de caméra, sans son et sans bouton, le PowerPlay s’éteint tout seul. La neige que l’on voit sans caméra ne compte pas comme une image. Il prévient dix secondes avant et ne le fait jamais pendant un enregistrement.

**Auto FX** ne montre qu’un des effets des places 1 à 5 à la fois et en change tout seul. *Intervalle* : une durée fixe de 1 à 60 secondes, une durée aléatoire entre *De* et *À*, ou à chaque clip. *Ordre* : 1 à 5, 5 à 1 ou au hasard. Les places vides sont ignorées.

> [!TIP]
> Cinq effets à la fois, c’est beaucoup de travail pour la puce. Quand elle ne suit plus, elle calcule moins de lignes ou seulement une image sur deux. **30 / 25 fps** lui donne deux fois plus de temps. *Affichage* → *Info vitesse* montre ce que ça coûte, envoie-moi ces chiffres, s’il te plaît.

### 5.6 À essayer

Douze recettes avec des images animées sont sur la [page principale](README.fr.md).

---

<a id="s6"></a>

## 6. Revenir à l’état d’origine

Les deux solutions s’installent exactement comme au chapitre 5. Le guide a une page pour ça, **Retour à l’original** sous la dernière étape : dépose ta sauvegarde et il enregistre le `powerplay.bin` prêt.

| Fichier | Résultat |
|---|---|
| **`powerplay.bin` d’origine v2.0032.01** | Firmware d’origine, réglages par défaut. |
| **`powerplay-original.bin` du chapitre 3** | Exactement l’état de la sauvegarde, réglages compris. **Renomme le en `powerplay.bin`** avant de le copier. |

1. Formate la carte en FAT32.
2. Copie dessus l’un des deux fichiers sous le nom `powerplay.bin`.
3. PowerPlay bien chargé et éteint, insère la carte, allume, attends la fin.
4. Le PowerPlay efface lui-même `powerplay.bin` de la carte. S’il y est encore, supprime le pour que la mise à jour ne recommence pas.

---

<a id="s7"></a>

## 7. En cas de problème

**`DumpNor2SD.bin` fait toujours 0 octet après la sauvegarde**
* Mauvais nom (par exemple `DumpNor2SD.bin.txt`) ou fichier dans un dossier. Corrige et recommence.
* La carte n’est pas en FAT32. Formate la ([annexe](#s8)) et recommence.
* Il y avait aussi un `powerplay.bin` sur la carte. Il est prioritaire, supprime le.

**Après la sauvegarde, le PowerPlay est figé**
* C’est normal, le bouton ne marche pas à ce moment. Débranche le chargeur, retire la batterie, retire la carte et supprime `DumpNor2SD.bin`.

**Le guide dit que c’est un autre fichier**
* Une autre version que 2.0032.01, ou un fichier déjà modifié par quelqu’un (par exemple INVIZ REPLAY). Il te faut exactement l’original v2.0032.01.

**La mise à jour ne démarre pas**
* Le fichier doit s’appeler exactement `powerplay.bin` et être directement sur la carte.
* La carte doit être en FAT32. Essaie une carte de 32 Go ou moins.

**Le PowerPlay refuse `powerplay-original.bin`**
* Utilise à la place le `powerplay.bin` d’origine v2.0032.01 et refais tes réglages à la main.

**Après l’installation, c’est le menu d’origine qui s’ouvre**
* Y a-t-il une ligne **FX: ...** ? Envoie moi son texte, s’il te plaît.
* Vérifie **General → Firmware Version** et recommence l’installation.

**L’image saccade, se fige ou un effet pose problème**
* Retire la batterie et rallume. Si *Garder les effets* est activé, maintiens la molette juste après l’allumage.
* Dis-moi quel effet c’était et ce que montre *Affichage* → *Info vitesse*.

**Le PowerPlay ne démarre plus après l’installation (écran noir)**
1. **Pas de panique et ne l’ouvre pas encore.**
2. Installe le `powerplay.bin` d’origine (chapitre 6). La mise à jour depuis la carte est lancée par la gestion de la carte, pas par le menu, elle peut donc marcher même si le reste ne marche pas.
3. Si ça n’aide pas non plus, il reste à écrire la sauvegarde directement dans la puce mémoire avec un programmateur (par exemple **CH341A** avec une pince **SOIC8**). On écrit le fichier **`DumpNor2SD.bin`** lui même, pas `powerplay.bin`. Il faut ouvrir le PowerPlay et avoir un peu d’expérience en électronique. En cas de doute, écris moi sur GitHub.

**Ne jamais**
* éteindre ou retirer la carte pendant la mise à jour,
* mettre un fichier `mcu.bin` sur la carte,
* installer ceci sur un PowerPlay SE noir ou un Gen2 HDMI.

**Autre chose, ou une envie ? Écris moi sur GitHub, quelques mots suffisent :**

<b><a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=problem.md">Signaler un problème</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=effect_request.md">Demander un effet</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=test_report.md">Raconter comment ça s’est passé</a></b>

---

<a id="s8"></a>

## 8. Annexe : formater la carte en FAT32

> [!CAUTION]
> Le formatage efface tout ce qui est sur la carte. Copie d’abord tes enregistrements.

**macOS**
1. Ouvre **Utilitaire de disque**.
2. **Présentation → Afficher tous les appareils**.
3. Choisis à gauche la **carte entière** (l’entrée du haut, pas le volume en dessous).
4. **Effacer** : Format **MS-DOS (FAT)**, Schéma **Enregistrement de démarrage principal**, confirme avec **Effacer**.

**Windows, carte de 32 Go ou moins**
1. Clic droit sur la carte dans l’Explorateur, **Formater**.
2. Système de fichiers **FAT32**, coche **Formatage rapide**, **Démarrer**.

**Windows, carte plus grande**
* Windows ne propose que l’exFAT pour elles. Le plus simple est une carte de 32 Go ou moins, un formatage sur Mac ou un outil FAT32 d’un autre éditeur.

---

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="img/fr/kofi.svg" width="760" alt="ko-fi.com/martinfilip"></a></p>

<p align="center"><a href="https://github.com/TheBerwin/M-POWERPLAY-FX"><img src="img/fr/star.svg" width="760" alt="Une étoile sur GitHub aide aussi."></a></p>
