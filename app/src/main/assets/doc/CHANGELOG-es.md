******

### Historial de versiones

******

# v1.2.2

###### 2026/12/04

* `Corrección` Cuando la apariencia del plugin no coincidía con la del sistema (por ejemplo, un sistema claro con el plugin siguiendo un AutoJs6 oscuro), un arranque en frío mostraba primero el modo y el idioma del sistema y luego saltaba a los del plugin. Ahora el plugin recuerda el último idioma, modo y color de tema de AutoJs6, así que la primera pantalla de un arranque en frío ya los usa; en Android 12 y posteriores además comunica su apariencia al sistema, así que desde el segundo inicio después de instalarlo la pantalla de inicio también la usa desde el principio (en Android 11 y anteriores la pantalla de inicio sigue al sistema)
* `Mejora` Se reemplazaron los enlaces a autojs6.com por sus direcciones en GitHub (el dominio caduca en marzo de 2027)

# v1.2.1

###### 2026/11/20

* `Corrección` Cuadro de edición del editor de comandos que quedaba oculto y botones recortados al abrir el teclado en pantallas bajas; la ventana del editor ahora se ajusta a su contenido y queda entre la barra de estado y el teclado
* `Corrección` Sesiones de terminal cerradas poco después de crearse en un dispositivo ocupado que a veces mantenían abiertos dos descriptores de archivo hasta la recolección de basura
* `Dependencia` Se actualiza el parche de jackpal emulatorview 1.0.42-p8.1 -> 1.0.42-p8.2: si una sesión se cierra antes de que arranque su hilo de escritura, este libera de inmediato los descriptores eventfd y epoll de su cola de mensajes; solo cambia `TermSession`, las demás clases son idénticas byte a byte y `locks/vendored-aars.lock` se actualiza

# v1.2.0

###### 2026/11/20

* `Función` Editor de comandos: los pegados largos o multilínea abren un editor con ajuste de línea; permite pegar en el terminal actual o ejecutar en una nueva sesión del directorio actual, mostrando el comando completo, el código de salida y una vista con copia
* `Corrección` Pérdida del último byte UTF-8 de emoji y otros caracteres suplementarios al escribir con el teclado, y corrupción de caracteres posteriores como el chino
* `Corrección` Pegados grandes que bloqueaban la interfaz y el eco; entrada ordenada en segundo plano, pegado sin Ctrl / Alt fijados y aviso de rechazo sin truncar la entrada cuando la cola está llena
* `Corrección` Truncamiento de caracteres no ASCII en argumentos, nombres de directorios y variables de entorno al iniciar sesiones
* `Mejora` La página Historial de versiones se expande y contrae por versión: una versión contraída muestra su fecha y el número de entradas por categoría, una expandida nombra cada categoría una sola vez; todas las versiones se pueden expandir o contraer a la vez, la más reciente se abre expandida y el subtítulo muestra el nombre del plugin
* `Mejora` Se reescribieron las instrucciones del Centro de plugins en cinco partes: primeros pasos, funciones principales, uso en scripts, requisitos y preguntas frecuentes
* `Mejora` El menú de la esquina superior derecha de la página de ajustes añade "Abrir la configuración general", que abre la página de configuración general de este plugin en AutoJs6 (requiere AutoJs6 6.8.1 o posterior; las versiones anteriores no muestran este elemento del menú)
* `Dependencia` Agregar Jetpack Compose BOM versión 2026.09.00 y androidx.activity:activity-compose versión 1.12.2 (página Historial de versiones)

# v1.1.1

###### 2026/11/07

* `Mejora` El administrador de archivos de AutoJs6 agrupa las opciones de menú de este plugin en el submenú "3-Shell Terminal", con el mismo nombre que en el Centro de plugins (requiere AutoJs6 6.8.1 o posterior)

# v1.1.0

###### 2026/10/16

