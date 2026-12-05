# Política de privacidad de Deckbots

**Última actualización:** 4 de diciembre de 2026

Deckbots es un juego de cartas y duelos de robots creado por **thAEnd** (desarrollador independiente, México). Esta política explica qué información usa el juego y para qué. Resumen: **no tenemos servidores propios, no hay cuentas, no hay anuncios, no hay compras y no vendemos ni compartimos datos con nadie para publicidad.** Solo contamos visitas de forma anónima para saber cuánta gente juega.

## 1. Información que se guarda en tu teléfono

El juego guarda en la memoria de la app, solo en tu teléfono:

- El **nombre de jugador** que tú eliges y un **número de 4 dígitos** que la app genera para distinguirte (por ejemplo `Nombre#1234`).
- Tu **progreso**: nivel, experiencia, cartas, robots, módulos, cosméticos, tickets, remanentes, Pulso del Hexx y récord de partidas.
- Tus **ajustes**: sonido, música, color de la interfaz, notificaciones y si ya viste el tutorial.

Esta información **no se envía a nosotros**. Si desinstalas la app o borras sus datos, se elimina por completo.

**Respaldo de progreso.** En *Configuración → Respaldar progreso* el juego puede crear un **código de respaldo** con la información de esta sección (nombre, número, progreso y ajustes). El código se crea dentro de tu teléfono y no se envía a nosotros ni a ningún servidor: tú decides dónde guardarlo (por ejemplo, en tus notas o en un mensaje para ti). Con *Recuperar progreso* pegas ese código en otro teléfono y el juego reemplaza el progreso de ese teléfono por el del código. Cualquiera que tenga tu código puede copiar tu progreso, así que no lo compartas.

## 2. Duelos en línea

Cuando juegas en línea (Hexx o sala con un amigo), tu teléfono se conecta con el del rival a través de servidores públicos de mensajería MQTT de terceros: **EMQX** (broker.emqx.io) y **HiveMQ** (broker.hivemq.com). Durante la búsqueda de rival y el duelo se envía únicamente:

- Tu nombre de jugador y tu número de 4 dígitos.
- Tu anillo del Hexx, tu emblema, marco y skin, y tu equipo (robot, cartas, pasivas y elementos).
- Las cartas que eliges en cada turno, las reacciones rápidas que mandas y un identificador temporal de la sesión.

No se envía tu nombre real, correo, teléfono, ubicación, contactos ni ningún identificador del dispositivo. Estos mensajes **no van cifrados de punta a punta** y otras personas conectadas al mismo servidor público podrían verlos, por eso **no pongas datos personales en tu nombre de jugador**. Nosotros no guardamos estos mensajes; los servidores de EMQX y HiveMQ tienen sus propias políticas de privacidad. Si no quieres que se envíe nada, juega solo en Entrenamiento.

## 3. Notificaciones

Si das permiso, la app programa **notificaciones locales** en tu teléfono (por ejemplo, cuando un remanente está listo o un recordatorio para jugar). Se crean y se muestran dentro del teléfono, sin pasar por ningún servidor. Puedes apagarlas en *Configuración* dentro del juego o en los ajustes de Android.

## 4. Estadísticas anónimas

Para saber cuántas personas juegan, el juego y la página web usan **GoatCounter** (goatcounter.com), un contador de visitas que no usa cookies ni guarda datos personales. Cuando abres el juego o el enlace se envía:

- La página que se abrió (juego web, app o enlace corto) y desde qué sitio llegaste (por ejemplo, Facebook o TikTok).
- Una vez al día, un aviso anónimo de "jugador activo" y, solo la primera vez, uno de "jugador nuevo".
- El tamaño de la pantalla y, de forma aproximada, el país y el tipo de navegador o sistema.

GoatCounter no guarda tu dirección IP: la usa solo para no contar dos veces la misma visita y después la descarta. **No se envía tu nombre de jugador, tu ID, tu progreso ni nada que te identifique.** Solo vemos totales, como "40 jugadores activos hoy". GoatCounter tiene su propia política de privacidad en goatcounter.com.

**Buzón de avisos.** El juego descarga un archivo con los avisos del buzón de P.I.D. desde la página de thAEnd en GitHub Pages (thaend8.github.io). Solo se descarga: no se envía ningún dato tuyo. Como pasa con cualquier página web, GitHub puede ver tu dirección IP al entregar el archivo.

## 5. Lo que el juego no hace

- No pide ni usa tu ubicación, cámara, micrófono, contactos, fotos ni archivos.
- No tiene publicidad ni compras dentro de la app, y no te rastrea entre otras apps o sitios.
- No crea cuentas ni pide correo o contraseña.

## 6. Niños

Deckbots no está dirigido a menores de 13 años y no recopila a sabiendas información personal de niños. Si eres madre, padre o tutor y crees que un menor escribió datos personales en su nombre de jugador, escríbenos.

## 7. Cambios a esta política

Si el juego cambia (por ejemplo, si agregamos cuentas o un servidor propio), actualizaremos esta página y la fecha de arriba antes de que el cambio llegue a la app.

## 8. Contacto

Para dudas sobre privacidad o para pedir ayuda con tus datos: **thaend.games.8@gmail.com**
