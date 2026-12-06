# Wayward — ES Patch (v2026-11-09)

Traducción completa al español de `index.html` (juego autocontenido en un único archivo).

## Qué incluye

- `index.html` — el juego completo con todo el texto en español (narración, diálogos, UI, mensajes de error, ayuda y registro de cambios). El original en inglés queda en `wayward-2026-11-09.html` y en la rama `main`.
- El bundle JavaScript interno fue parcheado in situ (21.442 cadenas sustituidas) y re-verificado sintácticamente con acorn tras el parcheo.

## Alcance de la traducción

- ~14.072 cadenas de juego extraídas por AST y traducidas: 11.283 en la fase de lotes + 2.796 recuperadas en una pasada final.
- Segunda pasada sobre el binario resultante: se localizaron y tradujeron 161 cadenas que el primer extractor no cubría (etiquetas de acción, reacciones de intimidad y escenas con `{w}`/`{target}`).
- Integridad verificada: placeholders (`{w}`, `{p}`, `{when}`, `{target}`, `%w`, `%p`…) intactos; marcadores de interpolación (⟦n⟧) presentes exactamente una vez por cadena.
- Quedan en inglés de forma intencionada: etiquetas de generación de imágenes (prompts SDXL), clases CSS/Tailwind y slugs internos de código.

## Pase de verificación final (jsdom)

- Arnés jsdom con partida completa: verificación de edad → aviso de contenido → título → nueva partida → selección de personaje (Elena) → personalidad → gameplay (Día 1, Preparación). 0 errores en consola.
- Compatibilidad de guardados verificada: una partida generada en el build inglés se carga en el build español sin errores y con el estado rehidratado (día, hora, oro, deuda, stock).
- Pasada de restos sobre la UI real en ejecución: corregidos mapas de etiquetas semi-traducidos (fases del día, días de la semana, clima, estaciones, habitaciones, atributos, reputación, hechizos del grimorio, pestañas de la galería), los mensajes del validador de paquetes de imágenes, la relación "Step-sister" → "Hermanastra", el encabezado de personalidad ("¿Cómo es Elena?"), el changelog ("Mostrar N versiones anteriores"), botones de pago/mejoras y varias plantillas dinámicas a medio traducir ("X está en…", "X está…", "Pay/Pagar", "Go on/Adelante").
- Auditoría final acotada (2 iteraciones) con diccionario inverso + clasificación AST de contexto de visualización: los únicos textos en inglés que quedan son prompts SDXL, clases CSS y slugs internos, todos intencionados.
- Integridad sintáctica re-verificada con acorn tras cada ronda de parcheo.

## Registro (castellano peninsular, tuteo)

- Registro crudo y coloquial del original conservado donde el texto lo pide.
- Los coloquialismos sin equivalente natural peninsular se adaptaron a fórmulas latinas de comprensión internacional.

## Característica añadida: reutilizar el paquete de imágenes de otra chica (personajes personalizados)

El creador de personajes estaba limitado por la generación de imágenes: crear una chica nueva exigía un pack completo desde cero. Se añadió una vía para reutilizar packs existentes, con dos mecanismos complementarios:

1. **Préstamo directo (en el juego parcheado)**: en la sección "Modelo de imagen" del creador hay un desplegable "Usar paquete de otra chica" con las chicas que tienen un paquete cargado (Elena/Mara/Pippa). Al elegir una, el campo `imageModel` se guarda con la personaje (en `inputs`, dentro del almacén `wayward-custom-wives`) y viaja al estado de partida vía el arquetipo generado (`KE`/`Ry`). El constructor de identificadores de talento (`J8` → `nC` → `sC`, único punto de paso tanto para la generación runtime como para la batch) antepone entonces el shortname prestado (`pippa__task-idle__…`) en lugar del propio, de modo que **cada petición de imagen resuelve contra las imágenes ya existentes de esa chica** — sin generar nada nuevo. También es editable en partida desde el panel "· modelo de imagen" del retrato.

