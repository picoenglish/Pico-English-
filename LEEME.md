# Pico English 🦜

Aprende inglés con Pico, el loro que repite contigo.

Pico English es una app para aprender inglés desde español. Es una app web (PWA): funciona en el navegador del teléfono o de la computadora, se instala como app y sigue funcionando aunque falle el internet. En Android también se publica en Google Play.

- **App publicada:** https://picoenglish.github.io/Pico-English-/
- **Google Play:** paquete `io.github.picoenglish.twa`, ahora en **prueba cerrada**.
- **Soporte:** siiv.tecnologias@gmail.com

---

## Qué incluye

### Aprender
- **5 niveles** del Marco Común Europeo: **A1, A2, B1, B2 y C1**, con **40 unidades** cada uno (200 en total).
- Cada unidad tiene gramática explicada en español, 16 palabras con audio y dibujos, 12 preguntas, 8 frases y 2 diálogos.
- Se estudia en **3 etapas de 20 preguntas** (*Aprende, Practica, Domina*), que se abren en orden.
- Ejercicios de vocabulario, gramática, traducción, ordenar frases, escucha (dictados y diálogos) y habla con micrófono.
- **Videollamada con Pico** al terminar la etapa 3: Pico habla con voz y el alumno contesta en voz alta.
- **Explicación de la frase** después de comprobar: traducción, por qué la respuesta es esa, gramática de la frase y significado de cada palabra.
- **Reportar un problema** después de comprobar, para avisar de una mala traducción o de algo que no funcione.
- **Test de nivel** adaptativo con gramática, vocabulario, escucha y habla.
- **Mis errores**, guardados por sección (cada nivel, cada Tema, Vocabulario y Juegos), con botón para repasarlos.
- **Modo manejo**: práctica solo con audio para escuchar mientras manejas. Tiene frases para repetir, vocabulario con música de fondo, diálogos, verbos en todos sus tiempos y controles del volante o Bluetooth.

### Temas
Inglés para **Trabajo**, **Viajes** y **Ciencias**, con **10 lecciones** cada uno en 3 niveles: Básico (4), Intermedio (3) y Avanzado (3). Cada lección tiene 3 etapas de 12 preguntas y su videollamada. También hay una guía rápida de frases con buscador.

### Vocabulario
5 secciones con práctica:
1. Verbos en todos sus tiempos (34 verbos y *to be*, en 14 tiempos).
2. Conectores.
3. Preposiciones de tiempo y lugar.
4. Adjetivos y adverbios.
5. Frases de supervivencia.

### Juegos
**20 juegos**: Contrarreloj, Parejas, Deletrea, Letras revueltas, Adivina la palabra, ¿Verdadero o falso?, Bingo de escucha, Frase revuelta, Supervivencia, Letra perdida, Pronuncia, Parejas de oído, Atrapa la palabra, Encuentra el error, Ordena el diálogo, Palabra faltante, Traductor, Racha perfecta, Sopa de letras y Oído fino.

Los alumnos sin maestro ven todos los juegos. Un alumno con maestro ve los juegos que el maestro abrió para su grupo, más los que le abrió solo a él. Si el maestro no configuró nada, ve los 3 primeros.

### Maestros y grupos
- Cuentas de **alumno** y **maestro**, con correo y contraseña o con Google.
- El maestro crea **grupos** y comparte un código. El alumno se une con el código o estudia **sin grupo**.
- El panel del maestro muestra el avance de cada alumno: etapas, estrellas, errores, test de nivel y videollamadas.
- **Salas de speaking**: el maestro crea sesiones con tema, enlace de Meet o Zoom, fecha, duración y preguntas guía, y ve quién asistió.

### Logros
**122 logros**. Se van mostrando según el nivel en el que vas, para que siempre haya una meta nueva hasta terminar el curso. Al final de Logros está **Acerca de**, con la versión, el botón *Buscar actualización*, el tiempo de apertura y el correo de soporte.

### Cuenta y privacidad
- Para usar la app se necesita una cuenta. El avance se guarda en el teléfono y se sincroniza con la cuenta cuando hay internet.
- **Eliminar cuenta** en Logros → Tu cuenta, o con la página de solicitud.
- Páginas públicas: [política de privacidad](privacidad.html), [condiciones del servicio](terminos.html) y [eliminar cuenta](eliminar-cuenta.html).

---

## Archivos del proyecto

| Archivo o carpeta | Para qué sirve |
|---|---|
| `src/index.template.html` | **Aquí se edita la app:** diseño, pantallas, textos y funciones. |
| `src/packs/*.txt` | **Aquí se edita el contenido:** unidades de cada nivel (`A1x.txt`, `A1n1.txt`…), Temas (`Twork.txt`, `Ttravel.txt`, `Tsci.txt`), Vocabulario (`VOC.txt`) y traducción de diálogos (`DLG.txt`). |
| `src/build.py` | Junta la plantilla con el contenido y genera `index.html`. También revisa que no haya errores. |
| `index.html` | La app ya armada. **No se edita a mano:** se genera con `build.py`. |
| `sw.js` | Hace que la app funcione sin internet y reciba actualizaciones. |
| `firebase-config.js` | Datos del proyecto de Firebase (inicio de sesión y base de datos). |
| `firestore.rules` | Reglas de seguridad de la base de datos. Se pegan en Firebase. |
| `privacidad.html`, `terminos.html`, `eliminar-cuenta.html` | Páginas legales. Se editan directo. |
| `manifest.webmanifest`, `icon-*.png`, `icon.svg` | Nombre e íconos para instalar la app. |
| `playstore/` | Ficha de Google Play: textos y respuestas de Play Console (`FICHA.md`), ícono, imagen destacada y capturas. |
| `CLAUDE.md` | Guía técnica detallada: para qué sirve cada parte del código y estado del proyecto. |
| `LICENSE` | Todos los derechos reservados. |

