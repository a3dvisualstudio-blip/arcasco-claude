---
name: buscar-en-mi-catalogo
description: Busca en el catálogo y el historial de Arturo. Responde "¿cuánto cobré por...?, ¿cuándo y en qué obra?", explica un concepto y su tarjeta, cuánto han subido sus insumos y avisa de posibles duplicados. Úsala cuando Arturo diga "busca X en mi catálogo", "¿cuánto cobré por...?", "¿ya tengo un concepto de...?" o "¿cuánto subió el cemento?".
---

# Buscar en mi catálogo (y en lo que cobré)

## Cuándo
Arturo quiere saber si algo ya existe, **cuánto cobró antes por un trabajo, cuándo y en qué obra**, cómo está armada la
tarjeta de un concepto, cuánto han subido sus materiales, o si tiene conceptos repetidos.
Ejemplos: «Busca zoclo en mi catálogo» · «¿Cuánto cobré por impermeabilizar azotea y en qué obra?» · «¿Cuánto ha subido
el cemento?» · «¿Cuáles tengo de tablaroca?»

El catálogo de Arturo es su **historial**: lo que cobró cada vez, con obra, tipo de obra y fecha. No es una lista de
precios fijos.

## Pasos
1. **Busca** con una o dos palabras que distingan («zoclo», «impermeabilizante», «retiro piso»):
   - conceptos y lo que cobró: `buscar_catalogo` (o `indice_catalogo` por oficio, si quiere ver todo);
   - **«¿cuánto cobré por X?»** en todas sus obras: `buscar_precedentes` (puede acotar por familia, tipo de obra,
     unidad y fechas);
   - materiales: `buscar_catalogo` para insumos, y `ver_insumo` para su historial de precios.
   Si no sale, prueba un sinónimo o una sola palabra.
2. **Contesta lo que preguntó, en lenguaje de obra y de a pocos** (los 5 o 6 más útiles, no 25): qué trabajo es, la
   unidad (m², ml, pieza, lote, día), **cuánto cobró, cuándo y en qué obra**, y a cuánto equivale **a hoy** (di cómo
   se llevó). Si hay varias veces, dale lo más reciente y el rango.
3. **Si duda entre varios, `ver_concepto`:** la descripción completa, la unidad, la **tarjeta** (insumos con su precio
   y fecha), la mano de obra y el factor de cada vez que lo usó, y lo que él corrigió o anotó. Las cantidades de otras
   obras sirven para ver si algo es razonable, no son medida.
4. **Posibles duplicados:** si salen dos o más que parecen lo mismo (misma unidad y casi igual descripción), dilo:
   «Estos dos parecen el mismo: …». Para juntarlos, en la app: **Catálogo**, opción de **Duplicados** / fusionar.
   Tú no fusionas nada.
5. **Si no existe:** dilo claro. Se agrega como **concepto nuevo** al cotizar (con su precio razonado, en Revisar) o
   desde **Catálogo** en la app.
6. **Si Arturo dice que ya cobra otro precio:** `aprender-de-arturo` (`anotar_precio`), con su razón.

## Cuidado
- Das sus precios **como historial**: «la última vez cobraste $X en Casa Ejemplo (mar 2026)», no «este es el precio».
- Un precio viejo se lleva a hoy y se dice cómo. Si solo hay un uso, dilo («solo 1 obra»).
- Nada de mercado ni de precios de otros: solo lo suyo.

## Cómo suena (cifras de ejemplo)
«Encontré 3 de zoclo: el de cerámica de 10 cm (ml; lo has cobrado en 12 obras), el de madera y uno de vinílico. El de
cerámica lo cobraste por última vez a $X en Casa Ejemplo (mar 2026), y a hoy equivale a unos $Y (+4% por fecha). Veo
dos conceptos casi iguales de cerámica; si quieres los juntas en **Catálogo**.»