2. **Exportación de pack derivado (botón)**: al haber elegido un paquete prestado aparece el botón "Exportar un pack .js propio (reusa las mismas imágenes)". Genera y descarga un `images.js` con las entradas del paquete origen copiadas, con el `talentName` reescrito con el identificador del personaje personalizado delante (`custom_xxxx__task-idle__…`) y el `imagePath` intacto (mismo arte). Este archivo hace a la personaje autocontenida: funciona también en builds sin parchear (el cargador prueba `images.js` en primer lugar) y se puede compartir junto al personaje exportado. Si ya existe un `images.js` en la carpeta, fusionar o renombrar (p. ej. a `images-2026-11-09.js` si no existe).

Verificación: acorn tras cada parcheo; arnés jsdom con pack de prueba servido por la vía legítima (`images-2026-11-09.js`): el desplegable lista a Pippa, el cambio persiste en `inputs.imageModel`, la partida arranca con el arquetipo portando `imageModel`, el export produce el formato correcto (`custom_<id>__<resto>`, imagePath intacto, `characters:[custom_<id>]`, `packId: derived_<id>_<origen>`) y la batería completa (arranque ES, partida, build EN, save EN→ES) se mantiene en 0 errores.

**Vista previa desde el paquete prestado**: en la zona de vista previa del creador, al haber elegido un paquete prestado aparece el botón "Ver imágenes del paquete de <chica> — sin servidor". Carga la imagen principal y una tira de miniaturas (hasta 8 entradas, priorizando retratos) directamente desde las entradas del paquete resueltas con la misma vía que el juego en partida (`jy`/`d_`), sin tocar el servidor de imágenes. Sirve para confirmar que el paquete se carga y resuelve bien antes de empezar la partida; si no hay entradas cargadas avisa con el motivo.

## Resolucion de imagenes sin servidor (fallback de pack prestado)

Sintoma corregido: jugando sin backend de imagenes con un personaje que
presta un pack (p. ej. el de Pippa), la imagen se quedaba estatica en la
primera foto. Causa: la busqueda de imagen (`jy`) solo consultaba la
particion exacta `personaje|tipo|tarea/escena/look`; si la combinacion
exacta de la partida no existia en el pack devolvia null y, sin servidor
que generase la imagen, el panel conservaba la ultima foto.

Correccion: cuando NO hay backend, si la particion exacta esta vacia se
fusionan todas las particiones del mismo personaje del pack y el scorer
existente (`kM`/`yst`, que penaliza tipo -5000, atuendo -800, sala -300)
elige la entrada mas parecida. Con backend activo el comportamiento
original no cambia (el servidor genera lo que falte).

Verificado con e2e en jsdom sin backend: estado inicial `task-idle`
ausente del pack muestra el mejor match (antes: nada); escena de bano
muestra su entrada exacta; 2 imagenes distintas durante la partida, 0
errores. Bateria de regresion completa (flujo ES, flujo EN, save EN en
ES, preview del pack, export de pack derivado): 0 errores.

## Busqueda de imagen independiente del cid (coincidencia exacta para
personajes prestados)

Causa raiz de las imagenes mal relacionadas con personajes custom que
prestan un pack: la clave de imagen que construye el juego antepone el
segmento `cid-<id>` para personajes que no son esposas originales. Los
talentName de los packs no llevan cid, de modo que para estos personajes
NUNCA habia coincidencia exacta (ni por nombre ni por variante) y toda
busqueda caia en el emparejador difuso, que a veces elegia una imagen
vecina (otro atuendo/expresion/variante) en lugar de la correcta. Los
personajes originales no llevan cid y por eso si acertaban casi siempre.

Correccion: el buscador (jy) elimina el segmento cid- de la clave antes de
buscar; el resto del pipeline no cambia y los personajes originales quedan
intactos. Con esto, un personaje que presta un pack se comporta igual que
uno original: coincidencia exacta contra el pack siempre que la imagen
exista en el.

