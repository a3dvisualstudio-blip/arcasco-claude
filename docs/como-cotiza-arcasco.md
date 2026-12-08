# Cómo cotiza ARCASCO

> Su método, en palabras de Arturo. Sirve para entender qué hace el sistema, cómo razona Claude el precio y para no
> estorbarle. **Los números de verdad (factores, mano de obra, tasas) no están aquí:** salen de las cotizaciones de
> Arturo y viven en `conocimiento/` y en el sistema. Los números de abajo son de ejemplo.

## El camino de una cotización
1. **Generador.** Por cada concepto, las medidas: dónde (cuarto, eje o tramo), largo, ancho, alto y piezas. La suma es
   la **cantidad** del concepto. Cada medida dice de dónde salió: AutoCAD, campo, foto u obra.
2. **Tarjeta.** Por cada concepto, la lista de materiales que lleva **una unidad** (por ejemplo, un m²): insumo, unidad,
   cuánto, **desperdicio** y precio a como lo vende el mostrador (con IVA). Al final suma la **herramienta menor**,
   que es un porcentaje **del material** (no de la mano de obra). El total es el **material por unidad**.
3. **Catálogo (CAT).** Por cada concepto: unidad, cantidad (del generador), material (de la tarjeta), **mano de obra
   por unidad** y el **factor**. El **precio unitario (P. U.)** sale de (material + mano de obra) × factor. El
   **importe** es P. U. × cantidad. Las sumas las hace el sistema, nunca Claude.
4. **Redondeo.** El P. U. se redondea hacia arriba según la cantidad y su criterio.

## Cómo piensa el precio (y cómo lo razona Claude)
Arturo no tiene una lista de precios fijos: cada obra se piensa de nuevo, con lo que ya cobró como guía. Claude hace lo
mismo, con **sus** cotizaciones como evidencia, y siempre dice por qué.

- **Mano de obra.** Es lo que le paga al trabajador **a destajo**, por unidad (por m², por ml, por pieza). Para un
  lote o lo que va por día, se piensa en **días de cuadrilla**: cuántos días de maestro y de ayudante, por lo que
  cobran al día.
- **Material.** La tarjeta del concepto **con los precios de hoy**. Si el último precio que tiene un insumo es viejo,
  se ajusta por fecha (los materiales suben) y se dice cuánto. Lleva desperdicio y herramienta menor. Si el cliente
  pone el material, el material va en cero y solo se cobra la instalación.
- **Factor.** Cubre indirectos (supervisión de Pato, gasolina) y la utilidad. Lo decide por obra **y** por concepto:
  cambia con el **tipo de obra** (remodelación, mantenimiento, ampliación, casa de la inmobiliaria, obra nueva, un
  solo oficio), con el **tamaño** (en obra chica sube; en obra grande baja) y con el concepto (lo subcontratado y los
  equipos llevan menos). Los rangos reales salen de sus cotizaciones y se ven en **Lo que sabe Claude**, tema factor.
- **Lotes.** Lo chico no se mide: se cobra completo. El precio del lote sale de la visita y de lotes parecidos de sus
  obras. A veces parte del precio que cobraría y despeja la mano de obra (ejemplo: precio de $2,500 ÷ factor 1.25, menos el material, da la mano de obra).
- **La fecha cuenta.** Un precio de hace ocho meses no es el de hoy. Claude lo lleva a hoy con lo que subieron sus
  propios precios y lo dice: «$45 en mar-2026 → $47 hoy (+4.4%)» (ejemplo).
- **Lo que Arturo dice, manda.** Si corrige un precio o anota lo que cobra hoy, eso pesa más que su historial.

## Cada número con su porqué
Claude no entrega un número solo. Cada uno trae **por qué** y **de qué obra salió** («como en Casa Ejemplo, mar 2026»).
Si se aleja mucho de lo que Arturo cobraba, o no hay un caso parecido, el concepto queda en **Revisar** con el motivo.
Arturo ve eso en **Por qué este precio**, y **acepta** o **corrige**. Nada sale al cliente sin que él lo acepte.

## Cómo mide (las reglas completas las trae el sistema cuando Claude empieza un borrador)
- Las cotas del plano mandan; los planos dicen «SIN ESCALA» y no se mide con regla.
- No descuenta puertas ni ventanas (ni en zoclo ni en muros).
- El retiro de piso lleva los mismos m² que el piso nuevo.
- Los perímetros los redondea al décimo; las áreas no.
- Las áreas grandes o irregulares salen de su AutoCAD.

## Lote y día
Lo chico no se mide: va por **lote** (cantidad 1), porque solo llegar a la obra ya cuesta. Dónde empieza lo
«chico» es criterio de Arturo. Lo que no se mide pero lleva trabajo (resanes, parches de yeso, filetes) va por
**día** de trabajo. En remodelación casi todo es lote y sale de la **visita**, no del plano.

## Material del cliente
Si el cliente pone el material (la tarja, el piso), **solo se cobra la instalación**. Ese material no entra al
presupuesto.

## IVA (doble a propósito)
El material ya lleva el IVA del mostrador, porque la ferretería no le vende sin IVA. Al final se suma el **IVA de
16%** si el cliente paga con factura. Si paga en efectivo sin factura, se quita el IVA final y el del material ya
quedó cubierto. En el sistema, esa opción se llama **IVA final**.

## Anticipo y pagos
Pide un **anticipo** y el resto cada semana según el avance. El porcentaje lo **sugiere el sistema** (material a costo +
60% de la mano de obra a costo, entre el total con IVA; va de 5% a 100%) y Arturo lo mueve en la app. Antes lo habitual
era 40% (entre 30 y 60% según la obra), pero eso es solo contexto: no lo cites como cifra. El porcentaje de cada
cotización está en la cotización: **se copia, no se calcula**.

## Vigencia
**20 días** desde la fecha de la cotización. Pasado ese plazo, hay que confirmar.

## Adicionales (extras)
Cada extra se cotiza aparte (en la sección **Adicionales**, con su propio total) y se pide la autorización al cliente
**antes** de hacerlo. Hasta que lo autorice, no entra al total de la cotización.

## Obra y capítulos
Una cotización son **capítulos** (por oficio o por área, en MAYÚSCULAS) y **conceptos** con clave (1.01, 1.02…).
Cada concepto trae sus **alcances** («incluye: …»). Puede haber conceptos **por cotizar** (sin precio, no suman) y
notas de lo que **no incluye**. Una cotización puede llevar varias casas. En obra chica, un solo capítulo «TRABAJOS».
El orden de la obra: retiros → instalaciones → albañilería → piso y zoclo → pintura e impermeabilización →
cancelería, puertas y herrería → muebles y accesorios → limpieza y fumigación al final.

## Lo que aprende el sistema
Cada cotización que Arturo **envía** pasa a ser parte de su historial. Cada vez que corrige un precio y dice por qué,
o cuenta una regla, queda guardado con su fecha y su razón en **Lo que sabe Claude**. Así el sistema se va
actualizando solo y Claude cotiza cada vez más como él.

## Lo que no cambia
Toda obra parte de una cotización. No hay obras «por administración». Pato ve todo. No cobra por cotizar.
