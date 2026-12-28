# M-POWERPLAY-FX: manual paso a paso

<b>Elige tu idioma:</b> &nbsp;<a href="MANUAL.md">English</a> &nbsp;|&nbsp; <a href="NAVOD.md">Čeština</a> &nbsp;|&nbsp; <b>Español</b> &nbsp;|&nbsp; <a href="MANUAL.de.md">Deutsch</a> &nbsp;|&nbsp; <a href="MANUAL.fr.md">Français</a> &nbsp;|&nbsp; <a href="MANUAL.pl.md">Polski</a> &nbsp;|&nbsp; <a href="MANUAL.zh.md">中文</a>

> [!NOTE]
> La **[guía web](https://theberwin.github.io/M-POWERPLAY-FX/?lang=es)** te lleva por todos los pasos y en la **[demo](https://theberwin.github.io/M-POWERPLAY-FX/demo.html?lang=es)** pruebas todo el menú. Aquí están los detalles. **La versión 1.1.1 funciona en un PowerPlay blanco real.** La 1.2.0 pasó todas las pruebas en el emulador, falta la prueba en el aparato.

> [!WARNING]
> Un firmware modificado puede dañar el aparato. Lo haces bajo tu responsabilidad. Sin relación con ImmersionRC.
> **Pase lo que pase, no te saltes el paso 2 (copia de seguridad).**

---

1. [Qué necesitas](#s1)
2. [Copia de seguridad de tu PowerPlay (el paso más importante)](#s2)
3. [Comprueba que es para tu PowerPlay](#s3)
4. [Crea el firmware modificado](#s4)
5. [Instalación y manejo](#s5)
6. [Volver al estado original](#s6)
7. [Si algo no va bien](#s7)
8. [Anexo: formatear la tarjeta en FAT32](#s8)

---

<a id="s1"></a>

## 1. Qué necesitas

| Qué | Por qué |
|---|---|
| **PowerPlay cuyo menú dice `0002.0032.0001`** | El blanco funciona. Uno negro con la misma línea también debería, pero **no está probado**, porque no lo tengo. El negro SE (`RS_M860`) y el que lleva HDMI (`RS_M860_HDMI`) **aún no son compatibles**, tienen otro chip y este archivo los estropearía. Si tiene este modelo y quiere probarlo, póngase en contacto. Le enviaré el código fuente ([Contactar en GitHub](https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=other_model.md)). |
| **Firmware v2.0032.01 en el PowerPlay** | Lo ves en el menú original: **General → Firmware Version**. |
| **El `powerplay.bin` original v2.0032.01** | De él se crea el firmware modificado. [Descárgalo del fabricante](https://orqafpv.freshdesk.com/support/solutions/folders/48000703544) o usa el que ya tengas. |
| **Tarjeta microSD de 32 GB o menos** | Tiene que ser **FAT32**. Al formatearla se borra, así que nada importante dentro. |
| **Lector de tarjetas SD** | Para copiar los archivos. |
| **Cargador o batería cargada** | Durante la actualización no puede faltar la corriente. |
| **La guía** | En la [web](https://theberwin.github.io/M-POWERPLAY-FX/?lang=es), en cualquier navegador, también en el teléfono. |

> [!TIP]
> En Windows activa las extensiones: en el Explorador, **Ver → Mostrar → Extensiones de nombre de archivo**. Si no, un archivo puede acabar llamándose `DumpNor2SD.bin.txt` sin que te des cuenta.

---

<a id="s2"></a>

## 2. Copia de seguridad de tu PowerPlay (el paso más importante)

El PowerPlay tiene una función oculta que copia **toda su memoria** a la tarjeta SD. No se escribe nada en el aparato, solo se lee. Esta copia es tu red de seguridad.

### 2.1 Prepara la tarjeta

1. La tarjeta debe estar en FAT32 ([anexo](#s8)). Si ya lo está, `DCIM` (vídeos) e `IndexData.txt` (número del último vídeo) pueden quedarse. Nada más, sobre todo ningún `powerplay.bin`.
2. En la tarjeta **no** puede haber ningún `powerplay.bin`, o el PowerPlay empezará una actualización.

### 2.2 Crea un archivo vacío `DumpNor2SD.bin`

La guía web puede guardar este archivo por ti. A mano: tiene que estar directamente en la tarjeta, no en una carpeta, y llamarse **exactamente** `DumpNor2SD.bin`.

**Windows**
1. Abre la tarjeta en el Explorador.
2. Clic derecho en un hueco, **Nuevo → Documento de texto**.
3. Cámbiale el nombre a `DumpNor2SD.bin` y confirma la nueva extensión con **Sí**.
4. Comprueba que **no** se llama `DumpNor2SD.bin.txt`.

**macOS**
1. Abre **Terminal** (Cmd + espacio, escribe Terminal).
2. Escribe `touch ` con un espacio, arrastra el icono de la tarjeta a la ventana, añade `/DumpNor2SD.bin` y pulsa Intro. Queda así:
   ```
   touch /Volumes/NO\ NAME/DumpNor2SD.bin
   ```
3. Comprueba en el Finder que la tarjeta tiene `DumpNor2SD.bin` con 0 bytes.

### 2.3 Haz la copia

1. Expulsa la tarjeta de forma segura.
2. Con el PowerPlay **apagado**, mete la tarjeta.
3. Conecta el cargador o una batería cargada.
4. **Enciende el PowerPlay.** Empieza a copiar su memoria a la tarjeta.
5. **Espera al menos 2 minutos** sin tocar nada. Al rato la pantalla dice que el volcado (dump) está bien.
6. La pantalla **se queda así** (una D verde) y el PowerPlay **no se apaga con el botón**. Es normal.
7. **Atención: saca la batería solo cuando la copia haya terminado**, es decir, cuando la pantalla diga Dump NOR to SD OK. Antes no toques nada. Después **desconecta el cargador, saca la batería** y retira la tarjeta.

### 2.4 Guarda bien la copia

1. Mete la tarjeta en el ordenador.
2. `DumpNor2SD.bin` debe tener ahora exactamente **8.388.608 bytes** (8 MB). Si tiene 0 bytes, la copia no se hizo ([capítulo 7](#s7)).
3. **Cópialo en dos sitios distintos**, por ejemplo el ordenador y una nube o un USB.
4. **Borra `DumpNor2SD.bin` de la tarjeta.** Si no, el PowerPlay hará la copia y se parará en cada arranque.

---

<a id="s3"></a>

## 3. Comprueba que es para tu PowerPlay

1. Abre la guía y ve al paso de comprobación de la copia.
2. Arrastra tu copia al recuadro.

| Resultado | Qué hacer |
|---|---|
| **Coincide** | Sigue adelante. |
| **No coincide** | **Para. No instales nada.** Tu PowerPlay tiene otro firmware u otro hardware. |

3. Guarda ahora mismo tu vuelta atrás con el botón de debajo. Obtienes `powerplay-original.bin`, que deja tu PowerPlay **exactamente como está hoy**, con sus ajustes. Guárdalo junto a la copia.

---

<a id="s4"></a>

## 4. Crea el firmware modificado

1. Paso del firmware original: arrastra el `powerplay.bin` original v2.0032.01. Si la página dice que es otro archivo, tienes otra versión o uno modificado. Si la descarga no funciona, pulsa **Usar la copia**: tu copia del capítulo 2 contiene el mismo firmware y la guía lo saca de ahí.
2. Paso **Idioma del menú**: el inglés está desde el principio. Cualquiera de los otros diez idiomas se puede añadir o quitar, también el inglés si queda otro. Debajo se elige el idioma al encender, que también usa la línea de la pantalla de inicio.
2. Paso **Títulos**: cinco lugares, los mismos que en el PowerPlay. *Títulos 1* están en el idioma del menú, *Títulos 2* en inglés y *Títulos 3* vacíos para tus 15 líneas. Puedes cambiar cada línea y cada idioma, y eliges la letra. Los dos últimos lugares son para pegatinas: un clic activa o desactiva cada una de las 70. El espacio para el vídeo de inicio está siempre reservado.
3. En el paso **Crear el firmware** el botón **Pantalla de inicio** abre una parte opcional: lo que aparece al encender. Sin cambios es el espectáculo con el láser. En su lugar se puede poner una imagen o un vídeo propio. Un vídeo puede durar 3 segundos: se mueve el marco a la parte deseada y se ajusta la duración. La guía hace que quepa en la memoria, los trozos cortos y tranquilos se ven mejor.
4. Último paso: un clic y se guarda el nuevo `powerplay.bin`.

> [!NOTE]
> La guía funciona solo en tu navegador, no se sube nada.

---

<a id="s5"></a>

## 5. Instalación y manejo

### 5.1 Preparación

1. **¿Has hecho los capítulos 2 y 3?** ¿Copia en dos sitios y la comprobación dice que coincide? Si no, vuelve atrás.
2. **Carga del todo** el PowerPlay y deja el cargador conectado.
3. La tarjeta debe ser FAT32. Una tarjeta que ya funciona en el PowerPlay no hace falta formatearla.
4. Copia a la tarjeta el `powerplay.bin` modificado. `DCIM` e `IndexData.txt` pueden quedarse, no hay que borrar nada. Solo puede haber un archivo `.bin` en la tarjeta:
   * directamente en la tarjeta, no en una carpeta,
   * con el nombre exacto `powerplay.bin`,
   * **sin** `mcu.bin` ni `DumpNor2SD.bin` en la tarjeta.
5. Expulsa la tarjeta de forma segura.

### 5.2 Instalación

1. PowerPlay apagado, mete la tarjeta.
2. Enciéndelo. La pantalla muestra *Write ARM Firmware* y una barra de progreso.
3. **No hagas nada durante la actualización:** no lo apagues, no saques la tarjeta, no quites la corriente. Espera a que arranque o se apague solo (de 2 a 5 minutos).
4. Después se apaga solo. Es normal, vuelve a encenderlo.
5. El PowerPlay borra él mismo `powerplay.bin` de la tarjeta. Si sigue ahí, bórralo para que la actualización no se repita.

### 5.3 Qué comprobar después

1. ¿Arranca el PowerPlay y se ve la imagen en vivo?
2. Tras una actualización los ajustes vuelven a los de fábrica. Revisa **fecha, hora y calidad de vídeo**.
3. Primero sale el espectáculo de inicio (cualquier botón lo salta) y luego la imagen en vivo. En el menú hay nueve iconos a la izquierda y las filas al lado. Si se abre el menú azul original con una línea **FX: ...**, los efectos no se cargaron y la cámara funciona como la original. Envíame ese texto, por favor.
4. **Tu idioma:** ya está puesto el que elegiste en la guía. Puedes cambiarlo cuando quieras en la última pestaña (el engranaje), fila **Language → Español**.
5. Empieza con algo ligero: *Efecto 1* → *B y N*. Graba un clip corto y reprodúcelo. Luego prueba los demás.

### 5.4 Manejo

| En la imagen en vivo | Resultado |
|---|---|
| Rueda a la derecha | efecto siguiente |
| Rueda a la izquierda | efecto anterior |
| Mantener la rueda a la derecha | más intenso |
| Mantener la rueda a la izquierda | más suave |
| Mantener la rueda justo al encender | arranca sin los efectos recordados |

* El nombre del efecto aparece un momento en la pantalla, no se graba.
* Efectos, colores, marcos, títulos, interferencias y transiciones se ven **en la pantalla y en la grabación**. Histograma, nivel de audio, iconos, REC, tiempo y velocidad solo en la pantalla.
* **La rueda fuera del menú.** *General* → *Rueda sin menú*. Todo está en una página propia, OK en esta fila la abre. *Efecto 1*: girar recorre los efectos, mantener cambia la fuerza. *Efectos en la rueda* elige cuáles, *Orden* decide si van en orden o al azar. *Macros*: girar a la izquierda, girar a la derecha, mantener a la izquierda y mantener a la derecha inician cada uno un efecto a elección, el mismo gesto lo apaga. *No*: la rueda no hace nada allí. Es una función experimental y puede no funcionar en todos los aparatos.
* **Los ajustes del aparato se quedan siempre:** idioma, colores, iconos, sonidos, micrófono, bitrate, etc.
* **Con los efectos decides tú:** *General* → *Recordar efectos*.
  * **No** (por defecto): cada arranque empieza con la imagen limpia.
  * **Sí**: efectos, colores de imagen, marco y título vuelven unos tres segundos después de encender. Apaga con el botón. Si sacas la batería, solo se guarda lo que pusiste en el menú.
* Si un efecto recordado da problemas, **mantén la rueda justo al encender** y arranca sin él.

### 5.5 El menú

<img src="img/es/walk.webp" width="480" alt="El menú">

| Botón | Qué hace |
|---|---|
| Rueda | fila siguiente. Tras la última sigue la pestaña siguiente |
| Pulsar la rueda | abre una lista o un deslizador, confirma la elección |
| Menú (atrás) | sale de la lista sin cambios, de las filas a los iconos, de los iconos fuera |

En una lista **ves el cambio al momento en la imagen**, antes de confirmarlo. El punto marca lo que está puesto. El menú se abre donde lo dejaste. Un punto en el icono de una pestaña significa que hay algo activo en ella. Mientras eliges un título, su estilo o su lugar, la lista se acorta y se aparta, así ves el título.

**Los deslizadores** se abren como una franja abajo, así ves toda la imagen. Rueda a la derecha es más, a la izquierda menos, pulsa para confirmar, atrás recupera el valor anterior.

**Iconos en la imagen.** La esquina muestra lo que está activo. El número de 1 a 5 en un icono es el número del efecto en el menú. Elige la esquina o apágalos: *Pantalla LCD* → *Iconos*.

**Los marcos de cámaras, del teléfono y de la tele** tienen *Zoom del marco*: del aparato entero a solo el marco de su pantalla.

| Pestaña | Qué contiene |
|---|---|
| **Archivos** | tus vídeos con vista previa: reproducir, bloquear, borrar. El reproductor original, borrar todo, formatear, espacio libre |
| **Imagen** | colores, brillo, contraste, saturación, matiz de verde a púrpura, viñeta negra o blanca, zoom. El botón rojo del final devuelve los valores iniciales |
| **Efectos** | cinco puestos en fila para cinco efectos superpuestos. Pulsa un puesto y debajo se abren su efecto, estilo y fuerza, atrás lo cierra y el puesto muestra el icono. Debajo, el cambio automático y un gran botón rojo que apaga todos los efectos |
| **Superposición** | marco y su zoom, pantalla de tele sobre todo, señales en la imagen, interferencias al azar, inicio y fin del clip. El botón rojo del final los apaga todos |
| **Títulos** | cinco lugares uno al lado del otro: tres títulos con estilo y lugar, dos pegatinas con tamaño y lugar. Pueden estar todos a la vez en el vídeo. El botón rojo los apaga |
| **Grabación** | modo, calidad, bitrate, fotogramas (60, 30 NTSC, 50, 25 PAL, 24 cine o propio de 1 a 60), sin saltos, duración del clip, time lapse. Bitrate e imágenes por segundo cuentan desde la siguiente grabación |
| **Sonido** | grabación de sonido, micrófono en dB, pitido de inicio y de fin, un pitido cada pocos minutos que recuerda que sigue grabando, pitido de botones |
| **Pantalla LCD** | iconos, histograma (también en RGB), nivel de audio en dB, lugar de REC y del tiempo, información de velocidad |
| **General** | guía de iconos, idioma, colores y transparencia del menú, ayuda junto al menú, rueda, recordar efectos, intro, apagado automático, reloj, versión con código QR, apóyame, restablecer |

**Archivos.** El vídeo más nuevo está arriba. Al pulsar la rueda sobre un vídeo aparecen *Reproducir*, *Bloquear* y *Borrar*. Un vídeo bloqueado sobrevive a *Borrar todo*. *Borrar todo* y *Formatear SD* solo se pueden confirmar tras cinco segundos, y después la pregunta se repite. La barra de abajo muestra lo llena que está la tarjeta. Al salir del reproductor se vuelve a la lista.

**Pitidos.** Uno significa inicio, dos fin. En la pestaña *Sonido* cada uno puede ser uno, dos o ninguno, y suena al momento. Suenan antes de empezar a grabar y después de terminar, así que no están en el vídeo. Otra duración, tono o número no es posible, el PowerPlay solo conoce estas dos señales.

**Interferencias.** Fallos digitales o ruido de cinta llegan solos y cada vez son distintos. *Frecuencia* va de pocos segundos a varios minutos, por ejemplo cada 5 a 15 s, y *Fuerza* es un deslizador.

**Histograma y nivel de audio.** A la izquierda lo oscuro, a la derecha lo claro. Una barra roja en el extremo derecho significa blanco quemado, en el izquierdo negro perdido. El nivel de audio tiene las marcas de una videocámara: verde está bien, amarillo es fuerte, rojo es demasiado. El nivel puede estar abajo, arriba o en vertical a la izquierda o la derecha, y nunca tapa el histograma.

**Qué significa cada icono.** *General* → *Guía de iconos* muestra todos los iconos con su nombre por orden alfabético. El ojo tachado junto al título *Pantalla LCD* dice que todo lo de esa pestaña solo está en la pantalla y nunca en el vídeo.

**Fotogramas por segundo.** La cámara decide cuántos hay: NTSC (América, Japón) envía 60 por segundo, PAL (Europa) envía 50. El PowerPlay puede grabar todos o menos, nunca más. Lo más fluido son los números de tu norma: 60 o 30 con NTSC, 50 o 25 con PAL. *Propia* abre un deslizador de 1 a 60: por debajo de 24 el archivo conserva una frecuencia normal, así lo abre cualquier reproductor, y solo la imagen cambia tan poco como quieras. El parpadeo de las lámparas no se cura aquí, depende del obturador de la cámara: en Europa usa una cámara PAL, en América una NTSC.

**Sin saltos.** Una cámara analógica envía cada imagen en dos mitades, y una de ellas va una línea más abajo. El firmware original muestra las dos a la misma altura y todo tiembla arriba y abajo. *Grabación* → *Sin saltos* averigua cuál es cuál y la coloca en su sitio. Está activado de serie y solo importa en 60 / 50 fps.

**Apagado automático.** *General* → *Autoapagado*. Tras el tiempo elegido sin señal de cámara, sin sonido y sin botones, el PowerPlay se apaga solo. La nieve que se ve sin cámara no cuenta como imagen. Avisa diez segundos antes y nunca lo hace mientras graba.

**Auto FX** muestra solo uno de los efectos de los puestos 1 a 5 y lo cambia solo. *Intervalo*: un tiempo fijo de 1 a 60 segundos, uno aleatorio entre *De* y *A*, o con cada clip. *Orden*: 1 a 5, 5 a 1 o al azar. Los puestos vacíos se omiten.

> [!TIP]
> Cinco efectos a la vez son mucho trabajo para el chip. Cuando no llega, calcula menos líneas o solo una de cada dos imágenes. **30 / 25 fps** le da el doble de tiempo. *Pantalla LCD* → *Info velocidad* muestra lo que cuesta, envíame esos números, por favor.

### 5.6 Qué probar

En la [página principal](README.es.md) hay doce recetas con imágenes en movimiento.

---

<a id="s6"></a>

## 6. Volver al estado original

Las dos opciones se instalan igual que en el capítulo 5. La guía tiene una página para esto, **Volver al original**, debajo del último paso: suelta ahí tu copia y guarda el `powerplay.bin` terminado.

| Archivo | Resultado |
|---|---|
| **`powerplay.bin` original v2.0032.01** | Vuelve el firmware original, ajustes de fábrica. |
| **`powerplay-original.bin` del capítulo 3** | Exactamente el estado de la copia, con sus ajustes. **Cámbiale el nombre a `powerplay.bin`** antes de copiarlo. |

1. Formatea la tarjeta en FAT32.
2. Copia en ella uno de los dos archivos como `powerplay.bin`.
3. PowerPlay bien cargado y apagado, mete la tarjeta, enciende y espera a que termine.
4. El PowerPlay borra él mismo `powerplay.bin` de la tarjeta. Si sigue ahí, bórralo para que la actualización no se repita.

---

<a id="s7"></a>

## 7. Si algo no va bien

**`DumpNor2SD.bin` sigue con 0 bytes tras la copia**
* Nombre incorrecto (por ejemplo `DumpNor2SD.bin.txt`) o dentro de una carpeta. Corrígelo e inténtalo otra vez.
* La tarjeta no es FAT32. Formatéala ([anexo](#s8)) e inténtalo otra vez.
* También había un `powerplay.bin` en la tarjeta. Tiene prioridad, bórralo.

**Tras la copia el PowerPlay se para y no responde**
* Es correcto, el botón no funciona ahora. Desconecta el cargador, saca la batería, saca la tarjeta y borra de ella `DumpNor2SD.bin`.

**La guía dice que es otro archivo**
* Otra versión distinta de 2.0032.01, o un archivo que alguien ya modificó (por ejemplo INVIZ REPLAY). Necesitas exactamente el original v2.0032.01.

**La actualización no empieza**
* El archivo debe llamarse exactamente `powerplay.bin` y estar directamente en la tarjeta.
* La tarjeta tiene que ser FAT32. Prueba una de 32 GB o menos.

**El PowerPlay no acepta `powerplay-original.bin`**
* Usa en su lugar el `powerplay.bin` original v2.0032.01 y pon tus ajustes a mano.

**Después de instalar se abre el menú original**
* ¿Hay una línea **FX: ...** en él? Envíame el texto, por favor.
* Mira **General → Firmware Version** y repite la instalación.

**La imagen va a saltos, se congela o un efecto falla**
* Saca la batería y vuelve a encender. Con *Recordar efectos* activado, mantén la rueda justo al encender.
* Dime qué efecto era y qué muestra *Pantalla LCD* → *Info velocidad*.

**El PowerPlay no arranca después de instalar (pantalla negra)**
1. **No te asustes y no lo abras todavía.**
2. Instala el `powerplay.bin` original (capítulo 6). La actualización desde la tarjeta la arranca el control de la tarjeta, no el menú, así que puede funcionar aunque lo demás no vaya.
3. Si tampoco ayuda, queda escribir la copia directamente en el chip de memoria con un programador (por ejemplo **CH341A** con pinza **SOIC8**). Se escribe el archivo **`DumpNor2SD.bin`** tal cual, no `powerplay.bin`. Hay que abrir el PowerPlay y tener algo de experiencia con electrónica. Si dudas, escríbeme en GitHub.

**Nunca**
* apagues ni saques la tarjeta durante la actualización,
* pongas un archivo `mcu.bin` en la tarjeta,
* instales esto en un PowerPlay SE negro ni en un Gen2 HDMI.

**¿Otra cosa, o un deseo? Escríbeme en GitHub, bastan unas palabras:**

<b><a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=problem.md">Informar de un problema</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=effect_request.md">Pedir un efecto</a> &nbsp;|&nbsp; <a href="https://github.com/TheBerwin/M-POWERPLAY-FX/issues/new?template=test_report.md">Contar cómo ha ido</a></b>

---

<a id="s8"></a>

## 8. Anexo: formatear la tarjeta en FAT32

> [!CAUTION]
> Formatear borra todo lo que hay en la tarjeta. Copia antes tus grabaciones.

**macOS**
1. Abre **Utilidad de Discos**.
2. **Visualización → Mostrar todos los dispositivos**.
3. Elige a la izquierda la **tarjeta entera** (la entrada de arriba, no el volumen de debajo).
4. **Borrar**: Formato **MS-DOS (FAT)**, Esquema **Registro de arranque maestro**, confirma con **Borrar**.

**Windows, tarjeta de 32 GB o menos**
1. Clic derecho en la tarjeta en el Explorador, **Formatear**.
2. Sistema de archivos **FAT32**, marca **Formato rápido**, **Iniciar**.

**Windows, tarjeta más grande**
* Windows solo ofrece exFAT para ellas. Lo más fácil es una tarjeta de 32 GB o menos, formatearla en un Mac o una herramienta FAT32 de otro fabricante.

---

<p align="center"><a href="https://ko-fi.com/martinfilip"><img src="img/es/kofi.svg" width="760" alt="ko-fi.com/martinfilip"></a></p>

<p align="center"><a href="https://github.com/TheBerwin/M-POWERPLAY-FX"><img src="img/es/star.svg" width="760" alt="Una estrella en GitHub también ayuda."></a></p>
