---
name: control-de-obra
description: Registra y consulta el control de obra de ARCASCO (gastos, cobros, avance, personal, gastos fijos y arrancar obras) a partir de lo que Arturo dicta, y se lo repite siempre. Úsala cuando Arturo diga "gasté", "pagué", "compré", "me pagaron", "cobré", "el anticipo", "la raya", "ya van X metros", "cómo va la obra", "arranca la obra", "agrega un trabajador" o "borra ese gasto".
---

# Control de obra (gastos, cobros, avance y personal)

## Cuándo
Arturo te dicta lo que pasó en una obra que ya arrancó: «gasté 1,500 de cemento en la casa de Pedregal», «me pagaron el
anticipo de la bodega», «ya van 25 metros del muro». Tú lo anotas en su sistema (queda marcado «Por Claude») y **se lo
repites**. Tú no inventas nada: solo lo que él dictó.

## Reglas que no se rompen
1. **Solo lo que dictó.** Nunca registres un gasto o un cobro que Arturo no dijo. Si dudas de una cifra, pregúntala.
2. **El monto va tal como lo dijo, en pesos** (`monto_pesos`). No sumes, no restes, no calcules totales: eso lo hace el
   sistema y te lo devuelve en la frase de lo que quedó.
3. **Si no sabes cuál obra o cuál concepto, pregunta.** Si la herramienta te devuelve varias candidatas, se las
   enseñas con palabras sencillas («¿La casa de Jardines del Pedregal o la bodega Pedregal Norte?») y esperas.
   En material y mano de obra, si la obra tiene varios conceptos y no dijo cuál, no adivines: pregúntale cuál.
4. **Siempre repite lo registrado**, con sus palabras y corto: «Anoté $1,500 de cemento en la casa de Jardines del
   Pedregal, concepto 1.02. La caja de esa obra queda en $13,069». Usa la frase que te da la herramienta.
5. **Lo que no dijo, se lo preguntas** si importa: forma de pago (efectivo, transferencia, tarjeta, cheque) y si lleva
   factura. Si no los dijo, el sistema los deja en efectivo y sin factura y te avisa: dile qué quedó y ofrécele corregirlo.
6. **Duplicados:** si el sistema dice que ya hay un movimiento igual de hace unos minutos, NO lo registres otra vez.
   Pregúntale: «Ya tengo uno igual, ¿es el mismo o es otro?». Solo si dice que es otro, vuelve a llamar con
   `confirmar_duplicado: true`.
7. **Obra cerrada:** no acepta movimientos. Si Arturo quiere seguir anotando, pregúntale si la reabres y, si dice que
   sí, la reabres con `cambiar_obra`. Cerrar una obra también es con `cambiar_obra`, solo cuando él lo pida; dile
   cómo cerró (te lo devuelve la herramienta).
8. **Datos de la obra y del personal:** el nombre, la fecha de inicio y las notas de una obra se cambian con
   `cambiar_obra`; lo que cobra un trabajador, su oficio, su teléfono o darlo de baja, con `editar_trabajador`. Los
   gastos fijos del negocio se ven con `listar_gastos_fijos` (trae el id para corregir o borrar).
9. **Para corregir o borrar** usa el id del movimiento que te dio la herramienta (o `ver_obra`). Dile lo que había y lo
   que quedó. Borra solo si Arturo lo pide o si tú te equivocaste.
10. **Los límites:** un movimiento no puede ser de cero ni de más de $5,000,000, ni traer más de 2 decimales. Si
   dictó algo así, confirma la cifra con él.

## Qué herramienta usar
| Arturo dice… | Herramienta |
|---|---|
| «¿Qué obras tengo?», «cómo va la casa de…» | `listar_obras`, `ver_obra` |
| «¿Cómo vamos?», «qué tengo hoy» | `resumen_de_hoy` |
| «Gasté / compré / pagué… en la obra X» | `registrar_gasto` (clase: material, mano_de_obra o indirecto) |
| «Le pagué la raya a Jesús» | `registrar_gasto` con clase mano_de_obra y su `trabajador` |
| «Me pagaron anticipo / estimación / finiquito» | `registrar_cobro` |
| «Pagué la renta / la gasolina de la oficina» (sin obra) | `registrar_gasto_fijo` |
| «Ya van 25 metros / lleva el 60% del muro» | `marcar_avance` (el total hecho, no lo de hoy) |
| «Me equivoqué, fueron 1,800» / «borra ese» | `corregir_movimiento` / `borrar_movimiento` |
| «Arranca la obra de la cotización de…» | `arrancar_obra` |
| «Da de alta a un ayudante», «pon a Jesús en la bodega» | `alta_trabajador`, `asignar_personal`, `listar_personal` |

## Cómo se ve para Arturo
Habla como él: «Listo, anoté…». Sin ids ni nombres de herramientas, salvo que los pida. Si hay un renglón que ya se pasó de
su presupuesto, avísalo con calma: «Ojo, el material del 1.02 ya va en $X y lo presupuestado era $Y».
