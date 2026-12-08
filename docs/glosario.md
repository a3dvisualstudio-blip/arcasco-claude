# Glosario

## El oficio y su cotización
| Palabra | Qué es |
|---|---|
| **Generador** | Las medidas de un concepto, renglón por renglón (dónde, largo, ancho, alto, piezas). Su suma es la cantidad. |
| **Tarjeta** | La lista de materiales que lleva una unidad de un concepto (con desperdicio y herramienta menor). Da el material por unidad. |
| **Catálogo (CAT)** | Su lista de conceptos con unidad, material, mano de obra y factor. Es de Arturo, y es su **historial**: guarda lo que cobró cada vez, con obra, tipo de obra y fecha. |
| **Concepto** | Un trabajo cotizable («Suministro e instalación de zoclo…»), con su unidad y sus alcances. |
| **Capítulo** | Un grupo de conceptos por oficio o área (ALBAÑILERÍA, PISOS, PINTURA…). |
| **Clave** | El número del concepto en la cotización (1.01, 1.02…). |
| **P. U.** | Precio unitario: lo que se cobra por cada unidad. (material + MO) × factor, redondeado hacia arriba. |
| **MO** | Mano de obra por unidad; lo que se le paga al trabajador. Se piensa a destajo o en días de cuadrilla. |
| **Destajo** | Pago al trabajador por el trabajo hecho (por m², por ml, por pieza), no por día. |
| **Días de cuadrilla** | Los días de maestro y ayudante que lleva un trabajo, por lo que cobran al día. Así se piensa un lote. |
| **Factor** | Número que multiplica (material + MO) y cubre indirectos y utilidad. Cambia con el tipo y el tamaño de la obra y con el concepto. |
| **Herramienta menor** | Porcentaje del **material** que se suma en la tarjeta por desgaste de herramienta. |
| **Desperdicio** | Material extra que se considera por merma (pintura, cemento, block…). |
| **Importe** | P. U. × cantidad. Lo calcula el sistema. |
| **Lote** | Un conjunto de trabajo que se cobra completo, cantidad 1, sin medir. |
| **Día** | Concepto que se cobra por día de trabajo (resanes, parches, filetes). |
| **Medido** | Concepto que se calcula con medidas (m², ml, m³, piezas). |
| **Material del cliente** | Lo pone el cliente (piso, tarja): solo se cobra la instalación. |
| **Por cotizar** | Concepto sin precio todavía; no suma al total hasta que tenga uno. |
| **Adicional** | Un extra cotizado aparte; no suma al total hasta que el cliente lo autoriza. |
| **IVA final** | El 16% que se suma al final si el cliente paga con factura. |
| **Anticipo** | Parte del total que se paga al inicio (porcentaje que trae la cotización). |
| **Vigencia** | Los 20 días en que vale la cotización. |

## El precio de Claude
| Palabra | Qué es |
|---|---|
| **Tipo de obra** | Remodelación, mantenimiento, ampliación, casa de la inmobiliaria, obra nueva o un solo oficio. Junto con el tamaño, decide el factor. |
| **Tamaño de la obra** | Chica, mediana o grande (por el subtotal). |
| **Precedente** | Un caso de **sus** cotizaciones que apoya un precio: la obra, la fecha, el tipo de obra y lo que cobró. |
| **Historial** | Todo lo que ha cobrado: sus cotizaciones de antes y las que va enviando. Es la evidencia de Claude, no una lista de precios. |
| **A hoy** | Un precio viejo llevado a la fecha de hoy con lo que subieron sus propios precios. Siempre se dice cómo. |
| **Por qué este precio** | La sección de un concepto de Claude que muestra la MO, el material, el factor y el P. U., cada uno con su porqué y sus precedentes. |
| **Desvío** | Qué tanto se aleja un precio de Claude de lo que Arturo cobró a hoy. Si se aleja mucho, va a Revisar. |
| **Sugerido** | Concepto que propuso Claude, con precio razonado, cuadra con su historial. Arturo lo revisa y acepta. |
| **Revisar** | Claude no estuvo seguro o el precio se aleja de su historial; trae el motivo. Arturo lo mira con cuidado antes de aceptar. |
| **Nuevo · por cotizar** | Concepto que no estaba en el catálogo. Claude le razona un precio sin caso propio y queda en Revisar. |
| **Aceptar** | Arturo da por bueno un concepto de Claude. Hasta entonces es pendiente y no se puede enviar. |
| **Corregir** | Arturo cambia el número de un concepto de Claude, dice por qué (opcional) y puede pedir que Claude lo recuerde. |
| **Que Claude lo recuerde** | La casilla al corregir: lo que dijo se guarda con su razón y Claude lo usa la próxima vez. |
| **Anotar lo que cobro hoy** | En un concepto del catálogo, Arturo escribe lo que cobra ahora; cuenta como precedente. |

## Lo que sabe Claude
| Palabra | Qué es |
|---|---|
| **Conocimiento** | Las reglas de cómo cotiza Arturo (factor, mano de obra, material, lotes, ajuste por fecha, medir…). Cada regla tiene su razón y su fecha. |
| **Lo que sabe Claude** | La pestaña de **Catálogo** donde se ven, se editan, se agregan y se archivan esas reglas. |
| **Versión** | Cada cambio de una regla es una versión nueva; la anterior no se pierde. |
| **De tus cotizaciones / Lo escribiste tú / Claude lo anotó de lo que le dijiste / Corrección** | De dónde viene una regla: del análisis de sus cotizaciones, de lo que Arturo escribió en la app, de lo que Claude anotó de lo que le dijo (sin confirmar), o de una corrección de precio. |
| **Sincronizar** | Poner igual el conocimiento del sistema y el de la carpeta `conocimiento/` de la computadora, en los dos sentidos. |
| **Sello** | La marca que cambia con cualquier cambio del conocimiento; con ella se sabe si hay algo nuevo que bajar. |

## Claude y la carpeta
| Palabra | Qué es |
|---|---|
| **Borrador** | Cotización que todavía se está armando. |
| **Corrida** | Un turno de trabajo de Claude sobre un borrador; la ata a su cotización. |
| **Nota de Claude** | El resumen que deja Claude en la cotización: qué entendió, qué supuso y qué falta. |
| **Medida / deducida / supuesta** | Medida: la cota está escrita. Deducida: sale de restar o sumar otras cotas. Supuesta: no está en el plano. |
| **SIN ESCALA** | Sus planos no se miden con regla; solo valen las cotas escritas. |
| **Versión de la cotización** | Foto de la cotización al enviarla (v1); si cambia después, nace la v2. |
| **Enviar** | Botón que registra que ya se mandó la cotización; no se deja con pendientes de Claude. |
| **MCP / conector** | La conexión que le permite a Claude leer el catálogo y escribir borradores en el sistema. |
| **Skill** | Una receta guardada en esta carpeta que Claude sigue para una tarea (cotizar, leer un plano…). |
| **Obra (carpeta)** | La carpeta en `obras/` con los planos, fotos, notas y el PDF de una obra. |
| **Dictar** | Hablarle a Claude (con el dictado del teclado) en lugar de escribir. Si un audio subido no se puede leer, se dicta. |
