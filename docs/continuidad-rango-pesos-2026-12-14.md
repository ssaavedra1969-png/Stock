# Continuidad — Rango de peso PDF/OCR 20–60 t (2026-12-14)

_Registro al 2026-12-14 (Argentina). Cambio publicado en `main` pero **todavía no probado en el navegador**; la prueba integral en `dev` queda para 2026-12-15._

## Estado al cierre

- `main` local y `origin/main` están en `a6caf7577d9f266bff8ff49bbb15648b612e00e2` (**Ampliar rango de pesos de remitos a 20-60 toneladas**).
- Commit anterior, antes de este cambio: `5ba9ce999d5ed83253b29bb344ae589f7f7781cf`.
- Etiquetas de referencia (pusheadas a `origin`):
  - `pre-rango-pesos-20-60` → `5ba9ce999d5ed83253b29bb344ae589f7f7781cf` (estado anterior).
  - `rango-pesos-20-60` → `a6caf7577d9f266bff8ff49bbb15648b612e00e2` (cambio publicado).
  - Si se trabaja desde otra PC, también se pueden usar los hashes completos de arriba.
- Vercel: check **success** para `a6caf75`; producción <https://stock-gamma-inky.vercel.app/> responde HTTP 200.
- No se modificaron datos: `data/db.json`, `data/base.json`, `STOCK/`, Excel de remitos ni PDFs originales.
- El commit `a6caf75` incluye también `README.md` y `docs/manual-usuario.*`, que ya estaban como trabajo local pendiente. Esos archivos no forman parte del cambio funcional de pesos.

## Qué cambió

- Antes: banda de peso aceptada `[28000, 45000]` kg en el flujo OCR de remitos PDF.
- Ahora: `RANGO_PESO = [20000, 60000]` kg, definido una sola vez en `lib/tickets/extract.mjs` y exportado.
- `extractNeto` usa `RANGO_PESO[0]` / `RANGO_PESO[1]` en todos los filtros de candidatos (columna NETO, celdas, filas y texto). Ya no quedan números 28000/45000 hardcodeados en esa función.
- `revisarRegistro` marca `Neto` y `Peso Neto` como **Fuera de lo normal (20.000–60.000)** cuando caen fuera de la banda; la vista `/tickets` bloquea el guardado hasta corregir esos campos.
- La cercanía al Peso Neto de balanza sigue siendo **±2.000 kg**; no se tocó esa regla.
- `60000` en `app/tickets/page.js` es un `setTimeout` para liberar una URL de blob; no es un límite de peso.
- No se encontraron otros límites 28000/45000 en formularios manuales, importación Excel, APIs de tickets ni documentación de uso.
- Tests agregados en `lib/tickets/extract.test.mjs`: acepta 20.000 y 60.000 kg, rechaza 19.999 y 60.001 kg.

## Archivos tocados en `a6caf75`

| Archivo | Cambio |
| --- | --- |
| `lib/tickets/extract.mjs` | `RANGO_PESO`, filtros de `extractNeto`, mensaje de `revisarRegistro`. |
| `lib/tickets/extract.test.mjs` | Nuevo test de límites del rango. |
| `AYUDA-MEMORIA.md` | Referencias técnicas actualizadas a `[20.000, 60.000]`. |
| `README.md` | Enlaces al manual de usuario (trabajo local previo). |
| `docs/manual-usuario.md` | Manual de usuario (nuevo en el repo). |
| `docs/manual-usuario.pdf` | Manual de usuario en PDF (nuevo en el repo). |

## Validaciones ya ejecutadas

- `node --test lib/tickets/extract.test.mjs`: 13/13 tests OK.
- `npm run lint`: OK, con el warning preexistente en `app/tickets/page.js:401` (`react-hooks/exhaustive-deps: procesar`).
- `npm run build`: compilación de producción exitosa.
- `git diff --check` sobre código y ayuda: sin errores.
- `git ls-remote origin refs/heads/main`: `a6caf7577d9f266bff8ff49bbb15648b612e00e2`.
- Check de Vercel: `success`; URL de producción responde y muestra la app.

