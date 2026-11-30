# Cliente objetivo — Club Lealtad
Estado: **decidido por Jano el 2026-11-30** (ver «Decisiones de Jano» al final); lo demás es la propuesta original · 2026-11-30 · Rutina: preparación de campaña de adquisición

> Club Lealtad todavía no tiene un solo club de pago, así que nadie sabe con datos quién compra. Todo lo de «Propuesta» es hipótesis razonada; la campaña de diciembre está diseñada para convertirla en evidencia.

## 1. Hechos (con fuente)

| Hecho | Fuente |
|---|---|
| En la base de la app hay 6 clubes: 2 de demostración, 3 con nombre de prueba interna (Barbería de Prueba, Janito Taco, Beto Galletas) y «Coffee by JP», por confirmar si es un negocio real. Ninguno tiene pago registrado. | Neon, proyecto `loyalty-wl-dev`, tablas `tenant` y `platform_payment`, 2026-11-30 |
| La campaña anterior («Prueba 1 - Dueños Veracruz - Belleza») compró 604 visitas por $553.91, optimizada a visitas. No hay un club que se le pueda atribuir. | Ficha (Administrador de anuncios) + Neon. Salvedad: el píxel estaba apagado y no sé si `/empezar` ya existía en todas las fechas de la campaña |
| El asistente de alta ofrece estos giros: barbería, peluquería, salón de belleza, uñas, cafetería, panadería, repostería y «otro». | club-lealtad.com/empezar, 2026-11-30 |
| Oferta: $269 al mes o $2,699 al año con IVA; prueba de 7 días sin tarjeta bancaria. | club-lealtad.com, 2026-11-30 |
| El sitio ya manda al píxel los eventos del embudo: `ViewContent`, `Lead` (asistente enviado), `CompleteRegistration` y `StartTrial` (club creado). | `LoyaltyProgram-WL/marketing/pixel-meta.patch`. Falta verlos llegar en el Administrador de eventos (EPMS #193) |
| Mercado nacional: 296,918 salones de belleza y peluquerías y 94,062 cafeterías y neverías. | DENUE 05/2026 (conteo publicado por mapsleadextractor.com). El conteo de Xalapa y del estado queda **pendiente** |
| Hay al menos 8 competidores en México con la misma promesa (tarjeta de sellos en el celular, sin app). | Búsqueda web, 2026-11-30 (tabla abajo) |

### Competencia directa en México (precios publicados el 2026-11-30)

| Servicio | Precio publicado | Prueba |
|---|---|---|
| **Club Lealtad** | $269 al mes con IVA | 7 días |
| Loyalty.Card | desde $299 + IVA al mes | 7 días |
| Tago | desde $350 al mes | — |
| Loyaltick | ~$350 al mes (cobra 15 € ) | 15 días |
| theBoxo | desde $599 al mes | 14 días |
| Fidexa | $1,200 al mes | — |
| Sellito | no visto | 2 meses |
| Repik | no visto | 30 días |
| Lealfy | no visto | — |

Lectura: Club Lealtad es el más barato de los que publican precio, pero tiene **la prueba más corta**. Casi todos anuncian Apple Wallet y Google Wallet (aquí todavía no se puede anunciar: falta probar el pase en teléfonos reales). Lo que no vi en ninguno: **Juega y gana** y el mensaje «sabes quién dejó de venir».

## 2. Dónde está el cuello de botella

No es atraer. Con $554 llegaron 604 visitas y no hay clubes atribuibles: el problema probado está en **convertir** (visita → club creado) y, sin datos todavía, en **activar** (club creado → primer sello → pago). Comprar más visitas sin arreglar eso repite el resultado.

## 3. Propuesta de cliente objetivo (hipótesis)

**Quién decide:** el dueño que atiende su propio negocio. Un local, máximo dos. Decide solo y $269 no pasa por nadie más.

**Señales de que sí es:**
- Vive de clientes que regresan y los reconoce de cara, pero no tiene su nombre ni su celular.
- Ya usa o usó tarjeta de cartón, o regala «el décimo gratis» de palabra.
- Lleva el Instagram o el WhatsApp del negocio él mismo.
- Siente competencia nueva cerca (otra cafetería, otra barbería en la misma calle).

**Señales de que no es (no gastar aquí):**
- Cadenas con sistema de punto de venta que esperan integración: el producto no la tiene y está prohibido prometerla.
- Negocios de compra única o muy espaciada (más de 6 semanas entre visitas).
- Quien quiere dominio propio y diseño a la medida: eso es Plan Privada y se vende en persona, no con anuncios.

**Dos segmentos candidatos:**

| | A. Cafeterías, panaderías, reposterías | B. Barberías, salones, uñas |
|---|---|---|
| Frecuencia de visita | Varias veces por semana | Cada 2 a 5 semanas |
| ¿Ve valor dentro de la prueba de 7 días? | Sí: un cliente puede juntar 2 o 3 sellos | Difícil: casi ningún cliente vuelve en 7 días |
| Tarjeta de cartón hoy | Muy común: el mensaje «pásala al celular» se entiende solo | Menos común |
| Juega y gana | Encaja (cliente que pasa diario) | Encaja como motivo para volver antes |
| Material listo | Demo `/cafe-demo`; falta reel con cafetería | Demo `/barberia-demo`; 2 reels hechos |
| Antecedente | Sin pauta previa | 604 visitas sin clubes (medición apagada) |

**Recomendación:** empezar con **A (cafeterías y panaderías) como segmento principal** y dejar B como variante de prueba. Razón: con una prueba de 7 días, solo un negocio de visita frecuente alcanza a ver funcionar el programa antes de que le llegue el cobro. Alternativa descartada: seguir solo con belleza porque ya hay reels; es más barato de producir, pero es el segmento donde la oferta actual menos alcanza a demostrarse.

**Geografía (recomendación):** estado de Veracruz (Xalapa, Veracruz–Boca del Río, Córdoba–Orizaba, Coatzacoalcos). El pie del sitio dice «Xalapa, Veracruz», la cercanía da confianza y permite visitar a los primeros clientes para conseguir casos reales. Solo Xalapa deja un público demasiado chico para que Meta aprenda; nacional pone a competir $4,000 contra ocho servicios en CDMX, Guadalajara y Monterrey.

**Mensaje por objeción** (del kit de venta, `LoyaltyProgram-WL/docs/09`):

| Lo que piensa el dueño | Lo que le decimos |
|---|---|
| «Mis clientes no van a descargar nada» | Escanean el código del mostrador y ya tienen su tarjeta. Sin app. |
| «Mi personal no le va a entender» | Sellar una visita toma 5 segundos. |
| «Ya tengo tarjeta de cartón» | El cartón se pierde; la del celular no. Y ahora sabes quién dejó de venir. |
| «¿Cuánto cuesta?» | $269 al mes con IVA. 7 días gratis, sin tarjeta bancaria. |

## 4. Lo que solo Jano puede aclarar
1. ¿«Coffee by JP» es un negocio real? Si lo es, es el primer candidato a caso real.
2. ¿Quién contesta el WhatsApp +52 222 255 1373 y en qué horario? Sin eso no se manda pauta a WhatsApp.
3. ¿Hay negocios conocidos en Xalapa a los que se les pueda ofrecer en persona? Los primeros 3 a 5 clubes reales valen más que cualquier anuncio: hoy no existe ni un testimonio y no se inventan.
4. Lo que no quieres que se diga o se prometa (campo «Lo que el dueño no quiere» de la ficha, vacío).

## 5. Decisiones de Jano (2026-11-30)
- **Segmento:** amplio. Entran cafeterías y panaderías, y además heladerías, paleterías, barberías, salones, depilación y wellness como pilates «y demás». Para producir y medir se agrupan en dos familias: **alimentos y bebidas de visita frecuente** y **belleza y bienestar**.
- **Geografía:** estados de Veracruz y Puebla.
- **Prueba gratis:** 15 días (hoy el sitio dice 7; ver pedidos de producto en la campaña).
- **«Coffee by JP»** es un negocio de prueba: no hay ningún club de un negocio real. Línea base confirmada: 0 clubes reales, 0 de pago.
- **WhatsApp de contacto:** +52 228 362 0264, lo atiende Jano.
- Consecuencia para el producto: el asistente de alta no tiene heladería, paletería, depilación ni pilates como opción (caen en «Otro negocio»).
