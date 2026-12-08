# Instalar el kit de Claude de ARCASCO

Para Chris (que lo instala) y para Arturo (que entienda qué se hizo). El kit es esta carpeta. No lleva contraseñas:
Arturo entra con su propio usuario del sistema la primera vez.

## Qué necesita
- Una Mac con **Claude Code** (en la terminal) **o** la **app de escritorio de Claude** con la pestaña **Code**.
- Una cuenta de **Claude Pro o Max** de Arturo (con la gratuita no alcanza).
- Su usuario y contraseña del sistema ARCASCO (Chris se los da en persona).
- Internet.

## Pasos
1. **Copiar la carpeta** completa a la Mac de Arturo, por ejemplo a `~/ARCASCO` (cuida que se copien también los
   archivos ocultos `.mcp.json` y `.claude/`; en Finder: Cmd + Shift + `.` para verlos). La carpeta `conocimiento/`
   llega casi vacía (solo `LEEME.md`): se llena sola con el primer arranque.
2. **Abrirla con Claude:**
   - Terminal: `cd ~/ARCASCO` y luego `claude`.
   - App de escritorio: pestaña **Code**, elegir la carpeta `ARCASCO`.
3. Si pregunta si **confía en esta carpeta**, responder que **sí**. Sin eso no se activan los permisos de la carpeta.
   Si pregunta por el servidor **arcasco**, aprobarlo (con este kit normalmente ya no pregunta).
4. **Conectar el sistema (una sola vez):** escribir `/mcp`, elegir **arcasco** y **Autenticar**. Se abre el navegador
   con la pantalla de ARCASCO: entrar con el **usuario y la contraseña** de Arturo y pulsar **Permitir**. Al volver,
   `/mcp` debe decir **arcasco · connected**.
5. **Primera sincronía:** decir «sincroniza lo que sabes». Claude copia a `conocimiento/` lo que sabe el sistema (tarda
   un poco la primera vez) y deja `INDICE.md`. La segunda vez no debe decir nada si no hubo cambios.
6. **Primera prueba:** «busca zoclo en mi catálogo y dime cuánto lo cobré la última vez». Debe contestar con conceptos de
   su catálogo, la obra y la fecha de la última vez.
7. **Segunda prueba:** contarle una obra de viva voz (dictado) y ver que deja el borrador en **Cotizaciones**, con
   cada precio y su porqué. Luego **Corregir** un precio en la app o decírselo a Claude, y ver que lo guarda.
8. **Para el teléfono:** seguir `docs/instrucciones-para-claude-ai.md` (crear el Proyecto de claude.ai y pegar el texto).

## Qué hay en la carpeta
- `CLAUDE.md`: lo que Claude siempre lee (quién es Arturo, cómo razona el precio, las reglas, qué skill usar).
- `.mcp.json`: la dirección del sistema (`https://arcasco.origenaimx.com/api/mcp`).
- `.claude/settings.json`: aprueba el servidor **arcasco**, permite sus herramientas, leer y escribir dentro de la
  carpeta y calcular huellas de archivos con `shasum` (para saber si Arturo cambió un archivo de `conocimiento/`).
  Nada más.
- `.claude/skills/`: las recetas (cotizar de viva voz, cotizar desde plano, leer plano, sincronizar conocimiento,
  aprender de Arturo, buscar en el catálogo, revisar, mensajes, adicional, ayuda del sistema).
- `conocimiento/`: la copia en la compu de lo que sabe Claude de cómo cotiza Arturo. Se sincroniza con el sistema en
  los dos sentidos. **Son datos de Arturo: no entra a git** (su `.gitignore` deja pasar solo `LEEME.md`).
- `docs/`: la guía, cómo cotiza ARCASCO, el glosario y las instrucciones para usarlo desde claude.ai.
- `obras/`: una carpeta por obra.

## Si algo falla
- **`/mcp` dice que falló, «needs authentication» o no aparece arcasco:** salir de Claude (`/exit`), abrirlo de nuevo
  dentro de la carpeta y repetir `/mcp` → **arcasco** → **Autenticar**. Verificar que haya internet y que
  `arcasco.origenaimx.com` abra en el navegador.
- **No aparece arcasco en `/mcp`:** Claude se abrió en otra carpeta (debe ser la que tiene `.mcp.json`) o falta el
  archivo oculto `.mcp.json`. También se puede escribir en la terminal, en la carpeta: `claude mcp list`.
- **Pregunta por permisos cada vez:** no se aceptó la confianza de la carpeta; cerrar, abrir y aceptar.
- **La sincronía pregunta por un archivo que Arturo no tocó:** responder que no hay cambio y avisar a Chris (puede ser
  el cálculo de la huella). Nada se pierde: lo suyo siempre queda en `conocimiento/_anteriores/`.
- **`conocimiento/` quedó atrasada o vacía:** decir «sincroniza lo que sabes»; si el sistema no responde, ver arriba.
- **Pantalla «Permitir» con error o «solicitud no válida»:** la solicitud venció; repetir **Autenticar**.
- **Se quiere cortar la conexión:** en la app, **Ajustes**, **Conectar con Claude**, **Desconectar**.
- **Un audio no se lee:** Claude lo dice; dictarlo con el teclado o pegar lo que dice escrito.
- **Sigue sin servir:** avisar a Chris (Origen IA). No tocar `.mcp.json` ni `.claude/`.