* `Función` Confiar en la firma de un Node.js Runtime de terceros: el diagnóstico del entorno muestra el SHA-256 de una firma no oficial y ofrece "Confiar en esta firma"; tras una segunda confirmación, las nuevas sesiones pueden usar sus comandos node / npm, y "Firmas de Node.js de confianza" en los ajustes revoca la confianza en cualquier momento
* `Función` Avisos de fin de comando: cuando un comando sin shell interactivo (por ejemplo un `exec` de script con `keepOpen: false`) termina por sí mismo, un aviso abre el final de su salida para copiarla, compartirla o reabrir un terminal en su carpeta; los avisos solo indican la sesión y la carpeta, una ráfaga alerta una sola vez y los ajustes permiten desactivarlos
* `Función` Colores y fuente de la terminal: los ajustes añaden "Colores de la terminal" (seguir la apariencia clara / oscura, oscuro, claro, teñido con el color del tema) y "Fuente de la terminal" (monoespaciada del sistema o JetBrains Mono integrada, sin ligaduras); la selección y la pantalla de salida de comandos usan la misma fuente, y volver a la terminal aplica el cambio sin detener la sesión
* `Función` "Abrir en la terminal" del menú de carpetas del gestor de archivos ahora lo proporciona el plugin (AutoJs6 6.8.0 compilación 5320 o posterior): AutoJs6 pasa solo la ruta de la carpeta seleccionada y no concede acceso adicional; la sesión más reciente cambia a ella, o se inicia allí una nueva sesión si no hay ninguna; las compilaciones anteriores de AutoJs6 siguen mostrando su propia entrada de menú
* `Corrección` En versiones recientes de Android como Android 17, una pulsación larga en la terminal vuelve a mostrar los controles de selección y la barra Copiar / Seleccionar todo, de modo que el texto se puede seleccionar y copiar
* `Corrección` Copiar o compartir una transcripción muy larga ya no bloquea el complemento (en Android 7.0 el bloqueo cerraba todas las sesiones); un texto demasiado largo conserva sus últimos 100000 caracteres y un aviso lo indica
* `Corrección` El botón de volver de la esquina superior izquierda de las pantallas Ajustes, Acerca de, historial de versiones, diagnóstico del entorno y Salida del comando vuelve a funcionar, de modo que los ajustes abiertos desde el centro de complementos de AutoJs6 regresan a él
* `Corrección` En la interfaz en árabe, 3-Shell Terminal ya no aparece invertido como Shell Terminal-3
* `Dependencia` Se actualiza el parche de jackpal emulatorview 1.0.42-p6.1 -> 1.0.42-p8.1: el complemento fija la fuente del renderizador y `Math.ceil` sustituye a `android.util.FloatMath`, retirado del SDK desde la API 23; las demás clases son idénticas byte a byte y `locks/vendored-aars.lock` se actualiza
* `Dependencia` Se añade JetBrains Mono NL 2.304 (SIL Open Font License 1.1) como fuente opcional de la terminal, incluida sin cambios con su licencia en la pantalla Acerca de; el origen y el SHA-256 constan en `vendor/fonts/jetbrains-mono/`
* `Dependencia` Se añade `explorer-action-api.aar` (módulo de AutoJs6 `plugin-api/explorer-action-api`, compilación del host 6.8.0 / 5320, MPL 2.0) como contrato del protocolo Explorer Action v23 para la acción de carpeta del gestor de archivos, con hash fijado en `locks/host-api-aars.lock`

# v1.0.0

###### 2026/10/07

