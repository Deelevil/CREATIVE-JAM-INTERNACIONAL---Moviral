# Estado de las PR apiladas (para la siguiente sesión)

Nota de traspaso del 4 de diciembre de 2026, escrita para la próxima sesión de Claude, en este dispositivo o en otro. Léela antes de tocar las PR #11 a #40. Las reglas del repo están en `AGENTS.md`.

**Pendiente:** la **#11 da conflicto** («This branch has conflicts»). Es lo primero que hay que arreglar.

## Estado
- Fusionadas:
  - #7 y #10, con merge commit;
  - #8 y #9, con **squash**.
- Abiertas. Cada PR está apilada sobre la anterior y todas van contra `main`:
  - **App** (`MOVIRAL-app.html`): #11 → #18 (ramas `app-6-legible` … `app-13-bonos`) y después #28 → #31 (ramas `app-14-redaccion` … `app-17-compartir`).
  - **Web** (`Moviral-web.html`): #19 → #27 y después #32 → #40 (ramas `web-1-campos` … `web-18-compartir`). No se ha fusionado ninguna y no tienen conflicto.
- Cada descripción de PR dice sobre cuál va («Va encima de #N»).

## Por qué falla
1. Con «Squash and merge», GitHub crea un commit nuevo. La rama siguiente de la pila no lo contiene, así que su PR da conflicto.
2. Para arreglarlo, se fusionó `main` en **cada rama por separado**. El contenido no cambió, pero cada rama quedó con su propio commit de fusión.
3. Después la #10 se fusionó con merge commit. Ahora `app-6-legible` y `main` tienen **dos antepasados comunes**: el squash de la #9 y la punta antigua de `app-5-vecinos`. Git intenta combinarlos y vuelve a chocar con el squash.
4. **Lo correcto era encadenar:** fusionar `main` solo en la primera rama abierta, y después cada rama en la siguiente.

## Cómo arreglarlo (push normal, nunca forzar)
```bash
git fetch --prune
# 1) Primera rama abierta: fusiona main y comprueba que el contenido no cambia
git checkout -B app-6-legible origin/app-6-legible
T=$(git rev-parse HEAD^{tree}); git merge -X ours --no-edit origin/main
[ "$T" = "$(git rev-parse HEAD^{tree})" ] || echo "CAMBIÓ: para y revisa"
# 2) Encadena: cada rama recibe la anterior, con la misma comprobación
prev=app-6-legible
for b in app-7-idioma app-8-barra app-9-voz app-10-escuchar app-11-letra app-12-gallego \
         app-13-bonos app-14-redaccion app-15-regreso app-16-avisos-vacios app-17-compartir; do
  git checkout -B $b origin/$b
  T=$(git rev-parse HEAD^{tree}); git merge -X ours --no-edit $prev
  [ "$T" = "$(git rev-parse HEAD^{tree})" ] || { echo "$b CAMBIÓ: para"; break; }
  prev=$b
done
git push origin app-6-legible app-7-idioma app-8-barra app-9-voz app-10-escuchar app-11-letra \
  app-12-gallego app-13-bonos app-14-redaccion app-15-regreso app-16-avisos-vacios app-17-compartir
```
- `-X ours` es seguro aquí **solo porque** cada rama ya contiene todo lo de `main` y todo lo de la rama anterior. Por eso hay que comprobar que el contenido (el árbol) no cambia.
- Comprobación: `git merge-base --all origin/app-6-legible origin/main` tiene que dar **un solo** commit. Después, en GitHub, ninguna PR debe decir «This branch has conflicts».
- Antes de darlo por bueno, prueba en una rama local temporal a fusionar toda la pila en orden sobre `main` con merge commit, y borra esa rama al terminar.
- Si se vuelve a fusionar alguna PR con squash, repite el arreglo empezando por la primera rama que siga abierta.

## Cómo fusionar en GitHub
- `main` tiene una regla que exige 1 aprobación. El dueño del repo no puede aprobar sus propias PR, pero como administrador puede saltarse la regla.
- En cada PR, en este orden:
  1. Marcar «Merge without waiting for requirements to be met (bypass rules)».
  2. En la flecha ▾ del botón, elegir **«Create a merge commit»** (nunca «Squash and merge»).
  3. Pulsar el botón y después «Confirm merge».
- Hay que fusionar en orden. Las pilas de la app y de la web son independientes entre sí.

## Alternativa más sencilla
Si sigue dando problemas: cerrar las PR de la app que quedan abiertas y abrir **una sola PR** desde `app-17-compartir`, que lo contiene todo. Lo mismo con la web desde `web-18-compartir`. Así se fusiona una sola vez por archivo. Proponla antes de hacerlo.

Cuando la pila esté fusionada, borra este archivo.
