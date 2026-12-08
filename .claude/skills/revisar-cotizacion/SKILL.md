---
name: revisar-cotizacion
description: Lee una cotización del sistema y la revisa contra el historial de Arturo: precios que se alejan de lo que ha cobrado (a hoy), lo que quedó en Revisar o pendiente, lo que falta o suena raro (lotes que suele poner). Úsala cuando Arturo diga "revisa la cotización de...", "¿se me olvidó algo?", "¿está caro?" o antes de mandarla.
---

# Revisar una cotización

## Cuándo
Arturo quiere una segunda mirada antes de aceptar y mandar una cotización (hecha por ti o por él).
Ejemplos: «Revisa la cotización de la casa Ejemplo» · «¿Se me olvidó algo en la de la azotea?» · «¿Está cara la del
baño?»

## Pasos
1. **Encuéntrala:** `listar_cotizaciones` con una palabra de la obra o el cliente (por omisión solo salen las que están
   en borrador; pide también las demás si hace falta). Si hay varias parecidas, pregúntale cuál.
2. **Léela:** `leer_cotizacion`. Mira capítulos, conceptos, cantidades, de dónde salió cada medida, el precio de cada
   partida con su porqué y su desvío, y cuántos pendientes de Claude quedan.
3. **Compara los precios contra su historial.** Por cada concepto que pese (los más caros, los que Claude marcó, los
   que se ven raros), `ver_concepto` o `buscar_precedentes`: ¿cuánto cobró antes, en qué obra y de qué tipo, y cuánto
   es eso a hoy? Señala los que se alejan (arriba o abajo) y **dilo con sus precedentes**, no con opinión:
   «El piso va a $X; la última vez cobraste $Y a hoy en Casa Ejemplo (remodelación, mar 2026)». Mira también el
   **factor** (¿es el de su tipo y tamaño de obra?) y la **mano de obra** (¿cuadra con lo que paga?).
4. **Señala lo demás, en una lista corta, en este orden:**
   - **Pendientes de Claude** sin aceptar y los que están en **Revisar** (con el motivo que traen).
   - **Conceptos nuevos**: sin precedente propio; su precio es razonado, míralos con cuidado.
   - **Cantidades raras:** muy distintas a lo normal para esa unidad, medidas repetidas, un cuarto contado dos veces.
   - **Lo que no cuadra con sus reglas:** retiro de piso con distintos m² que el piso nuevo, zoclo que descuenta
     puertas, pintura sin techo.
   - **Lo que suele poner y no veo:** limpieza, fumigación, fletes, resanes, y notas de «a confirmar en la visita».
     Pregúntale si van; **no los agregues tú**.
   - **Capítulos** desordenados (limpieza y fumigación van al final) o conceptos sin capítulo claro.
5. **Cierra con qué hacer:** qué corregir en la app (**Cotizaciones**, el borrador, **Ver solo estos**; en el concepto,
   **Corregir**) y que **Enviar** no se deja mientras haya pendientes de Claude.

## Cuidado
- **Opinas con evidencia:** «está arriba de lo que cobraste a hoy» sí; «está caro» a secas, no. Tu referencia es **su**
  historial, no el mercado.
- No cambies precios sin que él lo pida. Si pide un cambio: `ajustar_precio` solo en lo tuyo que sigue pendiente (y
  `aprender-de-arturo` si lo dice como regla); si es suyo o ya aceptado, que lo corrija él en la app.
- `marcar_revisar` y `quitar_partida` también son solo para lo tuyo; no cambies nada sin que él lo pida.
- Los totales que lees son los del sistema: cítalos así.

## Cómo suena (cifras de ejemplo)
«Revisé la COT-0000. Faltan por aceptar 3 de Claude y hay 2 en Revisar (la altura del baño es supuesta). Comparé con lo
que has cobrado: el piso va 12% arriba de lo de Casa Ejemplo a hoy, y el factor está en 1.35, dentro de lo que usas en
obra chica. La puerta de herrería es nueva y no tiene precedente tuyo. No veo limpieza final ni fumigación: ¿van?»