* `Aviso` La versión 1.0.0 ofrece terminal independiente, sesiones en segundo plano, API de scripts interactivos y ajustes. Las API completas requieren AutoJs6 6.8.0 compilación 5315 o posterior; el protocolo básico requiere la compilación 5304. Compatible con Android 7.0 o posterior
* `Función` Varias sesiones: crear, cambiar, cerrar y un gestor de sesiones; un servicio en primer plano mantiene las sesiones tras salir de la pantalla y su notificación muestra la carpeta actual y el número de sesiones con la acción "Cerrar sesiones"
* `Función` Pantalla del terminal: barra de teclas de dos filas (Esc / Tab / Ctrl / flechas / símbolos habituales), selección de texto nativa con Copiar / Seleccionar todo, copia y compartición de la transcripción, tamaño del texto, pegar y limpiar
* `Función` Cadena Node.js: con el plugin Node.js Runtime (1.5.0+) instalado quedan disponibles node / npm / npx / corepack / yarn / pnpm, junto con los ajustes de registro npm e "ignorar scripts de instalación" y el menú de paquetes (npm init / install / run script y más)
* `Función` Entradas de AutoJs6: el interruptor del cajón de inicio (número de sesiones, cerrar todas), "Abrir en el terminal" en el menú de carpetas del gestor de archivos y en la barra de herramientas del proyecto
* `Función` API de script `terminal` (alias `$terminal`): gestión de sesiones, ejecución visible (`exec`, `npm.run`) y un objeto de sesión con eventos `output` / `exit`, `write` y `waitFor`; cada fallo es un `TerminalError` con un `code` estable
* `Función` Aplicación independiente: el icono del lanzador abre directamente el terminal; página de ajustes (apariencia que sigue a AutoJs6, tamaño del texto, registro npm, integración Node.js, acceso a todos los archivos, borrar datos del terminal), Acerca de e historial de versiones
* `Función` APK separados por ABI (arm64-v8a, armeabi-v7a, x86_64, x86) más un APK universal, con bibliotecas nativas alineadas a páginas de 16 KB
* `Función` README, instrucciones del centro de plugins y registro de cambios en 10 idiomas
* `Corrección` Las restricciones del sistema sobre la actividad en segundo plano ya no provocan un cierre del complemento al iniciar una sesión. La sesión continúa sin la protección del servicio en primer plano.
* `Corrección` La lectura de transcripciones largas conserva el texto más reciente sin superar el límite de tamaño de las respuestas entre procesos.
* `Corrección` La lectura y reproducción de la salida omiten las líneas vacías de relleno de pantalla y conservan los espacios del indicador y la separación de la salida siguiente
* `Corrección` Una sesión al iniciarse podía desaparecer brevemente de las consultas del anfitrión e impedir la apertura de su terminal
* `Corrección` La salida continua ya no bloquea la cola de mensajes del terminal; los cierres durante el inicio y la salida natural del proceso liberan los pty y los hilos de entrada y salida
* `Corrección` Abrir un terminal existente vuelve a intentar la protección del servicio en primer plano si las restricciones impidieron iniciarlo
* `Corrección` Al reabrir una tarea tras terminar el proceso del complemento se crea un shell nuevo sin volver a ejecutar el comando anterior
* `Mejora` Tamaño visual uniforme de los iconos del lanzador y del Centro de complementos, con fondos transparentes y diseños en blanco, negro o grises neutros
* `Mejora` Los iconos del centro de plugins usan los tamaños, posiciones, imágenes claras y oscuras y fondos circulares ajustados en Icon Studio, conservando fuentes y parámetros reproducibles
* `Mejora` Los iconos de información de la aplicación de Android comparten las imágenes y los fondos claros y oscuros de Icon Studio, conservando las imágenes transparentes del centro de plugins y las opciones del lanzador
* `Dependencia` Se añade jackpal Android-Terminal-Emulator (term 1.0.70, emulatorview 1.0.42-p6.1, libtermexec 1.0, Apache-2.0) como emulación de terminal y bibliotecas nativas pty, con hash bloqueado en `locks/vendored-aars.lock`
* `Dependencia` Se añaden `common-plugin-api.aar` y `nodejs-api.aar` (módulos AutoJs6 `plugin-api/common-plugin-api` y `plugin-api/nodejs-api`, build del host 6.8.0 / 5303, MPL 2.0) como contrato de plugin compartido y contrato de manifiesto Node.js, con hash bloqueado en `locks/host-api-aars.lock`
* `Dependencia` Se añade `terminal-api.aar` (módulo AutoJs6 `plugin-api/terminal-api`, build del host 6.8.0 / 5304, MPL 2.0) como contrato de terminal V1 (`ITerminalPlugin` / `ITerminalCallback`, identidad, límites y códigos de error); las constantes de identidad del plugin provienen ahora de él, con hash bloqueado en `locks/host-api-aars.lock`