Verificado con los packs reales de Pippa en jsdom sin backend: ocio en el
dormitorio, escena de baño (bath_solo/naked/bathhouse) y vuelta a la sala
resuelven cada una a la entrada EXACTA del pack; 0 errores. Tambien se
revertio el cambio anterior de caja de aspecto en el panel (no era la
causa).

## Entrenador de partida (entrenador.html)

Archivo aparte que se abre en el mismo navegador y carpeta que el juego.
Lee y escribe la partida de `localStorage['tavern-game']` directamente, con
el mismo formato que usa el juego: cabecera `\u0001wz1`, dos caracteres de
tamanio, deflate crudo y empaquetado de 15 bits por caracter (+32), tal y
como hace el par lM/wf del juego.

Funciones: oro (cantidad fija), quitar la deuda, energia/animo/excitacion/
atributos/fatiga al gusto, confianza de la chica, borrar los recuerdos
negativos (momentos con emociones negativas o forzados) y "acepta todo",
que anula las restricciones de todas las categorias (byCategory, marital,
byPatron) poniendo restriction/restrictionClarity a 0 y encouragement/
encouragementClarity a 100, de modo que acepte cualquier cosa aunque tenga
las restricciones altisimas. Incluye copia de seguridad exportar/importar,
reaplicacion automatica cada 3 s tras cada autoguardado del juego (modo
vigilancia) y refresco en vivo. Para ver los cambios en una partida ya
abierta: menu del juego -> Cargar partida.

Correccion importante durante las pruebas: el empaquetador del entrenador
acumulaba caracteres en el bufer y luego los pasaba a
String.fromCharCode(...buf); al recibir CADENAS, fromCharCode las convierte
con Number() y da NaN -> caracter \u0000, corrompiendo el save reescrito. El
juego acumula NUMEROS antes del fromCharCode; el entrenador hace ahora lo
mismo. Ademas: lectura/escritura de streams sin Blob/Response (writer/reader
directos, mas compatible) y compresion de reserva por bloques almacenados si
el navegador no tiene CompressionStream.

Verificado en jsdom: deteccion del save real, aplicacion de los trucos
(oro 999999, deuda 0, stats 100/100/100, confianza 100, 21 restricciones
anuladas, 0 errores), save reescrito validado byte a byte con un decodificador
independiente del formato del juego, y arranque del juego con el save
trucado: entra en partida, muestra Oro 999999 en el HUD y 0 errores.

Actualizacion del entrenador: deteccion y trucos temporales.

Deteccion: ya no busca solo la clave tavern-game; escanea TODAS las claves
del localStorage, decodifica cada una e identifica las que son guardados del
juego. Los muestra en un desplegable (el principal queda preseleccionado) y,
si no encuentra nada, muestra un diagnostico con el origen de la pagina, las
claves visibles y las causas tipicas (el entrenador solo comparte
almacenamiento con el juego si ambos se abren desde el mismo origen: mismo
navegador, mismo perfil, y mismo esquema: doble clic con doble clic, o mismo
servidor/puerto si el juego esta servido).

Trucos temporales con memoria: energia/animo, excitacion, recuerdos,
fastidio/volatilidad, fatiga/stats del jugador y acepta-todo son ahora
TEMPORALES. Al activarlos se guarda una instantanea del estado previo; se
mantienen fijos mientras esten marcados (se reaplican tras cada autoguardado,
asi que no bajan) y al desmarcar la casilla se restauran solos los valores
de antes de activarlos, sin pulsar Aplicar. El oro, la deuda, los atributos
y la confianza son PERMANENTES: se quedan escritos en el save.

Verificado en jsdom: deteccion de 2 guardados con seleccion del principal,
aplicacion de trucos, restauracion exacta al desmarcar (animo 75, excitacion
0 y las 21 restricciones originales vueltas a su sitio, oro intacto),
reactivacion correcta, y el juego carga el save con el oro trucado y 0 errores.

Conexion directa entrenador<->juego (puente postMessage).

Problema: en algunos navegadores/entornos el localStorage de los archivos
locales no se comparte entre paginas, y el entrenador no veia el guardado
aunque estuviera en la misma carpeta.

