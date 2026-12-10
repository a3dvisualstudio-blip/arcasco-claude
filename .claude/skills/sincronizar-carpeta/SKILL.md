---
name: sincronizar-carpeta
description: Mantiene igual esta carpeta en las computadoras de Arturo y de Pato a través de su GitHub (axcastaco-oss/arcasco), y baja las mejoras del kit de Origen IA. Úsala al empezar cada sesión (bajar), cuando se guarde o cambie un archivo de obras, y antes de despedirte o cuando digan "sube lo mío", "sincroniza la carpeta", "baja lo de Pato/Arturo", "¿ya está lo que subió…?". Si no hay nada que bajar ni subir, no digas nada.
---

# Sincronizar la carpeta

## Idea
Esta carpeta vive en dos computadoras (la de Arturo y la de Pato). Viaja por **su** GitHub privado (`origin`,
`axcastaco-oss/arcasco`). Las recetas de Claude llegan del kit de Origen IA (`kit`, `a3dvisualstudio-blip/arcasco-claude`).
Ellos no usan git: lo haces tú, callado, y solo hablas si hubo algo o si algo falla.

`conocimiento/` **no** va por aquí (su `.gitignore` la deja fuera; la sincroniza la skill `sincronizar-conocimiento`
con el sistema). Los videos tampoco suben (pesan demasiado): se quedan en la compu donde están.

## Quién usa esta compu
`git config user.name` dice quién es: **Arturo** o **Pato**. Úsalo para hablarle por su nombre y para firmar lo que
subes. Si sale vacío o algo distinto, pregúntale una vez quién es y guárdalo con
`git config user.name "<Nombre>"` (solo en esta carpeta, nunca `--global`).

## Al empezar la sesión: bajar
1. `git status --short`. Si hay cambios sin subir de la vez pasada, súbelos primero (paso «Subir»).
2. `git pull --no-rebase --no-edit` (lo del otro desde `origin`).
3. `git pull --no-rebase --no-edit kit main` (las recetas nuevas de Origen IA). Si bajó algo del kit, súbelo a `origin`
   con `git push` para que la otra compu lo reciba igual.
4. Si bajó algo, dilo en **una línea** y en llano: «Bajé 3 fotos que subió Pato en la obra Casa Pedregal». Si no bajó
   nada, no digas nada.

## Al guardar o terminar: subir
1. `git add -A`
2. `git commit -m "<Nombre>: <qué cambió, en pocas palabras>"` (por ejemplo `Pato: fotos y notas de Casa Pedregal`).
3. `git push`. Si lo rechaza porque el otro subió algo, haz `git pull --no-rebase --no-edit` y vuelve a `git push`.
4. Dilo en una línea: «Subí las fotos de Casa Pedregal; Arturo las ve cuando abra su Claude».

Sube cuando guardes algo en `obras/` y antes de despedirte. No hace falta pedir permiso para subir sus propios archivos.

## Si los dos cambiaron lo mismo (conflicto)
Git avisa «CONFLICT». **No lo resuelvas por tu cuenta ni borres nada.** Di qué archivo es y quién lo cambió de cada lado,
y pregunta cuál se queda. Mientras no contesten, `git merge --abort` deja todo como estaba. Si es un archivo que no se
puede leer (PDF, foto), guarda las dos: la otra con el nombre del otro al final (`plano-pato.pdf`).

## Nunca
- `git push --force`, `git reset --hard`, `git clean`, `git checkout -- .` ni nada que borre o pise trabajo.
- Subir `conocimiento/` ni quitarle su `.gitignore`.
- `git config --global` (cambia toda la compu, no solo esta carpeta).

## Si algo falla
- **Pide usuario o abre el navegador de GitHub:** es la primera vez en esta compu; que entren con la cuenta
  `axcastaco-oss` y pulsen autorizar.
- **Sin internet o GitHub no responde:** «No pude sincronizar la carpeta; trabajo con lo que hay y lo subo después».
- **Un archivo de más de 100 MB:** no sube; díselo y que lo deje fuera o lo comparta por otro lado.
- **Cualquier otro error de git:** no insistas ni pruebes cosas raras. Una línea en llano y «avísale a Chris, de Origen IA».
