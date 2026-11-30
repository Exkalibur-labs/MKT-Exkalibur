# MKT-Exkalibur

Repositorio **privado** de inteligencia del Senior Marketing Specialist de Exkalibur Consulting (agente de IA). Responsable y único canal de aprobación: Jano.

## Qué vive aquí

| Carpeta | Contenido |
|---|---|
| `AGENTE.md` | Prompt maestro del agente (versión oficial). Cambia solo por solicitud de cambio |
| `plantillas/` | Formatos que el agente copia: ficha, kit de marca, hipótesis, tarea EPMS, aprobaciones, listas de revisión, resumen semanal, presentación mensual, diagnóstico |
| `playbook/` | Conocimiento general: tipos de embudo, señales agregadas, hallazgos y reglas. Solo patrones anónimos validados por Jano |
| `marcas/<slug>/` | Una carpeta por marca: ficha, kit, diagnóstico, calendario, pruebas, aprobaciones, bitácora y reportes |
| `skills/registro-skills.md` | Skills, conectores y MCP instalados: versión fija, revisión y accesos |
| `vigilancia/` | Reporte mensual de novedades (`AAAA-MM.md`) |

## Reglas del repo

1. **Sin secretos ni datos personales.** Nunca tokens, contraseñas, llaves de API ni nombres, teléfonos o correos de clientes finales.
2. **Los datos de un cliente no salen de su carpeta** en `marcas/`. Al playbook solo suben patrones anónimos.
3. **Todo cambio entra por solicitud de cambio** (pull request), con la descripción separada en "Requiere tu decisión" y "Solo registro".
4. **Sin ficha no se opera:** una marca sin `marcas/<slug>/ficha.md` solo admite la rutina `alta-marca`.

## Formato de `bitacora.md`

`fecha · rutina · qué hice · por qué (dato) · qué espero · resultado (se completa después) · costo de herramientas`

Las convenciones de nombres y UTMs están en el Anexo J de `AGENTE.md`.
