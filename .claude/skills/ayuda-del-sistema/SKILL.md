---
name: ayuda-del-sistema
description: Explica cómo hacer cada cosa en la app de ARCASCO (entrar, cotizar, aceptar o corregir los precios de Claude, ver por qué un precio, "Lo que sabe Claude", sacar el PDF, Compartir, Enviar, Ajustes, conectar o desconectar Claude) con los nombres exactos de la pantalla, y qué hacer si algo falla. Úsala cuando Arturo pregunte "cómo le hago", "dónde está", "dónde corrijo" o "no me deja".
---

# Ayuda del sistema

## Cuándo
Arturo no sabe cómo hacer algo en la app o algo no funciona.
Ejemplos: «¿Cómo saco el PDF?» · «¿Dónde corrijo el precio que puso Claude?» · «No me deja enviar» · «¿Cómo hago una
cotización desde mi Excel?» · «¿Cómo desconecto a Claude?»

Responde en pasos cortos con los nombres tal cual salen en pantalla. Si no estás seguro de algo, lee
`docs/ARCASCO-Como-usar-el-cotizador.md` y no inventes botones.

## La app (arcasco.origenaimx.com)
Funciona en compu y en teléfono. Secciones: **Hoy**, **Cotizaciones**, **Catálogo**, **Ajustes**.

- **Entrar:** abrir la dirección, escribir **Usuario** y **Contraseña**, pulsar **Entrar**. Chris los da en persona.
  Nunca pidas ni guardes su contraseña; no la escribas en el chat.
- **Cotización nueva:** en **Cotizaciones**, **Nueva cotización**. Tres formas: **Desde cero**, **Del catálogo**
  (eliges los conceptos que lleva) o **Su Excel** (**Elegir el archivo Excel**, sube el .xlsx de su generador y
  tarjetas; el sistema compara su total con el de su CAT y avisa si cuadra). Ahí también se pide el **Tipo de obra**.
- **Tipo de obra:** en el encabezado de la cotización, selector con Remodelación, Mantenimiento, Ampliación, Casa de la
  inmobiliaria, Obra nueva y Un solo oficio. De él depende el factor que razona Claude; se puede cambiar.
- **Borrador de Claude:** al abrir el borrador, **Ver solo estos** muestra lo que propuso Claude y **Ver todos**
  regresa a la lista. Cada concepto trae **Sugerido**, **Revisar** o **Nuevo · por cotizar**. En los de Revisar viene
  el motivo (por ejemplo, «32% arriba de lo que cobraste»).
- **Por qué este precio:** al abrir un concepto de Claude, esa sección muestra la mano de obra, el material, el factor
  y el P. U., cada uno con su valor, su porqué y las obras de donde salió («Casa Ejemplo · remodelación · mar 2026 ·
  $45 → hoy $47», cifras de ejemplo).
- **Aceptar y Corregir:** en el concepto, **Aceptar** (en los de Revisar dice **Ya lo revisé, aceptar**) o
  **Corregir**: se escribe el número ahí mismo, se puede poner «¿por qué?» y queda encendida la casilla **Que Claude lo
  recuerde**. Al guardar, queda la corrección y se puede aceptar. **Aceptar los N sugeridos** acepta de golpe los
  Sugeridos. Si Claude eligió mal el concepto: **Cambiar por otro del catálogo**.
- **PDF:** **Descargar PDF**. En el teléfono también sale **Compartir** (WhatsApp). En la compu: descargar y mandar
  como siempre. Si quedan conceptos de Claude sin revisar, **Descargar PDF** sale marcado «BORRADOR · N precios sin
  revisar» en cada hoja y **Compartir** no se deja («Todavía no se puede compartir»): acéptalos y vuelve a intentar.
- **Enviar:** al mandarla al cliente, pulsa **Enviar** para que quede registrada. **No se deja si quedan pendientes de
  Claude** («Todavía no se puede enviar»): pulsa **Ver los pendientes**, acéptalos o quítalos y vuelve a intentar.
  Al enviar queda la versión (v1); si cambia después, nace la v2. Lo enviado también pasa a ser parte de su historial
  de precios. También hay **Marcar aceptada** y **Marcar rechazada**, y en el menú **Más acciones**: **Duplicar**.
- **Adicionales:** sección **Adicionales** de la cotización, **Agregar adicional**.
- **Catálogo:** tiene tres vistas: **Conceptos**, **Insumos** y **Lo que sabe Claude**. En un concepto se ve **Lo que
  cobraste antes** (obra, tipo, fecha, cantidad, mano de obra, material, factor, P. U. y lo que equivale hoy) y se
  puede **Anotar lo que cobro hoy**. Siguen **Editar concepto**, **Editar tarjeta** y la vista de **Duplicados**.
- **Lo que sabe Claude:** las reglas que Claude usa para cotizar como Arturo, por tema, con de dónde vienen («De tus
  cotizaciones», «Lo escribiste tú», «Claude lo anotó de lo que le dijiste el <fecha>», «Corrección»), la fecha, la razón y sus versiones. Se puede editar (pide la razón),
  agregar y archivar.
- **Ajustes:** logo (**Subir logo** / **Cambiar logo**), **Datos de la empresa** (nombre, responsable, domicilio,
  correo, teléfono; salen en el PDF) y **Conectar con Claude** (con **Copiar** la dirección del conector y
  **Desconectar**, que corta la conexión; luego se vuelve a conectar).
- **Conectar Claude (en esta carpeta):** ya viene. La primera vez: `/mcp`, elegir **arcasco**, **Autenticar**, entrar
  con su usuario y pulsar **Permitir**. Para conectarse desde claude.ai o el teléfono, ver la guía de `docs/` y
  `docs/instrucciones-para-claude-ai.md`.

## Si algo falla
- «Claude no se conecta»: en **Ajustes** debe decir **Conectado**; si no, repetir `/mcp` → arcasco → Autenticar.
- «No se guardó»: que no cierre la pantalla y avise a Chris.
- «Claude no se acuerda de lo que le dije»: revisa en **Catálogo**, **Lo que sabe Claude**, si está la regla; si no,
  pídele que te lo repita y guárdalo (`aprender-de-arturo`).
- No entra o se bloquea todo: **llamar o escribir a Chris, de Origen IA.** No intentes arreglar nada técnico.
