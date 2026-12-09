# Deckbots V10.8 (versión HTML como app de Android)

Juego de cartas y duelos de robots. Es un solo HTML empaquetado como app con Capacitor 8 (Android 7 o más nuevo, hecho para Android 16 / API 36).

## Archivos

- `src/index.NN.part`: la base del juego (V9), partida en pedazos para poder subirla. `src/index.sha256` guarda la huella de cada pedazo.
- `src/vNNN.patch.NN` y `src/vNNN.sha256`: los cambios de cada versión (V10, V10.1 … V10.8), aplicados en orden. Si una huella no coincide, la compilación se detiene.
- `scripts/prepare-www.mjs`: junta la base y los cambios en `www/index.html` y copia las fuentes.
- `scripts/patch-android.mjs`: ajusta el proyecto Android (vertical, ícono, pantalla de carga, versión, firma, ícono de notificaciones, sin alarmas exactas).
- `capacitor.config.json`: nombre de la app (Deckbots), identificador de pruebas (`com.thaend.litopulso`) y ícono de notificaciones.
- `play.json`: identificador de la tienda (`com.thaend.deckbots`). No se puede cambiar después de subir la app a Google Play.
- Firma: desde la V13 el APK se firma con una llave privada que vive en los secretos de GitHub (`DECKBOTS_APK_KEYSTORE` y `DECKBOTS_APK_PASS`). Ya no hay llave en el repo. Guarda el archivo .jks y su contraseña fuera del repo: sin ellos no se puede volver a actualizar la app encima.

## Compilaciones (GitHub Actions)

- **APK Deckbots (HTML)** (`android-web.yml`): cada vez que algo cambia dentro de `web/` compila el APK de pruebas y lo publica en **Releases** (`Deckbots-VXX.apk`). Si falla, abre un *issue* con el registro del error.
- **AAB Deckbots para Google Play** (`play.yml`): se corre a mano desde la pestaña Actions (Run workflow). Genera el `.aab` firmado con la llave privada, que vive en los secretos `DECKBOTS_UPLOAD_KEYSTORE` y `DECKBOTS_UPLOAD_PASS` (nunca en el repo). El archivo queda en *Artifacts* de esa ejecución.

La app de pruebas (`com.thaend.litopulso`) y la de Google Play (`com.thaend.deckbots`) son apps distintas para Android: pueden estar instaladas al mismo tiempo y no comparten progreso.

## En línea

Los dos teléfonos corren el mismo motor con la misma semilla y solo se mandan la carta elegida, a través de servidores MQTT públicos y gratuitos (broker.emqx.io y broker.hivemq.com). Los mensajes no van cifrados de punta a punta: no mandes datos personales en el nombre. Pendiente: servidor propio con cuentas y ranking.

## Notificaciones

Solo locales (no salen del teléfono): aviso cuando un remanente está listo y recordatorios para jugar a las ~22 h y a los 3 días sin entrar, nunca entre 10 pm y 9 am. El permiso se pide la primera vez que ganas un remanente y se pueden apagar en Configuración.
