# El Plan

**Plan de rodaje para cine y TV: desglose, tablero de tiras, calendario, plan de jornadas e informes, en el formato `.msd`.**

*macOS 14 (Sonoma) o más nuevo · Mac con chip Apple*

El Plan hace el trabajo del plan de rodaje de principio a fin: hojas de desglose con los elementos
de cada escena, el tablero de tiras con jornadas y rótulos, el calendario, el plan de jornadas (Day
Out of Days), alertas, informes y el diseño de las tiras. Abre y guarda planes en el formato `.msd`
e importa guiones `.fdx` y archivos `.sex`.

El `.msd` que guarda El Plan sigue en el formato estándar, y todo lo nuevo de El Plan queda en una
carpeta a su lado.

Todo funciona en su Mac: ningún archivo se envía afuera.

---

## Instalar

1. Abra el `.dmg` y arrastre **The Plan** a la carpeta **Aplicaciones**. Si ya hay una versión
   allí, elija **Reemplazar**.
2. Abra la app. La primera vez macOS la bloquea, porque la app no tiene firma paga de Apple:
   vaya a **Ajustes del Sistema → Privacidad y seguridad** y haga clic en **Abrir igualmente**.
   Después de eso se abre normalmente.

   O, de una vez, desde la Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/The Plan.app"
   ```

El nombre de la app sigue el idioma elegido: **The Plan** (inglés), **O Plano** (portugués),
**El Plan** (español); la app cambia su propio nombre al cerrarse.

## Actualizaciones

La app busca una versión nueva una vez al día. Cuando la encuentra, muestra lo que cambió y pregunta
si puede instalarla; se actualiza y vuelve a abrirse sola. Para buscar en el momento: menú
**El Plan → Buscar actualizaciones…**. Para activar o desactivar la búsqueda automática:
**El Plan → Ajustes…** (⌘,).

---

## Cómo usar

1. **Empiece un plan:** desde la pantalla de bienvenida o el menú **Archivo**: **Nuevo Plan**,
   abra un `.msd` (**Abrir…**) o importe el guion (`.fdx` o `.sex`). Cada escena se convierte en
   una hoja de desglose, con los elementos marcados en el guion.
2. **Hojas de Desglose:** revise cada escena — decorado, interior/exterior, día/noche, páginas,
   sinopsis — y marque los elementos por categoría (reparto, atrezo, vestuario, vehículos…).
3. **Tablero de Tiras:** arrastre las tiras para armar el orden de rodaje, ponga los **cortes de
   jornada** (o use **Cortes Autom.** por páginas o por tiempo) y los **rótulos** de aviso. Lo que
   queda después del último corte, y el **Cementerio**, todavía no está programado.
4. **Calendario:** la fecha de inicio, los días libres de la semana, feriados y días de viaje. Las
   jornadas caen en los días de trabajo.
5. **Plan de Jornadas:** para cada categoría, quién trabaja cada día (S inicio, W trabajo, F fin,
   H espera…), con los totales.
6. **Conflictos:** la revisión del proyecto (vea abajo).
7. **Informes:** los informes listos y los diseños que vinieron en el `.msd`; **Imprimir / Guardar PDF…**.
8. **Guardar** (⌘S) crea la carpeta del proyecto (vea abajo).

**Consejos:** el ⓘ junto a un campo o título explica para qué sirve. Para ocultarlos:
**El Plan → Ajustes… → General → Mostrar consejos (ⓘ) junto a los campos**.

**Apariencia:** clara, oscura o igual al sistema, en **El Plan → Ajustes… → General → Apariencia**.
Las tiras, la cabecera del tablero y las vistas previas de impresión mantienen los colores del papel.

**PDF claro u oscuro:** en la vista previa de impresión de un informe, **Claro (impresión)** para el
papel u **Oscuro (pantalla)** para leer en la computadora. La elección se guarda en cada plan, por informe.

**Salida y puesta del sol:** en **Calendario → Salida y puesta del sol**, pegue las coordenadas del
lugar (de cualquier mapa) y elija la zona horaria; cada día muestra los horarios, calculados en el Mac, sin internet.

**Columnas:** arrastre el título de una columna para moverla, en las tablas y en el Tablero de Tiras; haga
clic derecho en los títulos para ocultar o mostrar columnas. En el tablero, arrastre el borde derecho para cambiar el ancho; la impresión lo sigue.

**Normas de su país:** en **Conflictos → Reglas…** elija las normas laborales (Brasil, España, Reino Unido o
SAG-AFTRA, o las suyas, guardadas con un nombre) para revisar el descanso entre jornadas y la jornada máxima,
estimados con los tiempos de las tiras; también señala reparto citado en la sinopsis y fuera del desglose y locaciones
sin dirección (**Conflictos → Locaciones y Mapas…**).

**Qué cambió:** **Archivo → Qué Cambió…** compara el plan abierto con la última versión guardada, una copia de
seguridad u otro archivo: tiras que cambiaron de día, hojas nuevas, eliminadas o modificadas, elementos y fechas del calendario, en colores.

**Lado a lado:** en Qué Cambió, **Lado a Lado** muestra el tablero anterior junto al abierto, con las tiras cambiadas
marcadas en colores; Cambio Siguiente las recorre.

**Publicar:** **Archivo → Publicar…** guarda los impresos elegidos como PDF en una carpeta: `Current` tiene la
versión más reciente, `Archive` guarda todas las versiones con lo que cambió y `Publications.txt` las lista con sus notas.
Solo se reemplazan los archivos que escribió El Plan.

**Guion en PDF, también escaneado:** **Archivo → Importar → Importar Guion (PDF)…** convierte un guion en PDF en hojas de desglose: cada encabezado de escena da Int/Ext, decorado y Día/Noche, los personajes que hablan pasan al reparto, la primera línea de acción es la sinopsis y la parte de la página que ocupa cada escena da su duración en octavos. Las páginas que son imagen (un guion escaneado) se leen con el reconocimiento de texto del propio Mac, en su ordenador, sin internet. Las escenas marcadas como OMITTED se cuentan y se dejan fuera; los encabezados de página, las marcas de revisión y las marcas de agua se ignoran. Revise después las hojas con el guion; un Deshacer deshace toda la importación.

**Clima:** en el panel lateral del calendario, **Clima → Mostrar la previsión en el calendario** (apagado hasta que lo active) pone el cielo, la máxima y la mínima y la lluvia de cada día en el calendario. Automática elige una fuente gratuita para el lugar: el servicio meteorológico de EE. UU. (NWS) en Estados Unidos, AEMET en España cuando tiene su clave, MET Norway en el resto del mundo; Open-Meteo, Met Office y Windy funcionan con su propia clave (**Fuentes y Claves…** tiene un botón a la página de registro de cada sitio; las claves quedan en el Llavero del Mac). Los días de previsión van en un contorno continuo; los días más allá de la previsión muestran la media de los últimos diez años de NASA POWER, en un contorno discontinuo con ≈. Solo se envían las coordenadas del lugar, y solo al actualizar. La comprobación de Conflictos señala lluvia prevista en un día con escenas exteriores.

**Locaciones y Mapas:** **Conflictos → Locaciones y Mapas…** guarda la dirección de cada locación. Active **Usar mapas (Apple Maps)** (apagado hasta que lo active) y escriba la base desde donde sale el equipo: **Buscar Todas en el Mapa** encuentra cada locación, el trayecto en coche desde la base y los tres hospitales o urgencias más cercanos en coche (elija otro de la lista si prefiere), en un mapa con los dos trayectos. **Ruta desde la Base** y **Ruta al Hospital** abren el camino en Mapas. Las direcciones solo van a Apple cuando las busca; lo encontrado se guarda con el plan. Confirme el hospital antes del rodaje: los mapas pueden estar desactualizados.

**Revisión del guion y diccionarios:** tras leer un guion (**Importar Guion (.fdx)…** o **(PDF)…**), una ventana de revisión lista los elementos encontrados en el texto de cada escena — utilería, vehículos, animales, efectos, vestuario, maquillaje, figuración — cada uno con la seguridad que tiene El Plan (Seguro, Probable, Duda), las dudas primero. Marque lo que entra, corrija un nombre o elija otra categoría, e **Importar** crea las hojas. Los personajes que hablan son seguros; una palabra solo dicha, o escrita en mayúsculas, viene como duda. Sus elecciones enseñan al diccionario: **Ajustes → Diccionario** muestra sus palabras por categoría (palabras en español, inglés y portugués van a la misma categoría), las exporta, las comparte (**Compartir…**: Mail, Mensajes, AirDrop) e importa las de otra persona sin sobrescribir nada. Las palabras en que los diccionarios no coinciden (elegidas de dos maneras casi el mismo número de veces, o que otra persona puso en otra categoría) aparecen en **Conflictos para revisar**, con un botón para cada categoría, y llegan como duda en la próxima revisión. Las palabras que de verdad son dos cosas (una máscara: vestuario o atrezo) llegan como duda mostrando las dos categorías. El diccionario de la app tiene más de cuatro mil palabras en los tres idiomas, reunidas leyendo guiones. Las palabras marcadas con el candado (nombres, términos propios de la producción) quedan en el proyecto y nunca se exportan. El guion nunca sale de tu Mac.

**Revisiones del guion:** cuando llega una nueva versión del guion, **Archivo → Importar → Importar Revisión del Guion…** la lee (.fdx o PDF) y la compara con las hojas de desglose, escena por escena, por número de escena: escenas nuevas, escenas que ya no están en el guion, encabezado cambiado (interior o exterior, decorado, día o noche), duración y página del guion, personajes que ahora hablan o ya no, elementos marcados o mencionados por primera vez y el propio texto, con las palabras quitadas tachadas en rojo y las nuevas en verde. Cada cambio tiene su marca y nada llega al plan hasta **Aplicar**; **Editar → Deshacer** lo revierte todo. Una escena que ya no está en el guion nunca se borra: su tira va al cementerio, marcada como omitida.

**Varias ventanas:** cualquier pantalla se abre en su propia ventana (**Ventana → Abrir en Ventana Nueva**, o clic derecho en la barra lateral), todas mostrando el mismo plan: lo que se cambia en una aparece al instante en las otras, **Deshacer** revierte el último cambio venga de la ventana que venga, y la tira u hoja seleccionada es la misma en todas. Pedir una pantalla que tiene su propia ventana la trae al frente. **Organizar Lado a Lado** reparte el monitor (lado a lado en uno ancho, una encima de la otra en uno más pequeño); **Organizar para Dos Monitores** pone la ventana principal en un monitor y las ventanas de pantallas en el otro. Las ventanas que quedaron abiertas vuelven a su sitio al abrir la app. **Abrir Otro Plan al Lado…** abre otro proyecto, .msd o copia de seguridad junto a este como copia de consulta: nada de lo hecho en ella se guarda.

**Orden del Día:** **Plan → Orden del Día…** arma la orden del día de cada jornada desde el plan, en bloques que se muestran, ocultan y cambian de sitio, además de bloques libres suyos: cabecera, contactos, avisos, salida y puesta del sol (y el clima, cuando está activado), los horarios del día, localizaciones con su dirección (y el trayecto desde la base y el hospital más cercano, cuando los mapas están activados), escenas hora a hora con la comida en su lugar, citaciones del reparto calculadas por la primera escena de cada personaje, figuración, lo que necesita cada departamento, la próxima jornada y los cambios desde la última versión. Una hora escrita a mano se queda y se marca; cuando el plan sugiere otra, lo dice y la ofrece. **Emitir Versión** guarda lo que decía la orden del día, y la siguiente versión marca qué cambió. **Contactos…** lista equipo, reparto (cada uno junto a su personaje), localizaciones, base y hospital, guardados con el proyecto y nunca en el .msd. **Vista Previa y PDF…** la imprime o la guarda, clara para el papel u oscura para la pantalla.

**Plantillas y armado de la Orden del Día:** el menú arriba del editor de la Orden del Día trae seis plantillas listas: Página Abierta (la que viene primero), Mosaico (todos los campos de una orden del día completa, en cajas), Trípode (tres columnas arriba: lugares, los horarios del día destacados, hospital y clima), Foco (la citación general grande en el medio), Agenda (el día como citas, para reuniones y pruebas) y Bolsillo (una página compacta). Usar una pregunta antes y se deshace en un paso; los bloques que creó usted quedan al final. **Guardar como Plantilla…** guarda las suyas (Documentos/The Plan/Call Sheets/). Haga clic en un bloque, en la lista o en la página, para elegir el título, el lugar (fila propia, al lado del anterior o debajo), el ancho, el color de la franja del título y el estilo (horarios lado a lado, en lista o destacados; escenas en línea de tiempo, de la citación al fin de la jornada; contactos anchos; locaciones en una línea o la línea de hospitales). Las tablas (escenas, elenco, extras, departamentos, citaciones por función) usan los campos del programa como columnas, en cualquier orden, nombre y ancho, además de columnas suyas llenadas a mano, para todos los días o solo uno; las tablas libres guardan filas suyas. En **Toda Orden del Día**, elija el aspecto abierto o en cuadrícula (cada bloque en una caja) y agregue logos, que entran junto a la cabecera como bloques de imagen. Al imprimir, ninguna tabla se corta en medio de una fila: el bloque pasa a la página siguiente.

**Armar la Orden del Día como un lego:** la página es una cuadrícula de doce columnas. Arrastre un bloque sobre otro: en los bordes laterales va al lado (hasta cuatro por fila), arriba o abajo va encima o debajo; mientras arrastra, aparecen las columnas y una barra muestra dónde va a quedar. La manija al costado de un bloque seleccionado cambia el ancho en doceavos (también las flechas ← y →), y la fila siempre suma doce. El primer o el último bloque de una fila puede bajar varias filas (**Altura** en el inspector): las filas de abajo quedan a su lado. La altura de cada bloque es automática y crece con el contenido. El bloque **Imagen** (el + de la lista) muestra un archivo, una imagen del proyecto, la foto de la locación del día, el mapa de la locación (con los mapas activados) o un logo, entera o llenando el cuadro, con altura y leyenda; un día puede tener su propia imagen. Cualquier plantilla lista sirve de punto de partida, y **Guardar como Plantilla…** guarda su armado.

**Campos del plan en la Orden del Día:** el bloque **Campos del Plan** (el + de la lista de bloques) muestra cualquier campo del programa: los de la producción (título, episodio, número de producción, empresa, dirección, producción, 1.er AD, UPM, versión del guion, preparado por), los de la jornada (jornada N de M, fecha, versión, páginas, escenas, decorados, locaciones, amanecer y atardecer), todos los horarios del día y cualquier categoría de elementos, con los elementos del día y sus escenas. Los campos suyos guardan un valor para todos los días que una jornada puede cambiar. Muéstrelos dos por línea, lado a lado (cada uno con su ancho) o uno debajo del otro.

**Reparto, figuración y tamaño del texto:** las tablas de reparto y figuración encuentran sus categorías por el nombre (Reparto, Elenco de Reparto, Figuración y parecidos, en cualquier idioma); elija cuáles cuentan en **Todas las Órdenes del Día**, donde el **Tamaño del Texto** (de 100 a 70 %) también hace que un día lleno quepa en menos páginas. Cada bloque de Departamentos puede mostrar solo las categorías elegidas. Un elemento en todas las escenas del día muestra "Todas las escenas" y, cuando ninguna escena está marcada con almuerzo antes, la franja del almuerzo va después de la última escena. El PDF mantiene todo texto y toda línea de las tablas.

**Lo que viene:** **Ayuda → Hoja de ruta** muestra las próximas etapas de El Plan y en qué punto está cada una.

## La carpeta del proyecto

Guardar crea una carpeta con el nombre del proyecto:

```
Nombre/
  Nombre.msd        el plan en el formato `.msd`
  ThePlan_files/
    project.json    todo lo que guarda El Plan
    images/         las imágenes
