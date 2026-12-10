# trend-tracker

Herramientas web de una sola página para @fisiodavidpueyo. Sin dependencias ni build: se abren directamente en el navegador o desde GitHub Pages.

## `index.html` — Ideas de contenido
Genera prompts listos para pegar en Claude y obtener ideas + guiones de Reels de Instagram y vídeos de YouTube.

## `respuestas.html` — Respuestas al vuelo
Guion de ventas por WhatsApp listo para copiar: mensaje de apertura para leads recién registrados, respuestas según lo que conteste el lead, cualificación y cierre.

- Escribes el nombre del lead una vez y aparece ya sustituido en todas las respuestas.
- Botón de copiar en cada mensaje, buscador para encontrar la respuesta en caliente.
- El enlace del taller se guarda en el navegador y se inserta solo donde hace falta.

## `whatsapp.html` — Envío en cadena por WhatsApp
Pega una lista de números, escribe el mensaje una sola vez y ve enviando contacto por contacto desde tu WhatsApp normal con el texto ya preparado.

- Importa contactos desde un archivo `.csv` (Google Contacts, Outlook, Excel, exportaciones en español) o `.vcf`/vCard (Contactos de Apple y Android): detecta las columnas de nombre y teléfono, prefiere el móvil sobre el fijo y descarta los contactos sin número.
- Detecta nombre y teléfono en formatos variados (`María, 600112233`, `612345678 Javier`, `+34 645 00 11 22`).
- Añade el prefijo del país a los números que no lo lleven y respeta los que ya empiezan por `+` o `00`.
- Elimina duplicados y avisa de las líneas que no ha podido leer.
- Personaliza con `{nombre}` y `{nombrecompleto}`.
- El número emisor es simplemente la sesión de WhatsApp abierta en el dispositivo: la página no vincula ninguna cuenta. El campo "tu número" solo sirve de recordatorio y para excluirte de tu propia lista; se guarda en el navegador, no en el repositorio.
- Abre `wa.me` con el mensaje escrito; el envío final lo confirmas tú (WhatsApp no permite automatizarlo sin arriesgar el bloqueo del número).
- Guarda el progreso en el navegador, permite saltar/deshacer y exportar el registro en CSV.

## `tendencias.html` — Radar de Reels virales
Encuentra los reels de tu nicho (hernia discal, ciática, dolor lumbar) que mejor están funcionando.

- **Top por hashtag**: consulta la API oficial de Instagram y trae las publicaciones top de cada hashtag (máx. 30 hashtags distintos cada 7 días; la página lleva la cuenta).
- **Cuentas de referencia**: trae los últimos posts de las cuentas profesionales que indiques y calcula el **factor viral** de cada reel (interacción frente a la mediana de esa cuenta).
- Filtros por periodo, fuente, solo reels y orden (factor viral, interacción, comentarios, fecha).
- **Búsqueda rápida**: enlaces ya preparados a Instagram, TikTok, YouTube (más vistos esta semana/mes), Google y TikTok Creative Center para cada palabra clave.
- **Guardados**: guarda reels con notas, exporta a CSV y copia un prompt para que Claude los analice y los adapte a guiones propios.
- La API no da reproducciones de reels ajenos, solo likes y comentarios.
- Requiere cuenta de Instagram profesional vinculada a una página de Facebook y un token de una app de Meta for Developers (guía paso a paso dentro de la página). El token se guarda solo en el navegador.
