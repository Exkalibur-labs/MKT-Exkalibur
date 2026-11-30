# Ficha de marketing — Club Lealtad
Actualizada: 2026-11-30 · Estado: activa (sin pauta corriendo)

> Fuentes de esta ficha: carpeta local `LoyaltyProgram-WL` (docs 08 y 09, `club-lealtad-redes/`, `marketing/`), sitio club-lealtad.com (leído el 2026-11-29) y EPMS. Lo que no salió de ahí queda como **pendiente**. La copia local del repo `loyalty-wl` tiene su último commit del 16 nov: lo que diga sobre producción hay que confirmarlo.

## Identidad
- Slug: `club-lealtad`
- Tipo: empresa propia
- Modo: 1 propia
- Giro: programa de lealtad digital de marca blanca (tarjeta de sellos en el celular) para negocios de visita repetida: cafeterías, barberías, uñas, panaderías (los que nombra el sitio)
- Tipo de embudo (taxonomía del playbook): `saas-prueba-gratis` (anuncio u orgánico → sitio → crea su club en `/empezar` → prueba de 7 días → pago). Validado por Jano el 2026-11-29
- Cliente y proyecto en EPMS: proyecto interno «Club Lealtad» (creado el 2026-11-29 por instrucción de Jano, etapa Implementación). Antecedente: «Lapana · programa de lealtad (cafeterías)» es un proyecto de cliente con otro repo; sus datos no se usan aquí
- Pedidos de Software: sin tareas para Beto (Jano, 2026-11-29). Los cambios en `loyalty-wl` los ejecuta Jano en el proyecto de club-lealtad con un prompt que escribe este agente; este agente no toca ese repo (Jano, 2026-11-30)
- Entorno de demostración: `/barberia-demo` y `/cafe-demo`. Juega y gana sin activar; un sello por tarjeta al día

## Oferta (hechos, sitio al 2026-11-29)
- Plan Lite: $269 al mes o $2,699 al año, con IVA. Prueba de 7 días gratis
- Plan Privada: sin precio publicado (dominio propio, diseño a la medida; se vende como proyecto)
- Llamado principal del sitio: «Crea tu club gratis» → `/empezar`
- Juega y gana (servicio adicional): gratis en la prueba; después $299 al mes o $2,999 al año, además del plan
- Clubes de demostración públicos con datos ficticios: `/cafe-demo` (Café El Buentueste) y `/barberia-demo` (Barbería Don Filo)
- Pie del sitio: «Un servicio de Exkalibur Consulting · Xalapa, Veracruz»

## Activos y accesos
| Activo | ID o URL | A nombre de | Rol de Exkalibur | Estado |
|---|---|---|---|---|
| Página de Facebook | «Club-lealtad» · activo 1536582459529838 | Portfolio Club-lealtad | Sesión de Jano | 1 seguidor. Foto de perfil con la identidad retirada «Tarjeta negra» |
| Instagram | @club.lealtad | Portfolio Club-lealtad | Sesión de Jano | 11 publicaciones, 21 seguidores, 25 seguidos (2026-11-29). Todo el feed y la foto de perfil usan la identidad retirada «Tarjeta negra»; la bio solo tiene el enlace a `/empezar` |
| Cuenta publicitaria de Meta | «club-lealtad anuncios» · 972192252342592 · portfolio comercial «Club-lealtad» (1490708229790261) | Exkalibur (portfolio de Jano) | El agente entra con la sesión de Jano en Chrome | Activa. Una campaña histórica, apagada (ver «Historia de pauta») |
| Píxel / dataset | «club-lealtad web» · 1440053817786058 | Portfolio Club-lealtad | — | **Encendido el 2026-11-29** por instrucción de Jano: variable `NEXT_PUBLIC_META_PIXEL_ID` en Vercel (producción) y sitio vuelto a publicar; el sitio ya carga el píxel y el aviso de privacidad muestra la versión «con medición de Meta». Pendiente: confirmar la llegada de eventos en el Administrador de eventos y configurar la API de conversiones |
| WhatsApp Business (número, cuenta) | **+52 228 362 0264** (decisión de Jano, 2026-11-30; lo atiende él) | Jano | — | El sitio todavía muestra el anterior (+52 222 255 1373). Variable `WL_CONTACTO_WHATSAPP` guardada en Vercel el 2026-11-30; falta volver a publicar y verificar. Pendiente confirmar si es cuenta Business |
| Perfil de Negocio de Google | no aplica | — | — | Servicio en línea, sin local propio |
| Search Console | propiedad `https://club-lealtad.com` | alejandro.ortiz@exkalibur.mx | Dueño | Agregada el 2026-11-30; **sin verificar** hasta publicar la etiqueta en el sitio |
| Cuenta de Google Ads | pendiente | — | — | pendiente |
| GA4 | pendiente | alejandro.ortiz@exkalibur.mx (por crear) | — | Esa cuenta de Google no tiene Analytics; la crea Jano (pide aceptar términos). No usar la cuenta de Analytics de MacAuto |
| TikTok (opcional) | — | — | — | No activo |
| Sitio / landing | https://club-lealtad.com (`/empezar`, `/planes`, `/como-funciona`, `/gamificacion`, `/negocios`) | Exkalibur | Dueño | En vivo e indexable (`index, follow`, verificado 2026-11-29). Sin GA4 ni otra analítica cargada |

