# Campaña de adquisición — Club Lealtad · diciembre 2026
Estado: **decisiones tomadas por Jano el 2026-11-30; nada creado en las plataformas** (bloqueos en la sección 10)
Depende de: `diagnostico/cliente-objetivo.md` · Prueba asociada: `pruebas/club-lealtad-20261130-01.md`

## 1. Qué busca
- Objetivo de negocio (aprobado): clubes que pasan a plan de pago.
- Línea base: **0 clubes de pago** (Neon, 2026-11-30).
- Objetivo de esta campaña: conseguir los primeros clubes creados por dueños reales y saber **qué giro y qué mensaje los traen**, antes de escalar.
- Métrica de decisión del mes: clubes creados (`StartTrial`) y clubes con primer sello, leídos de la base de la app. Clubes de pago se reporta, pero en un mes no habrá volumen para decidir con ella.

## 2. Cadena
Objetivo → conversión · Público → dueños de negocios de visita repetida en Veracruz y Puebla, en dos familias: alimentos y bebidas (cafeterías, panaderías, heladerías, paleterías) y belleza y bienestar (barberías, salones, depilación, pilates) · Mensaje → «Gánate la lealtad de tus clientes»: la tarjeta de sellos de tu negocio en su celular, sin app · Formato → reel de flujo real de la app + imagen con oferta · Llamado → «Crea tu club gratis» · Métrica → club creado.

## 3. Estructura en Meta (se crea en pausa)
- Campaña: `club-lealtad|meta|ventas|duenos-ver-pue|202612`
- Objetivo de Meta: **Ventas**, conversión en sitio web, optimizada al evento `StartTrial` (club creado). La campaña anterior optimizó a visitas y compró visitas, no clubes.
- **Un solo conjunto de anuncios.** Con $4,000 al mes no alcanza para repartir en varios: cada conjunto necesita decenas de conversiones por semana para que Meta aprenda.
- Público: estados de Veracruz y Puebla, 24 a 55 años, público Advantage+ con sugerencias (administradores de páginas de negocio, dueños de pequeñas empresas, intereses de cafetería, panadería, barbería).
- Ubicaciones: automáticas (pesan Reels, historias y feed).
- Destino, con UTMs del Anexo J: los anuncios de barbería van a `club-lealtad.com/belleza` (existe, verificado el 2026-11-30: «Que tu cliente vuelva contigo, no con otro»). **No existe una página equivalente para cafeterías**: hay que crearla antes de lanzar; mientras tanto esos anuncios irían a `/empezar`, lo que ensucia la comparación entre giros.
- Regla de respaldo: si a los 7 días hay menos de 10 `StartTrial`, cambiar la optimización a `Lead` (asistente enviado) para darle volumen al aprendizaje.

### Anuncios (4, todos de alto riesgo: aprobación individual de Jano)
| ID | Giro | Formato | Idea | Estado |
|---|---|---|---|---|
| club-lealtad-20261130-01 | Barbería | Reel | Un cliente se une: escanea, se registra, ve su tarjeta | Hecho (v2), falta aprobación como anuncio |
| club-lealtad-20261130-02 | Barbería | Reel | Juega y gana: el cliente gana un cupón y vuelve | Hecho (v1), falta aprobación como anuncio |
| club-lealtad-20261201-01 | Cafetería | Reel | «La tarjeta de cartón se pierde. La del celular no.» Mismo flujo en Café El Buentueste | Por producir |
| club-lealtad-20261201-02 | Cafetería | Imagen 4:5 | Tarjeta del café en un celular + «$269 al mes con IVA · 15 días gratis, sin tarjeta bancaria» (solo cuando el sitio ya diga 15) | Por producir. Lleva precio: debe coincidir con el sitio |