---

## Cómo editar la app

### Programas
- **Visual Studio Code** para editar: https://code.visualstudio.com
- **Python 3** para generar la app: https://www.python.org/downloads (en Windows, marca *Add Python to PATH* al instalar).
- **Node.js** (versión LTS) para revisar errores: https://nodejs.org
- **GitHub Desktop** para subir los cambios (opcional): https://desktop.github.com

### Pasos
1. Abre la carpeta del proyecto en VS Code con **Archivo → Abrir carpeta**.
2. Edita `src/index.template.html`, algún archivo de `src/packs/` o una página legal, y guarda.
3. Abre **Terminal → Nueva terminal** y genera la app:
   ```bash
   python src/build.py
   ```
   En Mac o Linux usa `python3`. Debe terminar con **`problems 0`**. Si sale otro número, la lista de arriba dice qué corregir.
4. Pruébala en tu computadora:
   ```bash
   python -m http.server 8000
   ```
   Abre http://localhost:8000. Ahí no funciona el inicio de sesión, porque la clave de Firebase solo acepta la dirección publicada. Es normal.
5. En `sw.js`, sube el número de `CACHE`, por ejemplo de `pico-v44` a `pico-v45`. Así los teléfonos saben que hay versión nueva.
6. Sube los cambios a la rama **main** de GitHub. GitHub Pages publica en 1 o 2 minutos.

### Formato del contenido
Cada línea de `src/packs/*.txt` es un dato. `|` separa campos y `;` separa palabras:

```
#N Título|English title|subtítulo gramatical|ilustración   ← unidad nueva
G Título de gramática|<p>explicación</p>
W en=es; en=es; …                                         ← 16 palabras
Q pregunta con ___|correcta|incorrecta|incorrecta         ← 12 preguntas
F frase en español|english phrase                         ← 8 frases
D línea|línea|línea|línea                                 ← diálogo (dos por unidad)
DQ pregunta|correcta|incorrecta|incorrecta                ← una por diálogo
```

Si agregas diálogos, pon su traducción en `DLG.txt`. Las reglas completas (Temas, Vocabulario, ilustraciones) están en `CLAUDE.md`.

---

## Publicar actualizaciones
- La app de Google Play abre la página publicada, así que **no hay que volver a generar el paquete de Android** al actualizar. Basta con publicar en GitHub.
- La app revisa si hay versión nueva al abrirse y se actualiza sola si no estás en una lección. Si estás ocupado, sale un aviso con el botón *Actualizar*.
- Solo hay que hacer un paquete nuevo en PWABuilder si cambias el nombre, el ícono o el paquete de Android. Debe firmarse siempre con la **misma llave** (`signing.keystore`). Esa llave no está en GitHub y no debe subirse ni compartirse: guárdala en un lugar seguro con su archivo de contraseñas.
- El archivo `.well-known/assetlinks.json` del repositorio `picoenglish.github.io` tiene las huellas de la firma de Google Play. Gracias a él la app abre sin barra del navegador.

---

## Firebase
Proyecto `pico-english` en https://console.firebase.google.com

- **Authentication:** correo y contraseña, y Google.
- **Firestore Database:** guarda el avance, los grupos, las salas y los reportes. Si cambias `firestore.rules`, pégalo en **Firestore Database → Reglas** y toca **Publicar**.
- **Administradores:** las cuentas de la lista `ADMINS` (en la plantilla y en `firestore.rules`) ven en Logros los **Reportes de alumnos**. Ahí pueden marcarlos como revisados, borrarlos y copiar los pendientes para pegarlos en Claude.
- La clave de la API está limitada a `https://picoenglish.github.io/*` y `https://pico-english.firebaseapp.com/*`. Si la app se publica en otra dirección, hay que agregarla en Google Cloud → APIs y servicios → Credenciales.

---

## Google Play
- La app está en **prueba cerrada**. Para pasar a producción, al menos 12 verificadores deben seguir en la prueba durante 14 días seguidos. Después se toca **Solicitar acceso a producción** en Play Console.
- Enlace para unirse a la prueba: https://play.google.com/apps/testing/io.github.picoenglish.twa
- Los textos de la ficha y las respuestas de Play Console están en `playstore/FICHA.md`.

---

## Licencia

© Pico English. Todos los derechos reservados. El código y el contenido no se pueden copiar, modificar ni publicar sin permiso por escrito. Consulta [`LICENSE`](LICENSE).
