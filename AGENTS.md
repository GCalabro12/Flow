# Amable Flow: reglas de trabajo para asistentes de código

Lee este archivo entero antes de tocar nada.

## Cómo hablar con la persona responsable

- En español sencillo, con frases cortas. No programa: explica qué cambia, qué tiene que hacer y en qué orden.
- Explica brevemente qué vas a hacer. Cuando la petición esté clara, aplica el cambio y publícalo directamente. Pregunta solo si falta una decisión necesaria.

## Publicar

- **Todo lo que entra en `main` se publica solo** (https://gcalabro12.github.io/Flow/). Trabaja en una rama y abre un pull request. Comprueba el cambio, fusiona la propuesta y verifica la publicación. Si la persona responsable pide esperar, respeta esa indicación.
- **Solo un asistente trabaja en Flow a la vez.** También se edita fuera de GitHub (con Claude, desde una carpeta local). Parte siempre de lo último de `main`.
- Al terminar, recuerda a la persona responsable que avise a Claude antes de volver a cambiar Flow, para que parta de la versión de GitHub.

## Qué es

Amable Flow (by Práctica Integral): app de presencia, autoconocimiento y flow, en español. Web instalable (PWA) y app de Android (repositorio `GCalabro12/Amable-Flow-Android`).

## Cómo está hecha

- Un solo archivo `index.html` (HTML, CSS y JavaScript sin frameworks). Pesa unos 2,6 MB porque las imágenes van en base64. **No imprimas ni cambies esas cadenas**; busca por nombres de función o identificadores.
- Cada pantalla es un `<div class="step" id="step-…">`. Se cambia con `show(id)` / `showRaw(id)`.
- `version.txt`, `sw.js` y `manifest.json` acompañan a la página.
- Datos en `localStorage` (`flow.*`, `discernir.atencionPlena.*`). Nube: Firebase, Firestore `usuarios/{uid}/flow/datos`. La `apiKey` de Firebase del HTML es pública por diseño.
- IA: un Worker de Cloudflare (`amable-flow-api`) cuyo código **no está en este repositorio**. Se actualiza a mano; si hace falta cambiarlo, dilo.
- App de Android: puente `window.AmableFlowAndroid`.

## Funciones principales

| Parte | Funciones |
|---|---|
| Navegación | `show`, `showRaw`, `tituloBarra`, botón `#pieAtras` |
| Recorrido de autoconocimiento | `acPintar`, `recorridoPintar` |
| Valores, diana, Matriz ACT | `vjPintar`, `abrirValores`, `dnPintar`, `mxPintar`, `mxEditar` |
| Acciones y alarmas | `aaPintar`, `aaAbrirAlarma`, `aaAlarmaNativa`, `aaApuntarAgenda`, `pintarCompromisoHome` |
| Sombras | `svPintar`, `svGuardar`, `svMasIdeas`, `svDonIdeas`, `abrirSombras`, `editarSombra`, `rcPintar` |
| Diálogo de modos | `mfPintar`, `mfGuiado` |
| Nube | `iniciarNube`, `traerNube`, `nubeGuardar`, `datosNube`, `unirExtra`, `unirAcciones`, `marcarCambio` |
| Ventanas, voz, micrófono | `confirmaFlow`, `promptFlow`, `avisoFlow`, `speak`, `conMicro` |
| Android | `pintarAppAndroid`, `APK_ULTIMA_FLOW`, `entrarGoogle` |

## Reglas obligatorias

**Versiones**
- Cada cambio sube la versión (vX.YY; después de v3.99 va v4.01, sin «.00»).
- Va en 3 sitios de `index.html` (`class="ver-app"`, `id="fmVersion"`, `VERSION_FLOW`) y en `version.txt`.
- Con cada APK nueva: subir `VERSION` en el repositorio de Android, copiar `AmableFlow.apk` aquí y subir `APK_ULTIMA_FLOW`.

**Código**
- Antes de crear una función, comprueba que el nombre no existe (una repetida sustituye a la otra sin avisar).
- No uses una variable `let` o `const` antes de declararla: rompe toda la app.
- Comprueba la sintaxis de los `<script>` antes de proponer el cambio.

**Diseño y textos**
- Sin emojis: iconos de línea propios (también el micrófono).
- Lenguaje neutro, válido para mujeres y hombres.
- La chica de las ilustraciones lleva siempre una pluma en el pelo.
- Paleta cálida (crema, terracota, marrón).
- Un solo botón «← Atrás», que vuelve al paso o pantalla anterior.
- Mantén los sellos «by Práctica Integral» y «with Grow Panel».
- En los diálogos de módulos se dice «mente superior», nunca «rey».

**Seguridad**
- Este repositorio es público: nunca subas claves, contraseñas, firmas ni datos personales.

## Pendientes

- Diálogo de modos: chequeo del modo al abrir la app, estadísticas Yo 1 / Yo 2, avatar andrógino, unir la defusión con el modo noticiero.
- Banda sonora de la animación de bienvenida.
- El dictado por micrófono no funciona dentro de la app de Android.
- Sombras antiguas sin valor asignado y «Top 5 sombras» en la Matriz.
- El botón atrás del móvil solo va paso a paso en las sombras y en el diálogo de modos.
