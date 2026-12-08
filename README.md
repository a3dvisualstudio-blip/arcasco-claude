# Tu Claude de ARCASCO

Con esto tu Claude queda conectado a tu sistema (**arcasco.origenaimx.com**). Le cuentas la obra y él arma la
cotización con tu catálogo y lo que has cobrado antes; le dictas un gasto o un cobro y lo anota en la obra.
Tú aceptas o corriges todo en la app. Claude nunca le manda nada a tus clientes.

## Qué necesitas

- Tu cuenta de **Claude Pro** o **Max** (con la gratuita no alcanza).
- Tu **usuario y contraseña** del sistema ARCASCO, los mismos con los que entras a la app.

El paso a paso corto, para imprimir, está en [docs/ARCASCO-Instala-tu-Claude.pdf](docs/ARCASCO-Instala-tu-Claude.pdf).

Hay dos formas de usarlo. Puedes tener las dos.

## Forma 1: en el teléfono o en claude.ai (la más fácil)

1. Abre **claude.ai** en la compu (después ya funciona también en la app del teléfono).
2. Ve a **Configuración**, luego **Conectores**, y pulsa **Agregar conector personalizado**.
3. Nombre: **ARCASCO**. Dirección: `https://arcasco.origenaimx.com/api/mcp`
4. Pulsa **Conectar**. Se abre la pantalla de ARCASCO: entra con tu usuario y contraseña y pulsa **Permitir**.
5. Crea un **Proyecto** llamado **ARCASCO** y pega en sus instrucciones el texto que viene en
   [docs/instrucciones-para-claude-ai.md](docs/instrucciones-para-claude-ai.md).
6. Prueba en un chat del Proyecto: «Busca zoclo en mi catálogo y dime cuánto lo cobré la última vez».

Si ya lo habías conectado antes: en **Conectores**, desconecta ARCASCO y vuelve a conectarlo. Así aparecen las
funciones nuevas (control de obra, gastos, cobros, personal, notas de voz y cambiar cualquier dato de una
cotización o de una obra).

## Forma 2: en la compu, con esta carpeta (la más completa)

Además de lo anterior, aquí Claude lee los planos y fotos que guardes por obra y trae sus recetas de trabajo.

1. En esta página pulsa el botón verde **Code** y luego **Download ZIP**. Descomprímelo y deja la carpeta donde
   la encuentres fácil, con el nombre **ARCASCO**.
2. Abre la **app de Claude** en la compu, pestaña **Code**, y elige la carpeta **ARCASCO**.
3. Si pregunta si confías en la carpeta, di que **sí**.
4. Escribe `/mcp`, elige **arcasco** y **Autenticar**. Entra con tu usuario y contraseña y pulsa **Permitir**.
5. Dile: «sincroniza lo que sabes». La primera vez tarda un poco.
6. Prueba: «Busca zoclo en mi catálogo y dime cuánto lo cobré la última vez».

El detalle de cada paso y qué hacer si algo falla está en [INSTALAR.md](INSTALAR.md).

## Qué le puedes pedir

- «Fui a ver una casa. Quieren cambiar el piso de la sala, unos 40 metros…» y le cuentas la obra.
- «¿Cuánto cobré por impermeabilizar azotea, cuándo y en qué obra?»
- «Revisa la cotización de la casa Pérez. ¿Se me olvidó algo?»
- «Gasté $1,500 de cemento en la casa de Pedregal.» / «Me pagaron el anticipo.» / «Ya van 25 metros del muro.»
- «A Cuco ya le pago $700 al día.» / «El muro son 46 metros, no 40.» / «Ya me aceptaron la de la bodega.»
- «¿Cómo vamos hoy?»
- «Escríbele a la señora Pérez para mandarle la cotización.»

La lista completa está en [LEEME.md](LEEME.md) y la guía de la app en
[docs/ARCASCO-Como-usar-el-cotizador.pdf](docs/ARCASCO-Como-usar-el-cotizador.pdf).

## Si algo falla

Escríbele a **Chris, de Origen IA**. Para cortar la conexión en cualquier momento: en la app, **Ajustes**,
**Conectar con Claude**, **Desconectar**.
