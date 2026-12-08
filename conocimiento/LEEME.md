# Conocimiento

Aquí vive la **copia en tu computadora** de lo que sabe Claude de cómo cotizas: tu factor según el tipo y el tamaño de
la obra, cómo piensas la mano de obra, los materiales, los lotes, cómo suben los precios con el tiempo y lo que le has
ido corrigiendo. Cada regla es un archivo corto, con su fecha y su razón.

**El original está en el sistema** (Catálogo, pestaña **Lo que sabe Claude**). Esta carpeta se mantiene igual a él, en
los dos sentidos, y se llena sola la primera vez que abres Claude aquí.

## Cómo funciona
- **Del sistema a la carpeta:** al empezar cada sesión, Claude revisa si el sistema cambió (lo que corrigiste en la app,
  desde el teléfono o en otra compu) y actualiza aquí los archivos que cambiaron. Si no cambió nada, no te dice nada.
- **De la carpeta al sistema:** si abres un archivo de aquí y lo cambias (o escribes uno nuevo), la siguiente vez Claude
  te pregunta **por qué** lo cambiaste, en una línea, y lo sube al sistema como versión nueva. No se pierde nada: la
  versión anterior queda guardada.
- **Si cambió en los dos lados**, Claude te enseña las dos versiones y tú dices cuál se queda.
- **En el teléfono y en claude.ai no hay carpeta:** todo va por el sistema, y la próxima vez que abras Claude aquí se
  baja a esta carpeta.

## Qué hay aquí
- `<tema>/<regla>.md`: una regla por archivo (factor, mano de obra, material, herramienta y desperdicio, lotes, ajuste
  por fecha, cómo medir, familias de conceptos y general). Arriba lleva sus datos (`clave`, `version`, `huella`,
  `origen`, `dicho_por`, `vigente_desde`, `razon`) y abajo el texto, en palabras llanas.
- `INDICE.md`: la lista de todo lo que hay.
- `.sello`, `.manifiesto` y `_anteriores/`: lo que Claude usa para saber qué cambió y para no perder nada. No los
  toques.
- Este `LEEME.md` es lo único que no se sincroniza.

## Si quieres cambiar una regla a mano
1. Abre el archivo, cambia el **texto de abajo** (no toques los datos de arriba) y guarda.
2. Abre Claude en esta carpeta y dile «sincroniza» (o simplemente empieza: lo hace solo).
3. Responde por qué lo cambiaste. Listo.

También puedes decírselo a Claude en el chat («en obra chica el factor siempre sube un poco, porque solo venir ya cuesta»): él lo guarda.

## Importante
- Este contenido son **tus datos**: tus precios y tu criterio. **No se sube a git** ni se comparte (el `.gitignore` de
  esta carpeta lo impide). Si copias el kit a otra computadora, copia solo lo demás: aquí se vuelve a llenar solo.
- Claude **nunca borra** archivos de aquí. Una regla archivada en el sistema se marca como archivada en su archivo.