Solucion: mensajeria directa entre ventanas. index.html lleva ahora un
puente pequeñito (sin tocar nada del juego): un boton flotante "Entrenador"
abajo a la izquierda que abre entrenador.html, y un receptor de mensajes que
responde a peticiones del entrenador (leer guardado / escribir guardado /
ping). El entrenador, al abrirse desde ese boton, se conecta solo; tambien
tiene un boton "Conectar con el juego" que abre (o encuentra) la ventana del
juego. A partir de ahi lee y escribe la partida a traves de la propia
ventana del juego, funcione o no el localStorage compartido. El modo
localStorage sigue disponible como alternativa (escanea todas las claves).

Ademas: las aplicaciones de trucos ahora se ENCOLAN, para que marcar o
desmarcar varias casillas seguidas no provoque carreras entre escrituras.

Conexion paciente: "Conectar" reintenta el ping mientras el juego carga y,
si la ventana abierta no responde, prueba otros nombres tipicos del archivo
(index.html, wayward-2026-11-09.html, wayward.html, juego.html). Si no hay
ventana de juego abierta no pierde tiempo intentando hablar con ella.

Verificado en jsdom: el puente del juego responde ping/lectura/escritura y
ignora mensajes ajenos (0 errores); el entrenador conecta con un juego
simulado en otro origen y SIN ningun save en su localStorage, aplica los
trucos a traves del puente (oro 999999, deuda 0, stats 100, restricciones
anuladas), restaura los temporales al desmarcar; una primera candidata
MUERTA (index.html sin puente) se descarta y conecta con la siguiente
(wayward-2026-11-09.html); y la bateria completa (juego, packs reales,
creador, export) sigue en verde.

Correccion critica (Ajustes con partida en curso): el desplegable "Usar
paquete de otra chica" del editor "modelo de imagen" usaba impO, un estado
que solo existia en el componente del creador de personajes. Al abrir
Ajustes con una partida iniciada, React lanzaba "impO is not defined",
desmontaba toda la app y quedaba una pantalla negra con solo el boton del
entrenador. Ahora ese editor tiene su propio estado (impV) alimentado por
el mismo helper imp(). Reproducido y verificado en jsdom: sin el arreglo el
arbol de React muere (raiz sin hijos); con el arreglo el panel completo
renderiza con 0 errores. Bateria completa en verde.

## Aplicacion EN VIVO sin recargas (patch13)

Queja del usuario: el modo anterior "recargar al aplicar" recargaba la pagina
cada pocos segundos (parpadeo constante) y destruia el progreso en el juego
(las acciones previas ya no se podian deshacer). Solucion definitiva: el
puente del juego ahora EXPONE el store zustand del juego (window.__wwGame, el
mismo mecanismo que usa el propio juego al cargar una partida) y acepta tres
acciones nuevas: pinglive, readlive y livepatch. El entrenador, al aplicar:
lee el estado FRESCO del juego en marcha (readlive), aplica los trucos sobre
el, y se lo devuelve con livepatch, que hace setState sobre el store: React
re-renderiza al instante y el juego persiste solo, SIN recargar nunca la
pagina. Los temporales tambien funcionan en vivo: al desmarcar se restaura la
instantanea previa sobre el store, tambien sin recargar. Si el juego no
expusiera el store (version antigua del archivo), el entrenador avisa y cae
al camino de escritura en disco de siempre.

Nueva capa patch13 (index.html): window.__wwGame=ae antes de la suscripcion
del store + acciones pinglive/readlive/livepatch en el puente.

Otras mejoras del entrenador en esta ronda, a peticion del usuario:
- TODAS las casillas de trucos van APAGADAS por defecto (habra partidas en
  las que no se quieren activas al abrir).
- Nueva opcion permanente "Confianza = N" (0-100, por defecto 100) sobre
  relationship.trust de cada chica.
- Nuevas opciones TEMPORALES de permisos granulares: "Solo restricciones a 0"
  (anula las restricciones de latitud sin tocar el animo) y "Solo animo
  favorable" (pone el animo a 100 en todas las categorias sin tocar las
  restricciones). Ambas con instantanea/restauracion como el resto de
  temporales, y se aplican sobre byCategory, marital y byPatron.