```

- El `Nombre.msd` es un plan común en el formato `.msd`. Envíe solo ese archivo a quien usa otro
  programa.
- Si alguien edita el `.msd` en otro programa, al abrir el proyecto El Plan toma esos cambios y
  mantiene lo que solo él guarda (avisa cuando esto ocurre).
- Abrir un `.msd` suelto no lo modifica: el primer **Guardar** pregunta dónde crear la carpeta.
- El nombre del proyecto abierto aparece arriba de la ventana, y El Plan vuelve a abrir el último
  proyecto guardado al iniciarse (**Ajustes → General** lo desactiva). Sin proyecto para reabrir, o
  si la última sesión terminó en un plan nunca guardado, aparece la pantalla de **bienvenida** con
  las formas de empezar y la **Producción de Ejemplo** para explorar (**El Plan → Pantalla de
  Bienvenida** la muestra de nuevo).

## La carpeta del programa

Además de cada proyecto, El Plan guarda una carpeta propia, **Documentos/The Plan**:

```
Documentos/The Plan/
  Settings.plist    sus preferencias (idioma, aspecto, guardado, copias de seguridad…)
  Dictionary/       el diccionario del desglose de guion
  Templates/        plantillas de plan
  Layouts/          diseños de tiras y de informes
  Call Sheets/      plantillas de Orden del Día
  Backups/          copias de seguridad de los planes
