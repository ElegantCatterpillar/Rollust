# Registro de cambios

Aquí están los cambios importantes de Rollust.
El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones siguen [Versionado Semántico](https://semver.org/lang/es/).

Escribe cada entrada como algo que el usuario nota, en una oración corta. Cada versión tiene la misma sección en `CHANGELOG.md` (inglés), con los títulos Agregado, Cambiado y Corregido.

## [Sin publicar]

## [1.3.4] - 2026-12-17

### Corregido

- Una carpeta que marcas fuera del rango de fechas sigue marcada cuando Rollust termina de leerla.

## [1.3.3] - 2026-12-12

### Cambiado

- Rollust usa mucho menos tu PC mientras espera o está en segundo plano, y sus animaciones se pausan cuando no estás viendo la ventana.
- Las copias que saltan muchas fotos que ya están en tu PC, y el inicio de una copia, ya no hacen que la ventana se trabe.

### Corregido

- Si Rollust se cierra a mitad de una copia, recuerda las fotos que ya copió en lugar de olvidarlas.

## [1.3.2] - 2026-12-12

### Cambiado

- Si actualizas desde una versión anterior, la tarjeta de actualización en Ajustes muestra los cambios de todas las versiones que te faltan, de la más nueva a la más antigua, en lugar de solo la última.

## [1.3.1] - 2026-12-11

### Cambiado

- Explorar ahora empieza con tu mes más antiguo seleccionado, y lee y copia de las fotos más antiguas a las más nuevas, para respaldar primero las que más extrañarías.

## [1.3.0] - 2026-12-10

### Cambiado

- Explorar lista primero las carpetas del iPhone y solo lee las que eliges, así abre en segundos en lugar de leer todo el iPhone.
- Una carpeta sin leer muestra cuántos archivos tiene y un tamaño estimado («~»); el real aparece al leerla.
- Origen estima lo nuevo con las carpetas desde tu última copia: «~1,240 archivos · ~114 GB en carpetas desde tu última copia».

### Corregido

- Volver a Explorar durante una copia o un borrado ya no la cancela por leer el iPhone al mismo tiempo.

## [1.2.4] - 2026-12-10

### Corregido

- El instalador y el desinstalador muestran el icono de Rollust en lugar del genérico.
- "Ver actualización", en el aviso de versión nueva, abre Ajustes → Actualizaciones, donde se descarga, en lugar de solo decir adónde ir.

## [1.2.3] - 2026-12-09

### Corregido

- Las novedades de una actualización y el enlace "Ver todos los cambios" aparecen en el idioma de la app.

## [1.2.2] - 2026-12-09

### Corregido

- Al abrir Rollust siempre se busca una versión nueva, aunque ya se haya buscado antes ese día.

## [1.2.1] - 2026-12-09

### Corregido

- Cuando el iPhone no muestra nada de los últimos 30 días, un aviso dice que pueden faltar fotos recientes y que reiniciar el iPhone las trae de vuelta.

## [1.2.0] - 2026-12-09

### Agregado

- Borrar del iPhone te deja elegir un rango de fechas con la misma barra que Explorar (Todo, Más de un año, Últimos 12 meses, Este año, o tus propios meses o días). Solo se borran los archivos tomados en ese rango; el resto se queda en el iPhone.
- Cuando fotos o videos editados se quedan en el iPhone, el paso de borrado lo dice en un aviso que no se puede pasar por alto, con cuántos son y que los borras tú en la app Fotos. "¿Por qué?" abre la explicación en Ayuda.

### Cambiado

- En el Historial de copias, los archivos que salieron del iPhone se muestran como un resumen (cuántos están en la PC y cuántos no), y la lista se abre cuando la pides. El título y ese resumen se quedan fijos; solo se desplaza la actividad.
- Debajo del rango de fechas, el paso de borrado muestra solo los motivos por los que se quedan archivos que aplican, en vez de todos los motivos con un cero.

## [1.1.0] - 2026-12-08

### Agregado

- Después de borrar del iPhone, el resultado muestra lo que se quedó en él, carpeta por carpeta, con la fecha en que se tomó cada archivo, por qué se quedó y qué hacer: borrarlo tú en Fotos (y abrir la copia de la PC para ver cuál es) o hacer otra copia primero.
- Ayuda tiene una sección nueva, "Problemas comunes": qué hacer cuando una foto editada sigue en la lista o una foto o video editado se queda en el iPhone, por qué Rollust cuenta más archivos que Fotos, qué vuelve después de reconectar y por qué se detiene cuando se bloquea la pantalla. El final de un borrado enlaza a ella.
- Cuando una copia termina, falla, espera al iPhone o se queda sin espacio en disco, cuando se borran archivos del iPhone y cuando hay una actualización, Avisos lo dice con una notificación y un sonido de Windows, aunque la copia de ese iPhone corra en segundo plano.
- Avisos advierte cuando Explorar no puede leer un iPhone, y cuando un iPhone muestra mucho menos que el espacio que usa y su foto más nueva tiene meses, para que una copia no se pierda en silencio las fotos más nuevas. Las dos advertencias se van cuando la lectura funciona y muestra todo.

### Cambiado

- Los videos editados, igual que las fotos editadas sin archivo de edición, se quedan en el iPhone después de un borrado, y el resumen del borrado dice que los borres en Fotos: borrarlos desde la PC solo quita la edición.
- Rollust siempre abre en Origen. Preparar ya no es un paso: el botón nuevo Guía, entre Avisos y Ayuda, la abre como ventana, y se abre sola la primera vez.
- Cada iPhone tiene su propia pestaña, paso y progreso. Atrás y los puntos de los pasos se quedan en ese iPhone, y un paso que todavía no tiene nada que mostrar está bloqueado en vez de abrirse vacío.
- Mientras un iPhone copia o borra, sus pantallas Explorar y Destino son solo de lectura. Después de una copia puedes preparar otra; el último resultado sigue abierto hasta que empieza la copia nueva.
- La guía ya no se bloquea cuando falta el controlador de Apple: lo dice y te deja seguir.
- Ajustes → Apariencia, Datos y privacidad, Licencia y Desinstalar caben sin desplazarse. En Apariencia el color de acento personalizado se abre en una ventana pequeña debajo de su muestra y la vista previa ocupa una línea; Datos y Licencia muestran sus elementos en dos columnas.
- Volver a copiar es mucho más rápido: las copias que Rollust ya revisó y que no cambiaron en la PC no se vuelven a leer. Borrar del iPhone sigue revisando cada archivo otra vez antes.
- Volver a leer la lista de archivos del iPhone es más rápido: Rollust los pide en grupos en vez de uno por uno. La primera lectura después de conectarlo tarda lo mismo que antes.
- Cuando el iPhone se desconecta o se bloquea, su pestaña dice "Desconectado" y Explorar y Destino lo esperan en vez de fallar al empezar la copia. Se desbloquean solos cuando vuelve, y tu selección se conserva.
- La pantalla Resultado tiene dos botones en vez de "Nueva copia": "Copiar otro iPhone" va a Origen, y "Copiar este iPhone otra vez" va a sus archivos y espera mientras ese iPhone no esté conectado.
- El registro ya no se llena mientras la pantalla Origen espera: la lista de dispositivos se escribe solo cuando cambia, y se revisa con menos frecuencia cuando el iPhone está listo.
- En Origen, el estado de un iPhone ("Listo", "Bloqueado", copiando) se muestra como una etiqueta, y "Historial de copias" está debajo, con el mismo ancho.

### Corregido

- Los archivos que borras del iPhone ya no vuelven a aparecer en Explorar hasta que lo desconectas. El iPhone los sigue listando hasta entonces; si uno no se borró de verdad, vuelve a aparecer después de reconectar.
- Cuando el iPhone deja de responder durante un borrado, el borrado se detiene de inmediato en vez de fallar archivo por archivo. Una ventana te dice dónde se detuvo, cuántos archivos quedan en el iPhone y cómo recuperarlo (desbloquearlo, volver a conectarlo o reiniciarlo), y Borrar otra vez revisa lo que queda.
- Esa ventana también aparece cuando el iPhone deja de dejar que Rollust lea sus archivos, o dice que un archivo se borró mientras sigue ahí. Antes, el borrado seguía con los siguientes archivos y luego se detenía con un error simple.
- Origen distingue un iPhone que dejó de responder ("No responde", con un aviso rojo para volver a conectarlo o reiniciarlo) de uno que solo está bloqueado. Antes, los dos decían "Bloqueado".
- Origen ya no se desplaza a 1024x700 mientras espera un iPhone y muestra la sugerencia del cable.
- Borrar una foto editada ahora sí la quita. Antes, Rollust decía que sus archivos se habían borrado, pero el iPhone los traía de vuelta. Ahora la foto se borra a través de su archivo de edición (IMG_O####.AAE), así que el original, la copia editada y las ediciones se van juntos. La lista del iPhone quita la foto solo después de reconectarlo, y el final del borrado lo dice. Una foto editada sin ese archivo no se puede borrar desde la PC: se queda completa, y Rollust te dice que la borres en Fotos. Si algún archivo de una foto no se puede borrar, la foto entera se queda.
- Con el "Tamaño del texto" de Windows por encima de 100%, la ventana crece en la misma proporción, así que las pantallas conservan su diseño en vez de desplazarse. Nunca crece más que la pantalla y nunca achica una ventana que agrandaste.
- Un rango de fechas que elegiste en Explorar se conserva cuando el iPhone muestra más carpetas después de reconectar: las carpetas fuera del rango ya no se seleccionan.
- Las fotos ProRAW (.DNG) y los archivos TIFF se reconocen y se revisan en vez de mostrar "Formato no reconocido"; una copia cortada falla la verificación.
- Las imágenes WebP y JPEG XL y las fotos RAW de cámara (CR2, NEF, ARW, PEF, SRW, ORF, RW2, RAF) también se reconocen y se revisan, en vez de mostrar "Formato no reconocido".
- Durante una actualización automática, la ventana del instalador muestra completa su página de instalación. Antes pintaba solo una esquina y dejaba el resto gris.

## [1.0.0] - 2026-12-01

### Cambiado

- Rollust ahora es freeware bajo la Licencia Freeware de Rollust: sigue siendo gratis para uso personal y comercial, pero su código fuente ya no se publica. Ajustes → Licencia lista las licencias de terceros incluidas.
- Borrar del iPhone es su propio paso en el asistente, después de Copiar. Siempre se muestra, en gris cuando el trabajo no borra.
- Antes de borrar, Rollust siempre vuelve a leer del iPhone los archivos que ya estaban en la PC y compara su SHA-256 con la copia. Un archivo que no coincide se queda en el iPhone.
- La barra de título de Windows sigue el tema de la app: clara u oscura en todos lados, y en Windows 11 con los mismos colores que la app.
- La ventana no se puede hacer más chica que el tamaño con el que abre (1100×720), salvo que la pantalla sea más chica.
- Todas las pantallas y los diálogos de Ajustes, Ayuda y reporte usan el espacio extra cuando la ventana está maximizada.

### Agregado

- Copia varios iPhone a la vez, por ejemplo en dos puertos USB. Cada iPhone tiene su propia carpeta dentro del destino y su propia tarjeta sobre la copia, donde pausas, cancelas, reintentas o ves el resultado de ese iPhone. La bandeja lista cada iPhone y puede pausarlos o reanudarlos todos, y la siguiente copia de un iPhone vuelve a la carpeta que usó antes.
- Explorar muestra cuántos archivos copiados se borraron del iPhone desde entonces, y "Ver historial" los lista indicando si la copia de la PC sigue ahí, además de la actividad reciente de cada iPhone. Limpiar solo los olvida en Rollust; nunca toca el iPhone ni la PC.
- Rollust recuerda cada iPhone y qué se copió de él y a dónde, en un archivo cifrado con Windows para que solo Rollust en tu cuenta pueda leerlo. Explorar marca en verde los archivos copiados que siguen en la PC, y en amarillo los copiados que ya no están en esa ruta ("Ya no está"), con la fecha y la carpeta; nunca busca en otras carpetas. Ajustes → Datos puede olvidarlo.
- Desinstalar ahora respeta las dos casillas de Ajustes → Desinstalar: borra tus ajustes, o la caché de lectura, el historial del iPhone y los registros, solo si las marcaste. Tus fotos copiadas y sus reportes nunca se tocan.
- Mientras borra, la pantalla Borrar muestra dos barras (reverificados y borrados), el archivo en curso, cuántos se borraron, se quedan o fallaron, y un registro en vivo. Al terminar dice cuánto espacio se liberó y lista los archivos que se quedaron en el iPhone con el motivo.
- El archivo de edición de una foto (.AAE) va en la fila de su foto en Explorar y la sigue: se copia con ella y se queda en el iPhone mientras su foto se queda.
- Origen lista los iPhone que Rollust ya conoce y cuenta en segundo plano lo nuevo en cada uno.
- La pestaña de cada iPhone en la barra de título se cierra con su X.
- El historial del dispositivo marca las copias canceladas.
- Explorar muestra una barra de progreso y un porcentaje mientras revisa cambios en el iPhone. Cada carpeta pesa según su cantidad de archivos.
- Un instalador propio con las páginas de Rollust. El instalador y el desinstalador hablan español cuando Windows está en español.

### Corregido

- Explorar vuelve a leer el iPhone después de un borrado, así que lista solo lo que queda.
- Un iPhone que se vuelve a preparar después de su copia muestra una pestaña en vez de dos.
- Abrir la copia de otro iPhone desde la barra de título ya no oculta la pestaña del iPhone que estabas preparando, y su actualización de Explorar sigue corriendo.
- Después de "Nueva copia", las pantallas Copiar / Borrar y Resultado de la última copia siguen abiertas hasta que empieza la copia nueva, así que todavía puedes volver y borrar del iPhone lo que se verificó. Ya no se abren vacías.
- Volver a Explorar (por ejemplo desde Destino) muestra de inmediato las marcas verdes de "ya está en la PC" en vez de poner todo azul hasta que termine la revisión del iPhone.
- Los pasos Copiar y Resultado siguen bloqueados para un iPhone en preparación que todavía no tiene copia.
- Después de cancelar, Rollust deja de verificar los archivos que ya estaban en el destino.
- Preparar encuentra el iPhone en su resumen sin presionar Revisar otra vez.
- Las pantallas Copiar, Borrar y Resultado ya no se desplazan como una página completa; en su lugar se desplazan las listas que tienen dentro.

## [0.2.0] - 2026-11-24

### Agregado

- Rollust busca versiones nuevas al abrir y una vez al día (puedes apagarlo en Ajustes → Actualizaciones). Solo te avisa; descarga e instala una actualización firmada cuando haces clic en "Descargar e instalar", y nunca durante una copia.
- La pantalla Origen sigue buscando mientras hay iPhone listados, así que puedes conectar otro. Mientras espera habla de tu iPhone y solo menciona que puedes conectar más de uno.
- Cerrar la ventana manda Rollust a la bandeja, y la lectura y la copia siguen. El ícono de la bandeja y el botón de la barra de tareas muestran cómo va la copia, y elegir Salir durante una copia pregunta antes.
- "Borrar del iPhone…" en la pantalla Resultado muestra lo que borraría (solo archivos copiados y verificados), te pide marcar una casilla y escribir una palabra, y revisa otra vez cada archivo en la PC antes de borrarlo. Funcionó en un iPhone real; sigue apagado en las compilaciones hasta que decidas encenderlo.
- "Reportar un problema" en la pantalla Resultado abre un issue de GitHub ya lleno con lo que pasó, la copia y el registro, sin tu usuario de Windows, carpetas, nombre del iPhone ni números de serie.
- Si el iPhone deja de responder a mitad de una copia (desconectado o bloqueado), la copia lo espera, se reconecta sola y sigue desde el mismo archivo.
- Copia fotos y videos de un iPhone conectado por USB a una carpeta en la PC.
- La pantalla Origen muestra el modelo del iPhone (por ejemplo "iPhone 15 Pro Max") y el nombre que le diste.
- Rollust inicia solo el servicio de dispositivos de Apple cuando está apagado; si no puede, Origen y Preparar explican por qué falta el modelo, abren Apple Devices o reportan el problema en GitHub.
- Los pasos de la barra de título vuelven a cualquier paso al que ya llegaste y usan los colores de la guía: verde hecho, azul actual, ámbar con algo saltado, gris no alcanzado.
- La pantalla Explorar lista las carpetas y los archivos del iPhone para que elijas exactamente qué copiar, con búsqueda y un total de archivos y tamaño que se actualiza.
- La pantalla Explorar tiene un rango de fechas: opciones predefinidas (Todo, Más de un año, Últimos 12 meses, Este año) con descripciones que explican cada una y adelantan sus fechas, archivos y tamaño; fechas Desde/Hasta y un control deslizante sobre un histograma por mes (pasa el cursor por un mes para ver sus archivos y tamaño) marcan los archivos a copiar, mostrando lo que queda fuera y los archivos sin fecha.
- El rango de fechas se mueve por meses completos de forma predeterminada (selectores de mes, flechas: 1 mes, Mayús+flechas: 1 año); el interruptor "Elegir días" activa la precisión por día, y la elección se recuerda.
- La pantalla Destino elige la carpeta (con una carpeta raíz opcional, "Rollust" de forma predeterminada), revisa el espacio libre y recuerda las opciones de copia: modo, revisión de integridad encendida o apagada, saltar existentes, revisión profunda, hilos de verificación, sonidos y reconexión automática.
- La pantalla Destino cabe en la ventana sin desplazarse; saltar existentes, revisión profunda e hilos de verificación viven en una ventana de "Opciones avanzadas" que advierte antes de cambiarlos y solo los aplica cuando confirmas.
- El idioma y el tema se eligen con interruptores compactos ES/EN y Sistema/Claro/Oscuro en la barra de título.
- La pantalla Copiar muestra el progreso real (archivos y tamaño copiados, velocidad, tiempo restante, archivos verificados, el archivo actual y los últimos revisados), pausa y reanuda entre archivos, cancela, y avisa con sonido y notificación cuando el iPhone se desconecta o se bloquea, el disco se llena o la copia termina.
- Verifica cada archivo copiado (tamaño, hash y decodificación) en paralelo mientras la copia sigue.
- Reporte por carpeta que dice qué carpetas del iPhone se pueden borrar sin riesgo.
- Pantalla Origen: elige el iPhone conectado (muestra la versión de iOS y el espacio usado, avisa cuando está bloqueado); las otras unidades conectadas aparecen solo como una línea pequeña, no como filas. Mientras no encuentra un iPhone espera, lo detecta solo y lista los pasos, incluido instalar Apple Devices para el controlador USB.
- Salta los archivos que ya se copiaron, así que una copia interrumpida sigue donde se detuvo.
- Registros en `%LOCALAPPDATA%\Rollust\logs` (últimos 7 días) para ayudar a reportar problemas.
- App de escritorio con temas claro y oscuro, en inglés y español.
- Guía paso a paso "Preparar iPhone": un ajuste por vista con una ilustración de la pantalla del iPhone, saltar o volver en cualquier paso, un resumen al final y una revisión de foto nueva. Recuerda dónde la dejaste.
- La guía "Preparar iPhone" empieza con un paso que se hace en la PC: revisa por separado la app Apple Devices y el controlador USB de Apple, abre la app si está instalada (o Microsoft Store si no) y sigue revisando hasta que aparece el controlador. Mientras falta el controlador, el paso no se puede saltar.
- El resumen de la guía cabe en la ventana sin desplazarse: la revisión de foto y el recordatorio de ajustes están junto a la lista.
- La barra de progreso de la guía se puede pulsar: salta directo a cualquier paso que ya pasaste o respondiste, también desde el resumen final.
- La barra de progreso de la guía crece cuando pasas el cursor y muestra el nombre del paso al que te lleva. Solo abre pasos a los que ya llegaste, y sus colores dicen cómo fue cada uno: gris todavía no, azul actual, verde hecho, ámbar saltado.
- El resumen de la guía ya no corta su lista en ventanas pequeñas; en su lugar se desplaza la página.
- Revisa una foto de muestra y te dice si el iPhone manda archivos HEIC originales o convertidos, que son más lentos.
- Reconexión automática opcional: después de un aviso de administrador de Windows, la app puede reiniciar sola una conexión USB del iPhone que se colgó.
- El instalador instala para todos los usuarios, y desinstalar también quita el permiso de reconexión automática.
- La pantalla Explorar abre de inmediato con la última lectura del iPhone y revisa cambios en segundo plano, carpeta por carpeta, marcando los archivos nuevos; puedes elegir archivos y seguir antes de que termine. Si el iPhone no se puede abrir cuando empieza la copia, "El iPhone se desconectó" ofrece Reintentar y conserva tu selección.
- La pantalla Resultado lista cada carpeta copiada con sus archivos, tamaño y cuentas de OK / aviso / fallo, y solo la marca "Se puede borrar" cuando cada archivo de esa carpeta se copió y se verificó. Filtra las carpetas con fallos, reintenta solo los archivos que fallaron, abre el reporte o la carpeta de destino, y recibe un recordatorio para volver a poner los ajustes del iPhone.
- La pantalla Resultado pone "Abrir reporte" y "Abrir carpeta de destino" junto al título, y el recordatorio va antes de la lista de carpetas. "Bloqueo automático" y "Accesorios USB" en el recordatorio abren una ventana que muestra cómo volver a poner cada uno. Una lista larga de carpetas ahora se desplaza dentro de su tabla, así que los botones siguen a la vista.
- Rollust ahora tiene licencia: gratis para uso personal y comercial, los cambios van solo al repositorio original, las copias no se pueden compartir, y todo lo que muestre Rollust debe nombrar su repositorio.
- RustSave ahora se llama Rollust. Tus ajustes, lecturas guardadas, registros, tema e idioma pasan al nombre nuevo en el primer inicio (cierra RustSave antes). La reconexión automática se tiene que volver a encender una vez, y desinstalar también quita el permiso anterior.
- Un botón "Probar" junto a "Sonidos y notificaciones" reproduce el sonido de alerta, muestra una notificación de Windows, hace parpadear la barra de tareas y dice qué no funcionó.

### Corregido

- Mientras se copia un video grande, la pantalla de copia sigue contando sus bytes, la velocidad y el tiempo restante en vez de parecer trabada hasta que termina el archivo.
- "Abrir en GitHub" copia un reporte largo antes de abrir el navegador, así que de verdad está en el portapapeles para pegarlo; si la copia falla, el diálogo lo dice.
- Cuando revisar cambios en el iPhone tarda (muchas veces justo después de reconectarlo), la pantalla Explorar dice que el iPhone está respondiendo lento.
- Las cuentas de uno se leen bien ("1 archivo", "Se borró 1 archivo", "1 file") en vez de en plural, y el resumen de Resultado dice "0 fallos" / "1 aviso" en vez de "0 fallo" / "1 avisos".
- Una copia detenida por un iPhone perdido ahora ofrece "Ver resultado" junto a "Reintentar", así que su resultado parcial y el reporte quedan a mano.
- El aviso de reconexión ahora también pide desbloquear el iPhone, porque Windows no lo ve mientras está bloqueado.
- Una ventana recargada ya no pierde una copia en curso: la pantalla de copia vuelve con su progreso (y su resultado cuando termina), y una alerta que ya sonó no vuelve a sonar.
- La pantalla Copiar muestra el tamaño total y el tiempo restante en vez de "NaN".
- Desconectar el iPhone durante una copia ahora la detiene con una alerta de conexión perdida, en vez de marcar como fallidos todos los archivos restantes.
- El resumen de la guía muestra tu iPhone conectado con los mismos datos que la pantalla Origen, en vez de una revisión de foto de muestra que muchas veces no podía terminar.
- En el tema claro, el texto sobre botones y etiquetas azules, verdes y ámbar es blanco, así que se lee bien.
- Las fotos RAW de Canon (.CR3) copiadas del iPhone ya no muestran una advertencia de que su extensión no coincide con su contenido.