Verificado en jsdom: save sintetico de ~978 KB con entradas de latitud
sinteticas (oro 999999, confianza 80, restriccion 0, animo 100; al desmarcar
los temporales todo vuelve al valor original sin recargas y el oro permanece);
puente con modo en vivo (oro/stats/restricciones aplicados por livepatch y
restaurados al desmarcar); fallback de conexion con juego sin store; juego
real cargando el save trucado con el oro visible en la interfaz (0 errores);
y la bateria completa del juego/packs/creador en verde.

## Sin saciedad + inspector traducido

El usuario informo de acciones rechazadas pese a tener «acepta sin titubear»
activo: el inspector de aceptacion mostraba el modificador «sated» restando
casi 100 puntos (la chica seguia «saciada» de la ultima vez, con su
corrida/cansancio/dolor almacenados en el save). Nuevo truco TEMPORAL
«Sin saciedad» en el entrenador: borra de cada chica lastOrgasmSlot,
lastSexStageSlot/Load, sexLoadToday, sexStagesToday y soreness (los campos
que alimentan la saciedad y el dolor), con instantanea y restauracion exacta
al desmarcar, tambien en vivo. Ademas quedaban etiquetas del inspector de
aceptacion (panel de desarrollador) sin traducir: mood, arousal, cycle,
spent, restless, depletion, annoyance, affinity, aversion, intoxication,
sated, identity strain, making amends, dare base, pushed away (backfire) y
pressureLevel/latent; las 16 traducidas con reemplazos dirigidos de
ocurrencia unica, sin tocar valores de estado.

Verificado en jsdom: save sintetico de ~980 KB con saciedad pregenerada
(lastOrgasmSlot 4, soreness {breasts:35,legs:20}): al aplicar queda nula y al
desmarcar se restaura campo a campo; bateria completa (puente en vivo,
fallback, juego real con save trucado, Ajustes, arranque y migracion
EN->ES) en verde con 0 errores.

## Modificador manual (seccion 4 del entrenador)

Nuevo apartado que permite editar A MANO todos los campos guardados de cada
chica, como pedia el usuario: stats (energia/animo/excitacion), atributos
(fuerza, destreza, vigor, ingenio, entereza, encanto, honestidad, libido,
lealtad, prudencia, apertura, temple), habilidades, afinidades, inclinacion
(leanMix), relacion (confianza y animo con patronos), concepto propio,
embriaguez, ritmo de cambio de apertura/temple, texto (nombre, atuendo,
inclinacion, tarea) y cualquier campo que aparezca con el progreso
(doloridad por zona del cuerpo, orgasmos hoy, ultima corrida, carga sexual,
calentamiento del tabu...). Los «impulsos» del juego (anhelo, deseo, social,
seguridad, orgullo, finanzas, aprobacion) son valores CALCULADOS y no se
editan: se recalculan solos a partir de estos campos.

Funcionamiento: elegir chica, «Cargar campos» (lee el estado FRESCO: en vivo
por el puente o del disco), cambiar valores y «APLICAR CAMBIOS» — escribe en
vivo (livepatch, sin recargar) o en el guardado, igual que los trucos. Para
listas y campos raros hay un editor JSON avanzado que reemplaza el objeto
completo de la chica. La latitud (restricciones) queda fuera del formulario
porque ya tiene sus propias opciones de trucos.

Verificado en jsdom (save de ~980 KB, 12 chicas): cargar campos, cambiar un
atributo por formulario y aplicarlo en vivo (77, con los demas atributos
intactos), renombrar por texto, y reemplazar latentTraits por el editor
JSON; bateria completa en verde con 0 errores.

## Interfaz renovada del entrenador

