# Prompt para el proyecto de club-lealtad — cambios que pide la campaña de adquisición

Escrito el 2026-11-30 por el agente de marketing. Lo ejecuta Jano en el proyecto de Claude de club-lealtad (repo `loyalty-wl`). El agente de marketing no toca ese repo. Seguimiento: tarea EPMS #196.

```text
Contexto
Marketing va a lanzar una campaña de adquisición de Club Lealtad en Meta (y después en Google) para dueños de negocios de Veracruz y Puebla. Decisiones de Jano del 30-nov-2026: prueba gratis de 15 días, WhatsApp de contacto nuevo, y dos familias de giros: alimentos y bebidas de visita frecuente, y belleza y bienestar. Necesito que el sitio y la app en producción (club-lealtad.com, repo loyalty-wl, rama main) reflejen eso antes de gastar en anuncios.

Trabaja sobre el código actual de main, no sobre copias locales viejas. Antes de cambiar nada, busca en todo el repo dónde vive cada cosa y dime lo que encontraste. No asumas rutas ni nombres: confírmalos en el código.

Cambios (los tres primeros bloquean el lanzamiento)

1. Prueba gratis de 15 días (hoy 7).
   - Cambia la duración en la lógica que fija el vencimiento de la prueba al crear un club, y déjala en una sola constante o ajuste.
   - Cambia todos los textos que digan 7 días: sitio (/, /empezar, /planes, /negocios, /como-funciona, /gamificacion, /belleza, /guia), asistente de alta, panel del negocio, correos, términos y aviso si lo mencionan, títulos y descripciones para buscadores, e imagen al compartir si lleva el texto.
   - Aplica solo a clubes nuevos. No modifiques el vencimiento de los clubes que ya existen, salvo que yo te lo pida.
   - Si Juega y gana tiene su propio periodo gratis ligado a la prueba, dime cómo queda antes de cambiarlo.
   - Precios sin cambio: $269 al mes o $2,699 al año, con IVA incluido.

2. WhatsApp de contacto: +52 228 362 0264 (enlace wa.me/522283620264).
   - Sustituye el número anterior (+52 222 255 1373) en todos los botones y textos.
   - En Vercel (producción) ya existe la variable WL_CONTACTO_WHATSAPP=522283620264. Haz que todos los botones lean esa única fuente; si hoy el número está escrito en el código, quítalo de ahí.

3. Página de entrada para alimentos y bebidas, equivalente a /belleza.
   - Para cafeterías, panaderías, reposterías, heladerías y paleterías. Propón la ruta (por ejemplo /cafeterias) y agrégala a las palabras reservadas para que no se lea como la dirección de un negocio.
   - Misma estructura y mismos eventos de medición que /belleza (ViewContent al cargar; el asistente dispara Lead, CompleteRegistration y StartTrial).
   - Mensaje principal de marca: «Gánate la lealtad de tus clientes». Ideas de la página: la tarjeta de cartón se pierde y la del celular no; el cliente escanea el código del mostrador y ya tiene su tarjeta, sin app; sellar toma segundos; sabes quién dejó de venir. Ejemplos de premio rotulados como ejemplo.
   - En /belleza, agrega depilación y estudios de bienestar (pilates, yoga) a los giros que nombra.
   - No prometas conexión con el punto de venta. No anuncies Apple Wallet ni Google Wallet en estas páginas si el pase no se ha probado en un iPhone y un Android reales; dime en qué estado está.

4. Giros nuevos en el asistente de alta: heladería, paletería, depilación y estudio de bienestar (pilates, yoga), cada uno con una sugerencia de sellos y premio que el dueño puede cambiar.

5. Verificación de Google Search Console. Agrega esta etiqueta al <head> de la página de inicio del servicio (solo páginas del servicio, nunca en tarjetas ni paneles de los clubes):
   <meta name="google-site-verification" content="caYIW_l3rTnGJD_rPEs2p5k8j_k9H7lRYTJc312I54g" />

6. Google Analytics 4, con las mismas reglas que el píxel de Meta.
   - Se enciende con una variable pública (por ejemplo NEXT_PUBLIC_GA_MEASUREMENT_ID); vacía o ausente = apagado. Yo te doy el ID cuando cree la propiedad.
   - Solo en las páginas del servicio; nunca en tarjetas, caja ni paneles de los clubes.
   - Mismos puntos del embudo que el píxel: vista de página, asistente enviado (generate_lead) y club creado (sign_up).
   - El aviso de privacidad y la versión legal deben reflejar la medición de Google igual que hoy reflejan la de Meta.

7. Origen de cada club. Cuando alguien llega con utm_source, utm_medium, utm_campaign y utm_content, consérvalos durante la visita y guárdalos en el club al crearlo (por ejemplo dentro de settings.alta), junto con la página de entrada. Sin datos personales. Sirve para que marketing sepa qué anuncio trajo cada club.

Cómo trabajar
- Una rama y una solicitud de cambio. Pruebas automáticas para la duración de la prueba y para el guardado del origen.
- Revisa la vista previa en tamaño celular antes de pedirme publicar. No publiques a producción sin mi aprobación.
- No toques precios, datos de clubes existentes ni la base de producción más allá de la migración que haga falta.

Entrégame al terminar
- Lista de archivos cambiados y qué quedó en una sola fuente (duración de la prueba, WhatsApp).
- Rutas nuevas y palabras reservadas agregadas.
- Nombre exacto de las variables de entorno que debo poner en Vercel.
- En qué campo de la base queda el origen de cada club.
- Comprobación en producción, después de publicar: el sitio dice 15 días en todas las páginas, los botones de WhatsApp abren el 228 362 0264, la página de alimentos carga, y un club de prueba creado con UTM conserva su origen.
```