## Prueba pendiente para 2026-12-15 (dev)

1. Actualizar/clonar la rama `main` y leer [prueba-integral-oficina.md](./prueba-integral-oficina.md).
2. Crear `.env.local` propia en esa PC; confirmar `GITHUB_BRANCH=dev` sin imprimir ni compartir secretos.
3. Levantar el servidor desacoplado según `AGENTS.md` (`Start-Process ... -WindowStyle Hidden`) y verificar HTTP 200 en `http://localhost:3000`.
4. Abrir `/tickets`, cargar un PDF de prueba y revisar que el OCR acepte pesos entre 20.000 y 60.000 kg.
5. Confirmar que un peso de 19.999 o 60.001 kg aparece marcado como fuera de lo normal y bloquea el guardado hasta corregirlo.
6. Verificar identidad del movimiento, proveedor y número de remito antes de guardar. Completar solo campos vacíos; no reemplazar valores existentes ni mover PDFs originales.
7. Detenerse ante coincidencias ambiguas, datos inesperados o cualquier indicio de producción.

## Vuelta atrás

### Opción A — retorno exacto del commit (recomendado si se quiere dejar todo como estaba)

Revierte los 6 archivos del commit, incluidos los enlaces del README y los archivos del manual. Crea un commit nuevo, no reescribe historia.

```powershell
git fetch origin
git switch main
git pull --ff-only origin main
git revert --no-edit a6caf7577d9f266bff8ff49bbb15648b612e00e2
npm run lint
npm run build
git push origin main
```

Después confirmar que el check de Vercel del nuevo commit terminó en `success`.

### Opción B — retorno solo del rango (conserva README y manual de usuario)

Restaura únicamente el código, los tests y la ayuda técnica al estado anterior. Mantiene `README.md` y `docs/manual-usuario.*`.

```powershell
git fetch origin
git switch main
git pull --ff-only origin main
git restore --source=5ba9ce999d5ed83253b29bb344ae589f7f7781cf -- "AYUDA-MEMORIA.md" "lib/tickets/extract.mjs" "lib/tickets/extract.test.mjs"
node --test "lib/tickets/extract.test.mjs"
npm run lint
npm run build
git diff --check
git add "AYUDA-MEMORIA.md" "lib/tickets/extract.mjs" "lib/tickets/extract.test.mjs"
git commit -m "Restaurar rango anterior de pesos OCR"
git push origin main
```

### Opción C — descartar solo en la PC local, sin publicar

```powershell
git restore --source=5ba9ce999d5ed83253b29bb344ae589f7f7781cf -- "AYUDA-MEMORIA.md" "lib/tickets/extract.mjs" "lib/tickets/extract.test.mjs"
```

No hacer `git reset --hard` ni `git push --force`: hay otras personas trabajando sobre `main` y eso podría descartar commits ajenos. Si `git revert` o `git restore` dan conflicto, detenerse y revisar el caso con el usuario.

**Importante:** el rollback es de código/documentación. No hay que revertir datos porque este cambio no escribió en la base ni movió archivos. Si durante la prueba se guardó una Entrada desde PDF, conservarla y revisarla por separado.

## Referencias

- Producción: <https://stock-gamma-inky.vercel.app/>
- Repo: <https://github.com/ssaavedra1969-png/Stock>
- Commit del cambio: <https://github.com/ssaavedra1969-png/Stock/commit/a6caf7577d9f266bff8ff49bbb15648b612e00e2>
- Estado anterior: <https://github.com/ssaavedra1969-png/Stock/commit/5ba9ce999d5ed83253b29bb344ae589f7f7781cf>
- Guía de prueba integral: [prueba-integral-oficina.md](./prueba-integral-oficina.md)
- Resumen general: [AYUDA-MEMORIA.md](../AYUDA-MEMORIA.md)