```

Copie esta carpeta a otro Mac para llevar su diccionario, plantillas, diseños y preferencias.
Lo que solo atañe a un Mac (posición de las ventanas, zoom, archivos recientes) queda en las preferencias de ese Mac.

## Guardado y copias de seguridad

- El **guardado automático** viene activado: el plan se guarda solo cada 15 minutos
  (**Ajustes → Guardado Automático** cambia el tiempo, pide preguntar antes o lo desactiva).
- Las **copias** quedan en **Documentos/The Plan/Backups**, en tres capas, todas activadas:
  - en cada guardado, la versión anterior (las últimas 10 por plan);
  - cada hora, mientras haya cambios (las últimas 24);
  - una versión por día, la última del día (30 días; se puede elegir 7, 14, 30 o 90).
- **Archivo → Restaurar desde Copia…** las muestra por día y hora; la elegida se abre como un plan
  nuevo, sin nombre, y la copia en sí no cambia.

## Tiras y términos

- El **Diseño de Tiras** empieza con modelos listos (la tira de dos líneas de El Plan, que es la
  predeterminada, una línea, Clásico y Clásico vertical) y permite dibujar las suyas en
  **Personalizados**.
- **Ajustes → Términos y Traducciones** cambia cómo se muestran los nombres predeterminados
  (categorías y otros) en pantalla y en papel; el archivo del plan mantiene los nombres
  predeterminados.
- Los campos entre llaves (en el texto del corte de jornada, la cabecera del Plan de Jornadas y los
  informes) aparecen en el idioma de la interfaz, como `{Jornada}` y `{Fecha de Hoy}`; el archivo los
  guarda con los nombres que conocen los otros programas.

## Conflictos

La pestaña **Conflictos** revisa el tablero de tiras activo y señala lo que merece atención, en tres
niveles: **Error**, **Atención** y **Nota**.

- Elemento programado en el día de una alerta suya (por ejemplo, un actor no disponible).
- Tira dos veces en el tablero, número de hoja repetido, escena en más de una hoja.
- Jornada vacía, por encima del límite de páginas o de tiempo, o con demasiadas locaciones.
- Actor que rueda de noche y de día al día siguiente (revise el descanso).
- Menor de edad en escena nocturna.
- Espera larga de un actor entre jornadas.
- Hoja programada sin decorado, páginas o reparto; hoja fuera de las jornadas; elemento en ninguna
  hoja.
- Rodaje después de la fecha final del calendario.

**Mostrar** lleva a la hoja, a la jornada o al elemento. **Ignorar** saca el elemento de la cuenta.
En **Límites…** se ajustan los límites (páginas y tiempo por jornada, locaciones, días de espera),
qué nombres de día/noche cuentan como noche y qué categorías son de menores. Los límites y los
elementos ignorados quedan guardados en el proyecto, en la carpeta `ThePlan_files/` (el `.msd` no
cambia).

## Ayuda, problemas y apoyo

- **Ayuda → Informar de un Problema…** abre en el navegador un informe nuevo en la página del
  proyecto en GitHub, ya con la versión de la app, la de macOS y el idioma. Nada se envía sin que
  usted lo vea, y ningún archivo va adjunto: no adjunte planes ni guiones, porque tienen datos
  privados de la producción.
- **Ayuda → El Plan en GitHub** abre la página del proyecto (versiones, novedades e informes).
- **Ayuda → Apoyar con un café (Buy Me a Coffee)**: El Plan es y seguirá siendo gratuito, sin nada
  bloqueado; el apoyo es opcional.

## Privacidad

El Plan guarda todo en su Mac y no envía nada a quien lo hizo. Solo tres cosas pasan por internet, y
solo cuando usted las usa:

- **Mapas** (apagados hasta que usted los active): las direcciones que busca van a Apple Maps.
- **Clima** (apagado hasta que usted lo active): las coordenadas del lugar van a la fuente de clima
  elegida; el pronóstico en la orden del día lleva el crédito de esa fuente, como ella pide.
- **Actualizaciones:** El Plan pregunta a su canal de actualizaciones si hay una versión nueva (sin
  datos sobre usted ni sus planes); puede desactivarlo en **El Plan → Ajustes…**.

## Formato de los archivos

- Lee y guarda planes (`.msd`) y plantillas (`.mst`); un `.msd` protegido con contraseña en otro programa no se abre (quite la contraseña allí antes).
- Los planes guardados mantienen los tableros, rótulos, colores, diseños de tiras, calendarios,
  categorías e imágenes.
- El Plan es un programa independiente, sin vínculo con los fabricantes de otros programas cuyos
  formatos de archivo lee, ni respaldado por ellos.

## Licencia

El Plan © 2026 Guilherme Delamuta es software libre bajo la Licencia Pública General Affero GNU
(AGPL), versión 3 (el archivo `LICENSE`): puede usarlo, copiarlo, modificarlo y compartirlo, y quien
comparta una versión modificada, u ofrezca a otras personas su uso por la red, debe compartir el código
fuente bajo la misma licencia. No tiene garantía.
Las actualizaciones automáticas usan Sparkle (licencia MIT; su aviso está en **Acerca de El Plan**).

## Requisitos

- macOS 14 (Sonoma) o más nuevo.
- Mac con chip Apple.