Rediseño completo de entrenador.html a peticion del usuario: menos posiciones
brutas y mas apartados explicados, usando como fuente las descripciones de la
enciclopedia del propio juego. Estructura en 5 PASOS numerados (Conectar,
Trucos, Aplicar, Modificador manual, Copia de seguridad), cada uno con su
descripcion. Los trucos van en bloques plegables (Dinero / Cuerpo y animo /
Relacion y sentimientos / Permisos) y cada casilla tiene nombre claro, badge
temporal/permanente y una explicacion de que toca dentro del juego. El
modificador manual ahora renderiza grupos con descripcion de la enciclopedia
(stats, atributos, afinidades −2…+2, dolor muscular por zonas, embriaguez,
ritmo de cambio...) y cada campo es una tarjeta con etiqueta, ayuda breve
(sacada de la enciclopedia: que significa ese numero y que efecto tiene) y
rangos sugeridos (min/max en el input). Mismos IDs y comportamiento: la
bateria completa de tests sigue en verde con 0 errores.

## El resto de la pantalla de estadisticas (margen, deriva, bolsa...)

Rastreado en el codigo del juego de donde sale cada linea de las pantallas de
estadisticas, para separar guardado (editable) de calculado:

- Su bolsa (purse): GUARDADO por chica; ahora etiquetado y explicable en el
  modificador (se llena con sus propinas).
- Acostumbrada (conditioning): GUARDADO por parte del cuerpo; nuevo grupo
  «Acostumbrada (cuerpo)» con rango 0-100: cuanto mas, menos dolor y mas
  aguante en esa parte.
- Lo que elegiste al crearla (picks): GUARDADO; ya no se omite, aparece como
  grupo editable.
- Tu (protagonista): nuevo objetivo en el desplegable del modificador; edita
  tus stats, fatiga, historial de tono y demas campos del jugador.
- Registros de patronos (patronRecords): nuevo objetivo (via JSON avanzado);
  es de donde sale la Deriva.

CALCULADOS, no editables directamente (se mueven editando sus fuentes):
- Margen = lectura agregada de la latitud (restricciones/animo por acto):
  se controla con las opciones de permisos del entrenador.
- Deriva = patronRecords + confianza + deseo - rencor.
- Atraccion = encanto + atuendo + fama (getAllure).
- Sufriendo y Ya ha tenido bastante = saciedad/dolor calculados (pd):
  se controlan con Sin saciedad, lastOrgasmSlot, soreness, etc.
- Impulsos (anhelo, deseo, social, seguridad, orgullo, finanzas, aprobacion)
  = calculados desde el estado general.
- Tu tono reciente = historial de tonos del jugador (playerToneHistory,
  editable desde el objetivo protagonista).

Verificado en jsdom: editar la fatiga del protagonista via formulario,
visibilidad de purse/conditioning en la ficha de la chica, y la bateria
completa en verde con 0 errores.

## Reputacion de la taberna en el modificador

Nuevo objetivo no-persona en el desplegable del modificador manual:
«🏠 Reputacion de la taberna» (__tavern). Muestra y permite editar el
panel de Reputacion del juego (Escandalo / Servicio / Fama) en vivo o
sobre el save, igual que las chicas o el protagonista.

Ejes editables con rango 0-100:
- Servicio: calidad del servicio de la casa (etiquetas Pobre/Adecuado/...).
- Fama: que tan conocida esta la taberna (Local/Conocida/Famosa).
- Escandalo: cuantas habladurias negativas corren sobre el lugar.

Multiplicadores internos (con descripcion en la ficha):
- Notoriedad (notoriety): multiplicador interno del escandalo.
- Renombre (renown): multiplicador interno de la fama.

El array heard[] de rumores queda disponible via el editor JSON
avanzado del objetivo. La raiz se crea automaticamente si el save
aun no tiene tavernReputation. Nota: estos tres ejes decaen
naturalmente con el paso de los dias durante el juego (decaimiento
multiplicativo visto en el codigo); fijarlos aqui los reinserta pero
el juego seguira descontandolos cada dia.

Verificado en jsdom: escandalo=66 via formulario con fama intacta,
mismo flujo en vivo y en save; bateria completa en verde con 0 errores.
