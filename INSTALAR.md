# Instalar el kit de Claude de ARCASCO (Windows)

Para Chris (que lo instala) y para Arturo y Pato (que entiendan qué se hizo). Se hace **en cada computadora**, una por
persona: la de Arturo y la de Pato. El kit es esta carpeta. No lleva contraseñas: cada uno entra con **su propio
usuario** del sistema la primera vez, y así el sistema sabe quién anotó o corrigió cada cosa.

## Qué necesita cada computadora
- **Windows 10 u 11**, con internet.
- Una cuenta de **Claude Pro o Max** de esa persona (con la gratuita no alcanza). Una cuenta por persona: si comparten
  la misma, se revuelven los chats.
- Su usuario y contraseña del sistema ARCASCO (`arturo` o `pato`; Chris se los da en persona).

## Pasos

Todo lo que va en recuadro se pega en **PowerShell**: botón de Inicio, escribir «PowerShell», abrirlo (no hace falta
«como administrador»). Se pega con clic derecho y se da Enter.

### 1. Instalar Git
Sirve para bajar el kit y para tenerlo siempre al día. Además, Claude lo usa para correr sus comandos.

```powershell
winget install --id Git.Git -e --source winget
```

Si pregunta si acepta los términos, contestar **Y**. Al terminar, **cerrar PowerShell y abrirlo de nuevo**, y revisar:

```powershell
git --version
```

Debe contestar algo como `git version 2.x`. Si dice que `winget` no existe (Windows 10 sin actualizar), bajar Git de
**git-scm.com**, instalarlo dando «Siguiente» en todo, y seguir.

### 2. Instalar la app de Claude
1. Entrar a **claude.ai/download**, descargar la app de escritorio para Windows e instalarla.
2. Abrirla y entrar con la cuenta de Claude **de esa persona**.
3. Arriba está la pestaña **Code**: ahí se trabaja.

