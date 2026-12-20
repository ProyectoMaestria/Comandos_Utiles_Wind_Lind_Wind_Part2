# Manual de Git: qué hace cada comando, cómo y por qué

20 de diciembre de 2026

## Índice

1. [Conceptos base](#1-conceptos-base)
2. [Moverse por el árbol (checkout)](#2-moverse-por-el-árbol-checkout)
3. [Crear y mover ramas](#3-crear-y-mover-ramas)
4. [Deshacer cambios: reset vs revert](#4-deshacer-cambios-reset-vs-revert)
5. [Integrar trabajo de otra rama](#5-integrar-trabajo-de-otra-rama)
6. [Caso práctico: corregir un commit que no es el último](#6-caso-práctico-corregir-un-commit-que-no-es-el-último)
7. [Tags, describe y bisect](#7-tags-describe-y-bisect)
8. [Trabajar con el remoto](#8-trabajar-con-el-remoto)
9. [Argumentos `<origen>:<destino>`](#9-argumentos-origendestino)
10. [Qué hace pull por dentro](#10-qué-hace-pull-por-dentro)
11. [Solo en Learn Git Branching](#11-solo-en-learn-git-branching)
12. [Chuleta rápida](#12-chuleta-rápida)

## 1. Conceptos base

Casi todo en Git es mover etiquetas sobre un árbol de commits. Si entiendes estas cuatro piezas, el resto de comandos se vuelve lógico.

| Pieza | Qué es | Por qué importa |
| --- | --- | --- |
| Commit | Una foto del proyecto, con un hash (ej. `C4`, `a1b2c3`) y un padre | Es lo único que "guarda" trabajo; nunca se modifica, solo se copia |
| Rama | Una etiqueta que apunta a un commit | Crear o mover ramas es barato: solo cambia un puntero |
| HEAD | Indica dónde estás parado ahora | Los commits nuevos se crean encima de HEAD |
| Referencia relativa | `^` y `~N` | Te mueves sin copiar hashes |

**Referencias relativas:**

- `main^` = el padre de main (un commit hacia atrás).
- `main^^` = el abuelo.
- `HEAD~3` = tres commits hacia atrás desde HEAD.
- `main^2` = el **segundo** padre (solo existe en commits de merge, que tienen dos padres).

**Commits con apóstrofe (`C4'`):** cuando Git copia un commit (rebase, cherry-pick), crea uno nuevo con el mismo cambio pero distinto hash. En Learn Git Branching se dibuja como `C4'`; el original `C4` sigue existiendo.

## 2. Moverse por el árbol (checkout)

`git checkout` mueve HEAD. Si le das una rama, HEAD queda "pegado" a esa rama; si le das un commit, HEAD queda **desacoplado** (detached HEAD).

| Comando | Qué hace | Cuándo usarlo |
| --- | --- | --- |
| `git checkout <hash>` | Desacopla HEAD de la rama y lo pone directo en ese commit | Para revisar un commit viejo sin mover ninguna rama |
| `git checkout main^` | Va al padre de main | Retroceder un paso |
| `git checkout main^2` | Va al segundo padre de un merge | Entrar en la rama que se fusionó |
| `git checkout HEAD~2` | Retrocede dos commits | Saltar varios pasos de una vez |
| `git checkout HEAD~2^2~2` | Atrás 2, luego segundo padre, luego atrás 2 | Navegar árboles con merges en un solo comando |

**Cómo leer `HEAD~2^2~2`:** se lee de izquierda a derecha. Primero `~2` (dos atrás), luego `^2` (tomar el camino del segundo padre), luego `~2` otra vez.

**Por qué desacoplar HEAD:** te deja inspeccionar o crear una rama desde cualquier punto. Si haces commits en detached HEAD y no creas una rama, quedan sueltos y se pueden perder.

## 3. Crear y mover ramas

| Comando | Qué hace | Por qué |
| --- | --- | --- |
| `git branch nombre` | Crea una rama en el commit actual, sin moverte a ella | Marcar un punto para volver después (ej. `git branch bugWork`) |
| `git checkout -b nueva_rama` | Crea la rama y te mueve a ella | Empezar a trabajar algo nuevo en un solo paso |
| `git checkout -b nueva_rama HEAD^` | Crea la rama en el padre de HEAD y te mueve | Arrancar la rama desde un punto anterior |
| `git branch -f main HEAD~3` | Fuerza a main a apuntar 3 commits atrás | Reubicar una rama sin hacer checkout |
| `git branch -f main C4'` | Fuerza a main a apuntar al commit `C4'` | Poner la rama en un commit exacto (típico al terminar un rebase) |

**Cómo funciona `-f`:** la rama es solo una etiqueta, así que `-f` la despega y la pega en otro commit. No crea ni borra commits.

**Cuidado:** si mueves una rama hacia atrás, los commits que quedaron adelante ya no tienen etiqueta. Siguen existiendo un tiempo, pero son difíciles de encontrar.

## 4. Deshacer cambios: reset vs revert

Los dos deshacen un commit, pero de forma opuesta: `reset` borra historia, `revert` agrega historia.

| | `git reset HEAD~1` | `git revert HEAD` |
| --- | --- | --- |
| Qué hace | Mueve la rama un commit atrás, como si el último commit nunca hubiera existido | Crea un commit nuevo que aplica el cambio contrario |
| Historia | Se reescribe (desaparece el commit) | Se conserva (queda el commit y su "anti-commit") |
| Dónde usarlo | Ramas solo locales, que nadie más tiene | Ramas ya compartidas en el remoto |
| Por qué | Limpio y simple si nadie depende de ese commit | Los demás pueden hacer pull sin conflictos de historia |

**Corrección a la nota original:** `git revert HEAD` no "deshace un reset". Es una alternativa a reset para deshacer un commit **sin borrarlo**, pensada para cuando ese commit ya está en el remoto.

## 5. Integrar trabajo de otra rama

Hay cuatro formas de traer commits de una rama a otra. La diferencia está en cómo queda la historia.

| Comando | Qué hace | Cómo queda la historia | Cuándo usarlo |
| --- | --- | --- | --- |
| `git merge nombre` | Fusiona `nombre` en la rama actual con un commit de merge (dos padres) | Ramificada, se ve dónde se unió todo | Integrar una rama completa y dejar constancia |
| `git rebase nombre` | Copia tus commits encima de `nombre` (salen `C3'`, `C4'`…) | Lineal, como si se hubiera trabajado en fila | Mantener la historia limpia antes de compartir |
| `git cherry-pick C2 C4` | Copia solo esos commits encima de HEAD | Lineal, solo con lo elegido | Traer un arreglo puntual sin el resto de la rama |
| `git rebase -i HEAD~4` | Abre un editor con los últimos 4 commits: puedes reordenar, borrar o juntar | Lineal, en el orden que tú decidas | Ordenar o limpiar commits antes de subirlos |

**Regla práctica:**

- Sabes los hashes exactos que quieres → `cherry-pick`.
- No los sabes o quieres reordenar → `rebase -i`.
- Quieres toda la rama → `merge` o `rebase`.

**Por qué rebase "copia":** los commits nunca cambian, así que rebase crea copias nuevas en otro sitio. Los originales quedan sin rama y Git los olvida con el tiempo.

## 6. Caso práctico: corregir un commit que no es el último

Situación: tienes `C1 → C2 → C3` y necesitas cambiar algo en `C2`. Solo puedes enmendar (`--amend`) el commit donde estás, así que primero hay que ponerlo arriba.

1. `git rebase -i HEAD~2` — en el editor, intercambia el orden para que `C2` quede encima de `C3`.
2. `git commit --amend` — aplica la pequeña modificación a `C2` (sale `C2''`).
3. `git rebase -i HEAD~2` — vuelve a ordenar los commits como estaban (`C3` arriba).
4. `git branch -f main HEAD` — mueve main a la versión corregida del árbol.

**Por qué funciona:** amend solo toca el commit actual. Reordenar lo pone "a mano", y reordenar de vuelta restaura la secuencia original.

**Alternativa con cherry-pick** (si conoces los commits): `git checkout main`, `git cherry-pick C2`, `git commit --amend`, `git cherry-pick C3`. Evita los dos rebase y suele dar menos conflictos.

## 7. Tags, describe y bisect

| Comando | Qué hace | Por qué |
| --- | --- | --- |
| `git tag v1 C1` | Pone la etiqueta fija `v1` en el commit `C1` | Marcar versiones; a diferencia de una rama, un tag no se mueve con los commits nuevos |
| `git describe <ref>` | Dice qué tan lejos estás del tag más cercano | Ubicarte después de moverte por muchos commits |
| `git bisect` | Búsqueda binaria entre un commit bueno y uno malo | Encontrar rápido qué commit introdujo un bug |

**Cómo leer la salida de describe:** `<tag>-<numCommits>-g<hash>`

- `tag` = el tag más cercano hacia atrás en la historia.
- `numCommits` = cuántos commits estás por delante de ese tag.
- `hash` = el commit que estás describiendo.

Ejemplo: `v1-2-gC3` significa "estoy en C3, dos commits después de v1". Si estás justo en el tag, la salida es solo `v1`.

## 8. Trabajar con el remoto

El remoto es la copia del repo en el servidor (`origin`). Tu copia local guarda una "foto" de sus ramas: `o/main` en Learn Git Branching, `origin/main` en Git real. Esas ramas remotas solo se actualizan cuando hablas con el servidor.

| Comando | Qué hace | Por qué |
| --- | --- | --- |
| `git fetch` | Descarga los commits nuevos del remoto y actualiza `o/main` | Ver qué hay de nuevo sin tocar tus ramas |
| `git pull` | `fetch` + `merge` de `o/main` en tu rama | Traer e integrar en un paso |
| `git pull --rebase` | `fetch` + `rebase` de tu trabajo encima de `o/main` | Integrar sin commit de merge, historia lineal |
| `git push` | Sube tus commits y actualiza la rama del remoto | Compartir tu trabajo |

**Flujo típico cuando alguien subió algo antes que tú:** tu `push` es rechazado porque tu historia quedó atrás. Haz `git pull --rebase` (o `git pull`) y luego `git push`.

### Tracking: qué rama remota sigue cada rama local

Una rama local puede "seguir" a una remota. Así `git pull` y `git push` sin argumentos saben con quién hablar. `main` ya sigue a `o/main` por defecto.

- **Forma 1:** `git checkout -b absolutamenteNoEsMain o/main` — crea una rama local con cualquier nombre que sigue a `o/main`.
- **Forma 2:** `git branch -u o/main foo` — hace que la rama `foo`, que ya existe, siga a `o/main`. Si ya estás parado en `foo`, basta con `git branch -u o/main`.

Por qué importa: con tracking, `git push` desde `absolutamenteNoEsMain` sube a `main` del remoto aunque los nombres no coincidan.

## 9. Argumentos `<origen>:<destino>`

Push y fetch aceptan `git <comando> <remoto> <origen>:<destino>`. La clave es saber de qué lado está cada uno:

- En **push**, el origen es local y el destino es el remoto.
- En **fetch**, el origen es el remoto y el destino es local.

### Push

| Comando | Qué hace |
| --- | --- |
| `git push origin main` | Sube tu `main` local al `main` del remoto, sin importar dónde esté HEAD |
| `git push origin foo^:main` | Sube el padre de `foo` y pone ahí el `main` del remoto |
| `git push origin main:newbranch` | Sube tu `main` a una rama `newbranch` del remoto; si no existe, la crea |

### Fetch

| Comando | Qué hace |
| --- | --- |
| `git fetch` | Trae todo y actualiza todas las ramas `o/...` |
| `git fetch origin foo` | Trae solo `foo` del remoto y actualiza `o/foo` |
| `git fetch origin C2:bar` | Trae el commit `C2` del remoto directo a tu rama local `bar` |

Por qué usar `<lugar>` en push: así el comando no depende de dónde estés parado ni del tracking configurado.

### Rarezas: el origen vacío

Se puede dejar el origen vacío (`:destino`). Git lo interpreta como "la nada":

| Comando | Resultado |
| --- | --- |
| `git push origin :foo` | Sube "nada" a `foo` del remoto: en la práctica **borra** la rama `foo` del remoto |
| `git fetch origin :bar` | Trae "nada" a `bar` local: en la práctica **crea** la rama local `bar` |

## 10. Qué hace pull por dentro

`git pull` es un atajo: un `fetch` con los mismos argumentos, seguido de un `merge` de donde quedaron los commits descargados.

| Esto… | …equivale a |
| --- | --- |
| `git pull origin foo` | `git fetch origin foo; git merge o/foo` |
| `git pull origin bar:bugFix` | `git fetch origin bar:bugFix; git merge bugFix` |
| `git pull origin main` | `git fetch origin main; git merge o/main` |
| `git pull origin main:foo` | `git fetch origin main:foo; git merge foo` |

Lo único que le importa a pull es el **destino** del fetch: eso es lo que fusiona en tu rama actual.

### Caso: `git pull origin C3:foo` y `git pull origin C2:side`

1. `git pull origin C3:foo` — va al remoto, toma el commit `C3`, lo pone en tu rama local `foo` y luego fusiona `foo` en la rama donde estás.
2. `git pull origin C2:side` — lo mismo con `C2` hacia la rama `side`.

Por qué resuelve el nivel: como indicas un destino propio, el commit llega directo a `foo` o `side`, y las ramas `o/bar` y `o/main` no se mueven.

**Diferencias con Git real:** en un repo de verdad se usa el hash completo del commit, no `C3`. Además, Git real a veces sí actualiza `origin/...` aunque des un destino, así que el "no se mueve" es exacto solo en Learn Git Branching.

## 11. Solo en Learn Git Branching

Estos comandos existen solo en el simulador. No funcionan en un Git real.

| Comando | Qué hace |
| --- | --- |
| `git fakeTeamwork` | Simula que un compañero subió un commit a `main` del remoto |
| `git fakeTeamwork foo 3` | Simula que un compañero subió 3 commits a la rama `foo` del remoto |
| `help level` | Muestra la ayuda del nivel actual |
| `reset` (sin `git`) | Reinicia el nivel desde cero |

## 12. Chuleta rápida

| Quiero… | Comando |
| --- | --- |
| Ir a un commit sin mover ramas | `git checkout <hash>` |
| Retroceder N commits | `git checkout HEAD~N` |
| Crear rama y moverme a ella | `git checkout -b nombre` |
| Mover una rama a otro commit | `git branch -f rama <destino>` |
| Deshacer un commit local | `git reset HEAD~1` |
| Deshacer un commit ya compartido | `git revert HEAD` |
| Fusionar otra rama | `git merge nombre` |
| Poner mi trabajo encima de otra rama | `git rebase nombre` |
| Copiar commits sueltos | `git cherry-pick C1 C2` |
| Reordenar o limpiar commits | `git rebase -i HEAD~N` |
| Corregir el último commit | `git commit --amend` |
| Marcar una versión | `git tag v1 <commit>` |
| Saber dónde estoy respecto a un tag | `git describe <ref>` |
| Ver novedades del remoto sin tocar mis ramas | `git fetch` |
| Traer e integrar sin commit de merge | `git pull --rebase` |
| Hacer que una rama siga a una remota | `git branch -u o/main rama` |
| Subir a una rama remota con otro nombre | `git push origin local:remota` |
| Borrar una rama del remoto | `git push origin :rama` |