## Pago y límites
- Quién paga la pauta: Exkalibur
- Límite de gasto en plataforma: sí · MX$1,000 por mes (periodo 1–30 nov; gastado MX$553.91) · quién lo configuró y fecha: pendiente · **Para el presupuesto aprobado de $4,000 hay que subirlo a $4,000; lo hace Jano**
- Meta además fija un límite diario propio de MX$1,574.46

## Objetivos y medición
- Objetivo de negocio: que más negocios paguen su club (clubes que pasan a plan de pago). Aprobado por Jano el 2026-11-29
- Métrica principal: clubes que pasan a plan de pago · estado: aprobada · aprobada por Jano el: 2026-11-29
- Fuente del resultado de negocio: base de datos de la app en Neon, proyecto `loyalty-wl-dev` (tablas `tenant`, `loyalty_accrual`, `platform_payment`) · estado: existe y el agente la lee (2026-11-30). Pendiente: guardar en el club el origen de la visita (UTM) para atribuir por anuncio (tarea EPMS #195)
- Línea base (valor, periodo, fuente): 0 clubes de pago al 2026-11-30 (Neon). 6 clubes en la base: 2 de demostración, 3 con nombre de prueba interna y «Coffee by JP», que Jano confirmó como negocio de prueba: 0 clubes de negocios reales
- Meta (valor, fecha): pendiente
- Métricas diagnósticas: visitas a `/empezar` → clubes creados (prueba iniciada) → clubes con primer sello → clubes de pago; costo por club creado
- Paquete de medición de plataforma: [~] píxel encendido; falta confirmar eventos [ ] API de conversiones [ ] UTMs (hay enlaces de perfil con UTM que no siguen el Anexo J) [ ] conversiones Google / GA4 [ ] medición WhatsApp

## Presupuesto
- Total mensual aprobado (nivel 0): $4,000 MXN (Jano, 2026-11-29)
- Reparto por canal aprobado (nivel 1): 100% Meta, máximo $4,000 (de ahí $600 de bolsa de pruebas). Aprobado por Jano el 2026-11-29
- Bolsa de pruebas: 15% ($600)
- Última aprobación: 2026-11-29 (niveles 0 y 1)

## Canales
- Facebook e Instagram: sí
- WhatsApp destino de anuncios: por decidir (los textos de redes plantean dos caminos: conversar por WhatsApp o registro directo en `/empezar`)
- WhatsApp mensajes de marketing: no · base con consentimiento: no hay registro
- Perfil de Negocio y Google Ads: sí (pendiente de alta)
- TikTok: no

## Contenido
- Producción: este agente
- Frecuencia orgánica: pendiente
- Prioridad de contenido (Jano, 2026-11-29): videos cortos en formato celular con los flujos reales de la app; ver `reels/guiones.md`
- Mensaje principal: «Gánate la lealtad de tus clientes» (Jano, 2026-11-29)
- Voz y tono: ver kit-marca.md
- Inventario anterior (en `LoyaltyProgram-WL`): 43 piezas «Tarjeta negra», pack de perfiles y piezas de la identidad mandarina. **No se publica:** Jano lo detuvo por el cambio de identidad; no coincide con el sitio actual

## Gobierno
- Nivel de aprobación: A · desde: 2026-11-29
- Tasa de rechazo, últimas 4 semanas: sin datos
- Requiere visto bueno del cliente (clientes): no aplica (empresa propia)
- Temas sensibles de esta marca:
  - Precio y prueba gratis: toda pieza que los mencione es de alto riesgo y debe coincidir con el sitio
  - Apple Wallet y Google Wallet: no anunciar hasta probar el pase en un iPhone y un Android reales
  - No prometer conexión con el punto de venta
  - Negocios, nombres y cifras de las piezas son ejemplos y deben ir marcados como tales

## Contexto
- Lo que el dueño no quiere: nada por ahora (Jano, 2026-11-30)
- Qué ya intentaron y resultado: ver «Historia de pauta»
- Temporadas clave: pendiente

## Historia de pauta (hecho, Administrador de anuncios, 1 sep – 29 nov 2026)
- Campaña «Prueba 1 - Dueños Veracruz - Belleza», apagada. Resultado optimizado: visitas a la página de destino
- 604 visitas a la página · alcance 4,072 · gasto MX$553.91 · $0.92 por visita · CPM $101.13 · CTR (todos) 13.57% · CPC (todos) $0.75
- No se sabe cuántas de esas visitas crearon un club: el píxel estaba apagado. Se responderá con la fuente de negocio (tarea EPMS #195)

## Cliente objetivo y campaña
- Cliente objetivo: `diagnostico/cliente-objetivo.md`, decidido por Jano el 2026-11-30: dos familias de giros (alimentos y bebidas de visita frecuente; belleza y bienestar), en Veracruz y Puebla
- Prueba gratis: **15 días** (decisión de Jano, 2026-11-30). El sitio aún dice 7: ninguna pieza menciona la duración hasta que el sitio cambie
- Google: Search Console y GA4 aprobados; prueba de Búsqueda de $1,000 en la Fase 2 (ese mes: Meta $3,000 / Google $1,000)
- Perfiles: Jano autorizó cambiar foto, portada y bio y archivar las 11 publicaciones anteriores
- Campaña de adquisición de diciembre: propuesta en `campanas/2026-12-adquisicion.md`; nada creado en plataformas

## Riesgos y pendientes
1. **Medición a medias:** el píxel ya está encendido, pero falta confirmar que los eventos del embudo llegan y configurar la API de conversiones (tarea EPMS #193). No se lanza pauta nueva hasta confirmarlo
2. **Límite de gasto de la cuenta en $1,000:** Jano autorizó al agente a subirlo a $4,000 (excepción puntual a la regla 11), pero Meta pidió confirmar identidad con Google y el agente no completa verificaciones de identidad. Lo sube Jano (tarea EPMS #194)
3. **Marca difícil de registrar:** «club» y «lealtad» son palabras comunes. Requiere criterio legal (IMPI); lo decide Jano
4. Facebook e Instagram muestran la identidad retirada: hay que cambiar foto de perfil, portada y bio, y decidir qué se hace con las 11 publicaciones (archivar o dejar). Requiere decisión de Jano
5. Wallet: el sitio ya muestra Apple Wallet y Google Wallet; antes de anunciarlo en piezas, probar el pase en un iPhone y un Android reales
6. Grabación de reels: los flujos de caja y de dueño piden iniciar sesión; el agente no escribe contraseñas, la sesión la abre Jano
7. La copia local de `loyalty-wl` está atrasada respecto a producción y tiene cambios sin confirmar de identidades anteriores
8. **Prueba gratis de 7 días:** es la más corta entre los competidores vistos (7 a 60 días). Decisión de precio de Jano
9. **Sin casos reales:** no hay ningún club de un negocio real confirmado; no hay testimonios que usar
