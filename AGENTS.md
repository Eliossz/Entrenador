# AGENTS.md

Guía para agentes que trabajen en este repositorio.

## Qué es esto

**Entrenador** es una PWA de rutinas de entrenamiento, en español, para un solo usuario.
Funciona sin conexión y se instala en el móvil. Está pensada **principalmente para
móvil**: cualquier cambio de interfaz se valida primero a 375×812.

Hay cuatro rutinas: pecho y abdomen en casa (sin equipo) y pecho y abdomen en el CAF
(el gimnasio de la universidad). El usuario tiene antecedente de lesión del manguito
rotador, de ahí el calentamiento específico de hombro, los avisos de dolor y las
variantes alternativas de varios ejercicios. **No quites ni suavices esos avisos.**

## Estructura

```
index.html                      toda la app: HTML + CSS + JS en un solo archivo (~195 KB)
sw.js                           service worker (cachea el shell, red primero)
manifest.webmanifest            manifiesto PWA
icon.svg                        icono
tests/test_*.py                 pruebas en Python que analizan index.html como texto
.github/workflows/pages.yml     despliegue a GitHub Pages
.claude/launch.json             servidor local de previsualización (puerto 8777)
CAF-espacios-y-equipos.md       inventario de equipos del gimnasio CAF
INVESTIGACION-funcionalidades.md  comparativa con otras apps y hoja de ruta
```

**Todo el código vive en `index.html`.** No lo dividas en archivos sueltos sin que el
usuario lo pida: el despliegue copia cuatro archivos y el funcionamiento sin conexión
depende de esa simplicidad.

## Cómo probar

Las pruebas **no usan pytest** (no está instalado) y no funcionan con
`unittest discover`: cada archivo es un script que se ejecuta directo desde la raíz del
repositorio.

```powershell
Get-ChildItem tests\test_*.py | ForEach-Object { python $_.FullName; if ($LASTEXITCODE -ne 0) { Write-Output "FALLO: $($_.Name)" } }
```

Qué vigila cada una:

- `test_syntax.py` — que las llaves y paréntesis del JS estén balanceados.
- `test_js_integrity.py` — que **todo `data-act` del marcado tenga su manejador** en el
  objeto `A`. Si añades un botón con `data-act` nuevo, añade su manejador o falla.
- `test_abdomen.py` — los 10 ejercicios de abdomen y una simulación de las 23 series.
- `test_navigation_hub.py` — nombres de categorías. Exige que exista la categoría
  **«Otras rutinas»** y que se mencionen espalda, piernas o brazos: no borres esa
  entrada de `CATEGORIES` aunque hoy no se muestre.
- `test_summary_navigation.py` — que nunca te quedes atrapado en la pantalla de resumen.

## Cómo previsualizar

El service worker y `localStorage` necesitan HTTP; abrir el archivo con `file://` no
sirve. Usa el servidor de `.claude/launch.json` (`python -m http.server 8777`) y mira la
app en `http://localhost:8777` a tamaño móvil.

## Convenciones

- **Interfaz en español**, con el tuteo que ya usa la app.
- **Solo tema oscuro** (`color-scheme: dark`); los colores salen de las variables CSS de
  `:root`.
- Todo el texto que venga de datos pasa por `esc()` antes de interpolarse en HTML.
- La vista se redibuja entera: `render()` reconstruye `#app` según `ui.view` y el estado
  de `session`. Para una pantalla nueva, añade una rama en `render()` y su vista.
- Los diagramas de ejercicio son SVG en línea dentro de `exerciseDiagram()`, con
  `viewBox="0 0 160 100"`. Los rótulos largos se recortan: `fitDiagramCaptions()` los
  comprime después de cada render. Si añades un diagrama, no hace falta que hagas nada,
  pero no subas el tamaño de `.hd-txt`.
- Los datos del usuario viven en `localStorage` bajo las claves `KEY_*`. Si cambias la
  forma de un registro guardado, actualiza también las funciones `sanitize*`, que son las
  que protegen de datos viejos o corruptos.
- Nada de dependencias externas, CDN ni llamadas de red: la app tiene que funcionar
  completa sin conexión.

## Despliegue

Cada push a `main` publica en GitHub Pages. El flujo copia **solo** `index.html`,
`manifest.webmanifest`, `sw.js` e `icon.svg`; los `.md` y las pruebas no se publican.
Ten presente que un commit en `main` sale en directo.

## Qué falta

`INVESTIGACION-funcionalidades.md` tiene la comparativa con las apps del mercado y la
hoja de ruta priorizada. El hueco más grande: **no se registra la carga (peso)**, así que
las rutinas del CAF, que usan máquinas, no pueden mostrar progresión.