### 3. Bajar el kit
Lo deja en `Documentos\ARCASCO`, con todo y los archivos ocultos (`.mcp.json` y `.claude\`):

```powershell
git clone https://github.com/a3dvisualstudio-blip/arcasco-claude.git "$HOME\Documents\ARCASCO"
```

La carpeta `conocimiento\` llega casi vacía (solo `LEEME.md`): se llena sola con el primer arranque.

### 4. Abrir la carpeta con Claude
1. En la app, pestaña **Code**, elegir la carpeta **Documentos\ARCASCO**.
2. Si pregunta si **confía en esta carpeta**, responder que **sí**. Sin eso no se activan los permisos de la carpeta.
   Si pregunta por el servidor **arcasco**, aprobarlo (con este kit normalmente ya no pregunta).

### 5. Conectar el sistema (una sola vez)
Escribir `/mcp`, elegir **arcasco** y **Autenticar**. Se abre el navegador con la pantalla de ARCASCO: entrar con el
**usuario y la contraseña de quien usa esa computadora** (en la de Pato, el de Pato) y pulsar **Permitir**. Al volver,
`/mcp` debe decir **arcasco · connected**.

### 6. Primera sincronía
Decir «sincroniza lo que sabes». Claude copia a `conocimiento\` lo que sabe el sistema (tarda un poco la primera vez) y
deja `INDICE.md`. La segunda vez no debe decir nada si no hubo cambios. Si en la primera sale un error de `shasum`,
avisar a Chris (ver «Si algo falla»).

### 7. Pruebas
1. «Busca zoclo en mi catálogo y dime cuánto lo cobré la última vez». Debe contestar con conceptos del catálogo, la obra
   y la fecha de la última vez.
2. Contarle una obra de viva voz (dictado) y ver que deja el borrador en **Cotizaciones**, con cada precio y su porqué.
   Luego **Corregir** un precio en la app o decírselo a Claude, y ver que lo guarda.

### 8. Para el teléfono
Seguir `docs\instrucciones-para-claude-ai.md` (crear el Proyecto de claude.ai y pegar el texto), cada uno en su cuenta y
conectando ARCASCO con su propio usuario.

## Si ya lo tenían instalado (llegó en ZIP)
Si Claude, la carpeta y el conector ya funcionan, no hay que reinstalar nada. Solo falta que la carpeta que ya tienen
se pueda poner al día con `git pull`:

1. Instalar Git (paso 1 de arriba).
2. En PowerShell, entrar a **su** carpeta ARCASCO (cambiar la ruta si la guardaron en otro lado) y conectarla al kit:

```powershell
cd "$HOME\Documents\ARCASCO"
git init -b main
git remote add origin https://github.com/a3dvisualstudio-blip/arcasco-claude.git
git fetch origin
git reset --hard origin/main
git branch --set-upstream-to=origin/main
```

Esto deja las recetas de Claude en la versión más nueva. **No toca** `conocimiento\` (no entra a git) ni lo que
guardaron en `obras\`. Lo único que reescribe son los archivos del kit (`CLAUDE.md`, `.claude\`, `docs\`): si alguien
cambió uno de esos a mano, se pierde ese cambio; avisar a Chris antes.

3. Cerrar Claude y abrir otra vez la carpeta. `/mcp` debe seguir diciendo **arcasco · connected** (la conexión no vive
   en la carpeta, no se pierde).

## Tener el kit al día
Cuando Origen IA mejora las recetas de Claude, se baja así (en PowerShell):

```powershell
cd "$HOME\Documents\ARCASCO"; git pull
```

No toca lo que es de ellos: `conocimiento\` no entra a git y las obras que guardan en `obras\` se quedan como están.

## Qué hay en la carpeta
- `CLAUDE.md`: lo que Claude siempre lee (quién es Arturo, cómo razona el precio, las reglas, qué skill usar).
- `.mcp.json`: la dirección del sistema (`https://arcasco.origenaimx.com/api/mcp`).
- `.claude\settings.json`: aprueba el servidor **arcasco**, permite sus herramientas, leer y escribir dentro de la
  carpeta y calcular huellas de archivos con `shasum` (para saber si alguien cambió un archivo de `conocimiento\`).
  Nada más.
- `.claude\skills\`: las recetas (cotizar de viva voz, cotizar desde plano, leer plano, sincronizar conocimiento,
  aprender de Arturo, buscar en el catálogo, revisar, mensajes, adicional, control de obra, ayuda del sistema).
- `conocimiento\`: la copia en la compu de lo que sabe Claude de cómo cotiza Arturo. Se sincroniza con el sistema en
  los dos sentidos. **Son datos de ARCASCO: no entra a git** (su `.gitignore` deja pasar solo `LEEME.md`).
- `docs\`: la guía, cómo cotiza ARCASCO, el glosario y las instrucciones para usarlo desde claude.ai.
- `obras\`: una carpeta por obra.

## Su GitHub: la carpeta igual en las dos compus
La carpeta de Arturo y la de Pato viajan por un repo **privado** de ARCASCO: `axcastaco-oss/arcasco` (los dos usan esa
misma cuenta de GitHub). Cada carpeta tiene dos conexiones:
- `origin` = su repo privado: obras, planos, fotos y notas. Lo sube y lo baja Claude con la skill `sincronizar-carpeta`
  al empezar y al terminar cada sesión.
- `kit` = `a3dvisualstudio-blip/arcasco-claude`: las recetas de Origen IA. Claude las baja con la misma skill.

En cada compu, `git config user.name` (solo en esa carpeta) dice quién la usa: **Arturo** o **Pato**. Con eso Claude le
habla por su nombre y firma lo que sube. `conocimiento\` y los videos no suben (ver `.gitignore`).

## Si algo falla
- **`git` o `winget` «no se reconoce como nombre de un cmdlet»:** cerrar PowerShell y abrirlo de nuevo. Si sigue, Git
  no quedó instalado: repetir el paso 1.
- **`/mcp` dice que falló, «needs authentication» o no aparece arcasco:** cerrar la sesión, abrir de nuevo la carpeta
  **ARCASCO** en la pestaña Code y repetir `/mcp` → **arcasco** → **Autenticar**. Verificar que haya internet y que
  `arcasco.origenaimx.com` abra en el navegador.
- **No aparece arcasco en `/mcp`:** se abrió otra carpeta (debe ser la que tiene `.mcp.json`). Para ver los archivos
  ocultos en el Explorador: **Ver** → **Mostrar** → **Elementos ocultos**.
- **Claude dice que no encuentra Git Bash:** Git no está instalado o quedó en otro lugar; repetir el paso 1 y reabrir la
  app de Claude.
- **La sincronía falla con `shasum`:** avisar a Chris. Mientras, Claude sigue con `leer_conocimiento` directo del
  sistema; no se pierde nada.
- **La sincronía pregunta por un archivo que nadie tocó:** responder que no hay cambio y avisar a Chris (puede ser el
  cálculo de la huella o los saltos de línea de Windows). Nada se pierde: lo suyo siempre queda en
  `conocimiento\_anteriores\`.
- **`git pull` dice que hay cambios locales:** no forzar nada; avisar a Chris.
- **`conocimiento\` quedó atrasada o vacía:** decir «sincroniza lo que sabes»; si el sistema no responde, ver arriba.
- **Pantalla «Permitir» con error o «solicitud no válida»:** la solicitud venció; repetir **Autenticar**.
- **Se quiere cortar la conexión:** en la app, **Ajustes**, **Conectar con Claude**, **Desconectar**.
- **Un audio no se lee:** Claude lo dice; dictarlo con el teclado o pegar lo que dice escrito.
- **Sigue sin servir:** avisar a Chris (Origen IA). No tocar `.mcp.json` ni `.claude\`.