## 4. Presupuesto de diciembre (dentro de lo aprobado: $4,000, 100% Meta)
- Pauta principal: $3,400 (≈ $110 diarios). Bolsa de pruebas: $600.
- Hoy el límite de la cuenta es $1,000 al mes. Mientras Jano no lo suba (EPMS #194), el mes entero queda topado en $1,000.

### Tres escenarios para $4,000 (supuestos, no datos: no hay historial de conversión)
| | Conservador | Base | Agresivo |
|---|---|---|---|
| Costo por visita útil | $10 | $6 | $4 |
| Visita → club creado | 2% | 4% | 6% |
| Club creado → primer sello | 30% | 40% | 50% |
| Con sello → paga | 20% | 30% | 40% |
| Clubes creados | 8 | 27 | 60 |
| Clubes de pago | menos de 1 | 3 | 12 |
| Costo por club de pago | — | ≈ $1,250 | ≈ $330 |

Lectura para decidir: un club paga $269 al mes ($232 sin IVA). En el escenario base, recuperar el costo de traerlo toma más de 5 meses. La pauta por sí sola es una forma cara de crecer a este precio; por eso el plan incluye vías sin pauta (sección 7).

## 5. Reglas escritas antes de gastar
- Tras $1,000 gastados y **0 clubes creados**: pausar y revisar página y oferta, no el anuncio.
- Costo por club creado arriba de $300 durante 7 días: pausar el anuncio más caro y pasar su gasto al mejor.
- Clubes creados pero ninguno con primer sello a los 5 días: el problema es la activación; se detiene el crecimiento de gasto y se trabaja el acompañamiento de la prueba.
- Gasto o costo por resultado 50% arriba del promedio de 7 días: pauso primero y aviso después.

## 6. Fases (sin fechas hasta que Jano dé el arranque)
- **Fase 0 · Desbloqueo.** Confirmar eventos del píxel y API de conversiones (#193); límite de gasto en $4,000 (#194, Jano); perfiles de Facebook e Instagram con la identidad vigente; 6 a 9 publicaciones nuevas para que el dueño que visite el perfil vea una marca viva; producir los 2 anuncios de cafetería.
- **Fase 1 · Aprender (2 semanas de pauta).** Los 4 anuncios en un conjunto. Lectura semanal por giro y por anuncio contra la base de la app.
- **Fase 2 · Decidir.** Con el giro ganador: más piezas de ese giro, y decisión sobre Google (sección 8) y sobre la duración de la prueba gratis.

## 7. Adquisición sin pauta (recomendada en paralelo)
1. **Primeros 3 a 5 clubes reales en Xalapa, en persona.** Hoy no hay ni un caso ni un testimonio, y no se inventan. Un café real con su tarjeta funcionando es el mejor anuncio posible.
2. **Negocios de MANDAKI** que ya tienen clientes que repiten (el kit de venta ya lo plantea).
3. **Página por giro en el sitio** («programa de lealtad para cafeterías», etc.): la competencia ya las tiene y son las que aparecen en Google.

## 8. Google
- **Ahora, sin costo:** Search Console y GA4 en el sitio. Hoy el sitio no tiene analítica propia y no sabemos por qué búsquedas aparece.
- **Perfil de Negocio de Google:** no lo recomiendo; es para negocios con local o zona de servicio, y este es un servicio en línea.
- **Google Ads (Búsqueda):** sí tiene sentido para este producto: quien busca «tarjeta de sellos digital» ya quiere comprar. Propuesta: prueba de $1,000 en la Fase 2 con palabras de intención directa. Requiere: cambiar el reparto aprobado (hoy 100% Meta), que una persona abra la cuenta y ponga método de pago y límite, y configurar conversiones. No lo propongo para el arranque porque partir $4,000 en dos canales deja a los dos sin datos.

## 9. Decisiones de Jano (2026-11-30)
1. Segmento: amplio, en dos familias (alimentos y bebidas de visita frecuente; belleza y bienestar). Incluye heladerías, paleterías, depilación y pilates.
2. Geografía: estados de Veracruz y Puebla.
3. Prueba gratis: 15 días.
4. Google: sí. Search Console y GA4 ahora; prueba de Búsqueda de $1,000 en la Fase 2 (ese mes el reparto queda Meta $3,000 / Google $1,000).
5. Perfiles: autorizado cambiar foto, portada y bio y archivar las 11 publicaciones anteriores. Se hace todo junto, cuando Jano apruebe las piezas nuevas, para no dejar el perfil vacío.
6. WhatsApp de contacto: +52 228 362 0264, atendido por Jano.

## 10. Bloqueos al 2026-11-30
| Qué | Estado | Quién |
|---|---|---|
| Límite de gasto de la cuenta en $4,000 | Meta pide confirmar identidad con Google solo para abrir Facturación; el agente no completa verificaciones de identidad | Jano (EPMS #194) |
| Número de WhatsApp en el sitio | Variable `WL_CONTACTO_WHATSAPP=522283620264` guardada en Vercel (producción). **No está en vivo:** falta volver a publicar y confirmar que el código de producción la lee (el número anterior no venía de una variable) | Volver a publicar: Jano, o el agente con permiso |
| Prueba de 15 días en el sitio y en la app | Cambio de código en `loyalty-wl`. Prompt listo: `prompt-cambios-producto.md` | Jano, en el proyecto de club-lealtad |
| Página de entrada para alimentos y bebidas (equivalente a `/belleza`) y giros nuevos en el asistente | Igual: cambio de código | Jano, en el proyecto de club-lealtad (mismo prompt) |
| GA4 en el sitio y guardar el UTM en cada club | Igual: cambio de código | Jano, en el proyecto de club-lealtad (mismo prompt) |
| Confirmar eventos del píxel y API de conversiones | Pendiente (EPMS #193) | Agente |
| Search Console | Propiedad agregada, sin verificar; la etiqueta va en el prompt de producto | Jano publica; el agente verifica |
| GA4 | Falta crear la cuenta de Analytics de Exkalibur (aceptar términos) y pasar el ID de medición | Jano |
