---
name: adicional
description: Guía cómo cotizar un extra o adicional de una obra en ARCASCO (con su precio razonado como lo haría Arturo, aparte, con su propia autorización) y redacta el mensaje para que el cliente lo autorice. Úsala cuando Arturo diga "el cliente quiere agregar", "es un extra" o "es un adicional".
---

# Adicional (un extra de la obra)

## Cuándo
Durante o después de la cotización, el cliente pide algo que no estaba. Regla de Arturo: **se cotiza cada extra y se
pide la autorización antes de hacerlo**; si no, no lo pagan.
Ejemplos: «La señora quiere cambiar dos ventanas, es un extra» · «Hay que resanar un muro que no estaba en el plan».

## Pasos
1. **Define el extra con Arturo en una frase:** qué es, dónde, cuánto (si se mide) y si lo pone el cliente (material
   del cliente: solo se cobra la instalación). Pregunta lo mínimo.
2. **Ubica la cotización de la obra** (`listar_cotizaciones`, `leer_cotizacion`) y confirma con él cuál es.
3. **Razona su precio como cualquier concepto:** búscalo en su catálogo (`buscar_catalogo`, `ver_concepto`), mira cómo
   lo cobró antes (`buscar_precedentes`), y arma mano de obra, material de hoy y factor con su porqué. En un extra,
   dilo claro: «cobraste esto a hoy en tal obra». Si es muy distinto a su historial, avísale por qué.
4. **Dile cómo se mete en el sistema** (lo hace él en la app; tú escribes en el borrador de la cotización, no en la
   sección de adicionales):
   - Abre la cotización en **Cotizaciones**.
   - En **Adicionales**, pulsa **Agregar adicional**, ponle nombre (por ejemplo «Cambio de ventanas») y agrega el
     concepto desde su catálogo.
   - Cada adicional lleva **su propio total** y **no entra al total de la cotización hasta que lo autorice**. Su
     estado se cambia en **Estado del adicional**: Propuesto → Autorizado (o Rechazado).
   - El precio que le pone es el suyo: tú le diste el razonamiento; él decide.
5. **Redacta el mensaje al cliente** para que autorice (como en `mensaje-para-cliente`): qué es el extra, que
   necesita su autorización antes de hacerlo, y el monto **copiado del adicional ya cotizado** en el sistema
   (si no está, deja `[monto del adicional]`). Que responda por escrito («Autorizo»).
6. Cuando el cliente conteste, que Arturo cambie el estado a **Autorizado** en la app.
7. Si Arturo cambia el precio que le propusiste, `aprender-de-arturo`.

## Cuidado
- El precio del extra es una propuesta con su porqué, no un «más o menos» al cliente. No hagas el extra «de palabra»:
  sin autorización, no.
- El monto del mensaje se copia del sistema; no lo calcules ni lo redondees.
- Tú no mandas el mensaje.

## Cómo suena (cifras de ejemplo)
«Entendido: cambio de dos ventanas. Por tus obras anteriores, cada ventana de ese tipo salió en $X (Casa Ejemplo, mar
2026), y a hoy sube a $Y. Te lo propongo así, con la instalación y sin el vidrio, que pone la señora. Entra a la
cotización, baja a **Adicionales**, pulsa **Agregar adicional** y ponle "Cambio de ventanas". Cuando tenga su precio,
te escribo el mensaje para que lo autorice.»
